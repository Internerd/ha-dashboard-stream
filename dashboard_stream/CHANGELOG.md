# Changelog

All notable changes to the **Dashboard Stream Cam** app are documented in
this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/).

## [1.9.5] - 2026-12-13

### Fixed

- **Error page instead of the dashboard when Home Assistant listens on port
  80.** Newer Home Assistant versions default to port 80, while `ha_url`
  defaults to 8123. If nothing answers at an `http://…:8123` address, the app
  now also tries port 80 on the same host and uses it if Home Assistant is
  there. A warning in the log names the address to put in `ha_url`.
- The startup log's `Listening:` line listed `onvif_extra_port` even when the
  port could not be opened.

### Changed

- When `onvif_extra_port` is already in use, the log now says that UniFi
  Protect's Advanced Adoption will not find the camera, and what to do about
  it, instead of only that the port is taken.
- The documentation covers the port 80 conflict between Home Assistant and
  Advanced Adoption.

## [1.9.4] - 2026-11-01

### Fixed

- **Blank stream / Chromium error page with the default `ha_url`.** The
  default `http://homeassistant.local:8123` is an mDNS name, and the app's
  Alpine resolver does not do mDNS, so on networks whose DNS server does not
  answer for it the kiosk showed `chrome-error://chromewebdata/`. At startup
  the app now checks that the host in `ha_url` resolves. If it does not, it
  falls back to `127.0.0.1` with the same scheme and port: Home Assistant
  Core and this app share the host network. A warning in the log says so.
  The check needs only DNS, not a running Core, so it also works at boot.
- The log now names a Chromium error page as such and points at `ha_url`.
  Before, it only reported the error page's text as a normal page.

## [1.9.3] - 2026-11-01

### Fixed

- Choosing a dashboard while the browser was still starting failed with
  "Request failed: SyntaxError: The string did not match the expected
  pattern". The browser's "connection refused" escaped as an unhandled error,
  so the panel received a plain-text HTTP 500 instead of JSON. CDP connection
  errors and timeouts are now reported as browser errors everywhere, the
  selection is saved and applied as soon as the browser is up, and the panel
  says so. The panel also shows the HTTP status if a reply is not JSON.
- The startup log now says whether Home Assistant was reachable at `ha_url`,
  and suggests an address that resolves when it was not, instead of starting
  the browser silently after waiting about seven minutes.

## [1.9.2] - 2026-11-01

### Fixed

- Installation no longer fails outright when DNS is briefly unavailable
  while Supervisor builds the image (`curl: (6) Could not resolve host:
  github.com`). The mediamtx download now retries every kind of failure for
  up to three minutes instead of giving up on the first one.

## [1.9.1] - 2026-09-02

### Changed

- One keyframe per second instead of one every two. The camera this NVR
  displays was measured at 1.01 s; this app sent 2.00 s. It also halves how
  long a client waits for its first decodable picture, because a decoder can
  only start on a keyframe. The ONVIF `GovLength` follows, so the stream and
  the device description keep agreeing. Verified on both paths: keyframe
  interval 1.00 s, one slice per frame, SPS+PPS with every keyframe.

## [1.9.0] - 2026-09-02

### Changed

- **`audio_track` now defaults to `none`.** Comparing this app's stream with a
  working camera (`tools/compare_rtsp.py`) showed the silent AAC track was
  malformed: every RTP packet carried eleven access units, so the audio
  arrived as a 704 ms burst every 704 ms - 1.4 packets per second - while the
  video ran at 67 ms per frame. A camera sends about 59 ms per audio packet.
  Neither raising the bitrate nor `-re` on the input changed it. The other
  ONVIF server this NVR accepts publishes no audio at all, and a dashboard
  has no sound, so video only is the default now.
- `audio_track: silent` publishes **G.711** instead of AAC, and the ONVIF
  audio configuration reports G711/64/8 to match. Measured at 7.9 packets per
  second with a 64 ms timestamp step, which is what the reference camera
  does. The option is worth keeping for an NVR that refuses a video-only
  camera; it is simply no longer broken when it is on.

### Notes

Two measured differences from a real camera remain and cannot be changed from
this app: the embedded RTSP server sends its first RTCP sender report only
after 10 s (the camera sends one after 1.2 s), and its SDP has no
session-level `a=control:*`, `a=range:`, `b=AS:` or per-track `a=recvonly`.
Both are mediamtx's, with no configuration for either. They matter less
without an audio track, since nothing has to be synchronised against the
video.

## [1.8.1] - 2026-09-02

### Fixed

- The stream now carries **SPS and PPS ahead of every keyframe**. x264 was
  putting the parameter sets in the container header only, so they reached a
  client in the SDP's `sprop-parameter-sets` and never in the stream itself.
  A media player reads them there - which is why VLC always played this
  stream - while an NVR that expects a camera's parameter sets in-band never
  gets a decodable frame and sits on an open RTSP session showing nothing.
- **One slice per frame** instead of four. `-tune zerolatency` enables x264's
  sliced threads, which cuts every frame into one slice per CPU core, so the
  stream's shape depended on the host's core count. Cameras send one slice
  per frame; some NVR decoders handle nothing else.

Both were measured, not guessed: `tools/compare_rtsp.py` plays a stream and
reports what is on the wire. Before, every frame arrived as four slices with
no parameter set anywhere in 6 s of video; after, `slices per frame: 1` and
`parameter sets in-band: SPS+PPS with every keyframe`, with the frame rate
(14.99/10.00 fps) and keyframe interval (2.00 s) unchanged.

## [1.8.0] - 2026-09-02

### Added

- A **substream**: a second, smaller RTSP stream (`/substream`, 640 px wide
  at up to 10 fps) published alongside the main one, advertised over ONVIF
  as a second media profile (`profile_2`). Both devices this repository has
  compared itself against - a Happytime server and a Reolink RLC-811A, both
  of which the same UniFi Protect console displays - expose a main stream
  plus a substream, and that was the one structural difference left against
  this app, which had exactly one profile. New option `substream` (on by
  default) turns it off again to save the second encode.

### Changed

- The media service now honours the `ProfileToken` and `ConfigurationToken`
  in a request instead of always answering for the single profile it had:
  `GetProfile`, `GetStreamUri`, `GetSnapshotUri`,
  `GetVideoEncoderConfiguration` and `GetVideoEncoderConfigurationOptions`
  answer for the profile that was asked about, and fault with `ter:NoProfile`
  / `ter:NoConfig` for a token this device does not have.
  `MaximumNumberOfProfiles` reports the real number of profiles.
- The capture passes `-thread_queue_size 512`. With two encoders reading one
  X11 grab the default of 8 frames made the grab thread block, after which
  ffmpeg filled the timestamp gaps with duplicated frames and the main
  stream arrived at 120 fps instead of 15. Measured before and after: 151
  frames in 10 s on the main stream and 101 on the substream, with no
  warnings left in the log.

## [1.7.1] - 2026-09-01

### Changed

- Corrected what 1.7.0 claimed. It concluded from one working device
  (Constrained Baseline, `42C028`) that the H.264 profile was what UniFi
  Protect needed. A second device the same console accepts - a Reolink
  camera - streams `4D0033`, which is Main at level 5.1, exactly the profile
  this app used before 1.7.0. Two working references disagree, so the
  profile is not the differentiator. `h264_profile` stays, and stays at
  `baseline` because that is the more widely decodable of the two, but it is
  no longer presented as the fix for a missing live feed.
- Both working devices also carry SDP attributes the embedded RTSP server
  does not emit - session-level `a=control:*`, `a=range:` and `b=AS:`, and
  `a=recvonly` per track. That is now the open question, and it is about the
  RTSP server rather than the encoder or the ONVIF service.

## [1.7.0] - 2026-09-01

### Added

- `h264_profile` option, defaulting to `baseline`. Comparing this app
  against an ONVIF server the same UniFi Protect console accepts (using
  `tools/compare_onvif.py`) showed the working device delivering Constrained
  Baseline - `profile-level-id=42C028` in its SDP, `Baseline` in its ONVIF
  encoder options - where this app delivered Main (`4D401F`). Unlike the
  metadata differences in that comparison, the profile is a decoder-level
  property. The capture now encodes Baseline and the ONVIF profile and
  encoder options report it; `main` restores the previous behavior.

### Changed

- The same comparison settles the audio question: the working device streams
  video only, with no audio track at all, so `audio_track: none` is a
  supported configuration rather than a risk. `silent` remains the default.

## [1.6.0] - 2026-09-01

### Added

- The ONVIF **event service** (WS-BaseNotification pull point):
  `GetEventProperties`, `CreatePullPointSubscription`, `PullMessages`,
  `Renew`, `Unsubscribe` and `GetServiceCapabilities`, served at
  `/onvif/events_service`. A dashboard never moves, so the service reports
  the motion alarm as permanently false rather than inventing events - but
  NVRs subscribe to it while setting a camera up, and this device previously
  had nothing to subscribe to. Both working references for getting an RTSP
  source into UniFi Protect (Happytime's server and the rtsp-to-onvif proxy)
  implement it.
- `GetCapabilities` now describes the device the way a camera does, including
  the part that matters most: `StreamingCapabilities` with `RTP_TCP` and
  `RTP_RTSP_TCP` set. Previously the Media capability carried nothing but an
  address, leaving an NVR to guess how the stream can be fetched. The Device
  capability gained its Network/System/IO/Security blocks and the new Events
  capability advertises pull point support.
- `GetServices` lists the event service alongside device and media.

### Fixed

- `GetServiceCapabilities` answers for the endpoint it was called on. It
  exists in every ONVIF service, and this device answered every call with the
  event service's capabilities regardless of which service was asked.

## [1.5.1] - 2026-09-01

### Fixed

- The ONVIF profile violated the ONVIF schema: `VideoEncoderConfiguration`
  and `AudioEncoderConfiguration` both declare `Multicast` as a mandatory
  element and neither carried one. A client generated from the WSDL - which
  is what an NVR's ONVIF stack usually is - cannot deserialise such a
  profile, so it ends up with no usable stream configuration while a plain
  RTSP player is perfectly happy with the same stream. Both now carry a
  disabled multicast configuration (0.0.0.0, port 0, AutoStart false) at the
  position the schema's element sequence puts it.

### Added

- `tools/check_onvif_schema.py`: validates every ONVIF response against the
  official ONVIF schema - mandatory elements and element order, recursively,
  in both audio modes - and exits non-zero on a finding. It reports the
  Multicast defect above when the fix is reverted, so the check is not
  vacuous. Run it after touching `onvif.py`.

## [1.5.0] - 2026-09-01

### Added

- `audio_track` option, defaulting to `silent`: the capture now publishes a
  silent AAC track alongside the video. A dashboard has no sound, but a
  video-only stream is unusual for a camera and NVR playback pipelines
  commonly expect an audio track - UniFi Protect adopts the camera, reads the
  RTSP session and then reports "cannot load live feed". Verified end to end:
  a client now sees two tracks (H264 + AAC LC, mono 16 kHz) instead of one.
  `none` restores the previous video-only stream.
- The ONVIF profile describes the audio track when it is enabled
  (`AudioSourceConfiguration` and `AudioEncoderConfiguration`, in ONVIF's
  element order), plus `GetAudioSources`,
  `GetAudioSourceConfiguration(s)`, `GetAudioEncoderConfiguration(s)` and
  `GetAudioEncoderConfigurationOptions`. With `audio_track: none` those
  answer with empty lists, so the description always matches the stream.

## [1.4.1] - 2026-09-01

### Fixed

- The "page has no visible text, so the stream is a blank picture" warning
  added in 1.4.0 fired on perfectly rendered dashboards. It measured
  `document.body.innerText`, which is empty for Home Assistant's frontend
  because the whole UI lives in shadow roots. The check now walks the shadow
  trees (skipping script and style text) and reports how many roots it saw,
  and only warns when the page has neither text nor elements.
- The capture published RTP packets larger than the RTSP server accepts, so
  every frame was repacketised: `RTP packets are too big (1460 > 1440),
  remuxing them into smaller ones`. Reproduced against mediamtx v1.20.0 and
  fixed with `-pkt_size 1400`, which also keeps the packets inside a normal
  1500-byte MTU on the way to an NVR.

## [1.4.0] - 2026-08-30

### Added

- `color_scheme` option: `dark` starts the kiosk browser with
  `--force-dark-mode`, which is what Home Assistant's frontend follows when
  the user's theme is set to Auto, so the streamed dashboard renders dark.
  `light`/`auto` keep the previous behavior.
- `GetNetworkInterfaces`, `GetNetworkProtocols` and `GetHostname`. UniFi
  Protect asks for the first of these during adoption and this device
  answered "operation not supported"; NVRs key a camera by its MAC address,
  which is what that call is for. The address of the interface holding the
  advertised IP is reported when it can be determined, otherwise a stable
  locally-administered address derived from the persistent device UUID.
- The browser supervisor now logs what the kiosk is actually displaying
  after each start - URL, title, readyState and how much text and how many
  elements the page has - and warns when the page is blank, since a blank
  page streams as a blank picture and looks like a broken camera.
- The snapshot log line reports the file's real size. This matters because
  aiohttp's access log shows the header size for file responses, so a
  healthy 12 kB JPEG appears there as `200 240` - documented in DOCS.md so
  the number is not mistaken for a broken image.

## [1.3.1] - 2026-08-30

### Fixed

- The JPEG snapshot was never produced, so `/snapshot.jpg` answered 503 for
  the lifetime of the app and NVR thumbnails stayed empty. The capture wrote
  to `snapshot.jpg.tmp`, and ffmpeg picks its output format from the file
  extension: `.tmp` is not one it knows, so it refused to open the output
  every single time. The temp file is now written with an explicit
  `-f image2 -c:v mjpeg`, verified to produce a valid JPEG of the rendered
  dashboard.
- That failure was invisible: ffmpeg's stderr went to `/dev/null` and a
  non-zero exit was not reported. The loop now logs when capture starts
  failing (with ffmpeg's own message) and when it recovers - once per state
  change, not once per interval.
- The snapshot is taken from the display named by `DISPLAY` rather than a
  hard-coded `:99`, and without the mouse pointer, matching the video capture.

## [1.3.0] - 2026-08-30

### Fixed

- A successfully adopted camera showed no picture in UniFi Protect. Two
  causes, both visible in the log the previous release added:
  - Protect asked for `GetVideoEncoderConfigurationOptions`, which this
    device answered with "operation not supported". That call, and the
    related `GetVideoEncoderConfiguration(s)`,
    `GetVideoSourceConfiguration(s)`, `GetVideoSourceConfigurationOptions`
    and `GetProfile`, are now implemented - all reporting the one fixed
    profile this app streams.
  - Protect fetched the snapshot URL with a plain GET and got HTTP 401 on
    every attempt: it never answers the authentication challenge. The URL
    returned by `GetSnapshotUri` now carries a random per-install token, so
    such a fetch succeeds; HTTP Basic with the stream credentials still
    works. See SECURITY.md for what that token is and how to rotate it.
- The capture now encodes H.264 Main profile explicitly, which is what the
  ONVIF service has always advertised - libx264 would otherwise default to
  High, leaving the stream and the device description disagreeing.

## [1.2.0] - 2026-08-30

### Added

- `onvif_extra_port` option: serve the ONVIF/snapshot service on a second
  port in addition to `onvif_port`. UniFi Protect's "Advanced Adoption"
  takes an IP address and then speaks ONVIF on the standard HTTP port
  rather than asking which port to use, so an app answering only on 8080 is
  never contacted at all - the adoption fails with "invalid credentials"
  while nothing whatsoever appears in this app's log. Setting the option to
  `80` makes that flow work. A port already in use on the host is logged as
  a warning and skipped, never fatal.
- The startup log now summarises what is listening where and the RTSP URL
  to hand an NVR, so the address an NVR should be pointed at no longer has
  to be pieced together.

## [1.1.2] - 2026-08-30

### Fixed

- Stream credentials were pasted unquoted into the generated RTSP server
  config, so YAML - not the user - decided what the password was. Verified
  against mediamtx v1.20.0: `Pass #1` authenticated as `Pass`, `"quoted"`
  lost its quotes, and `@home1`, `*secret` or a purely numeric password made
  mediamtx refuse to start at all. Every one of those looks like "invalid
  credentials" to an NVR. Credentials are now written as JSON (a subset of
  YAML), which round-trips them exactly.
- The app options were also interpolated unquoted into the environment file
  every service sources, so a device name containing an apostrophe truncated
  it and a value containing `$` or backticks was expanded - backticks were
  executed. Values are now written with `printf %q`.
- Credentials are validated at startup against the character set the RTSP
  server actually accepts (letters, digits and `! $ ( ) * + . ; < = > [ ] ^
  _ - { } @ # &`). A password with a space, colon, slash or quote now stops
  the app with a message naming the allowed set, instead of leaving the RTSP
  server dead or authenticating against something else.

### Changed

- The RTSP server's log level follows the app's `log_level`: at `info` it
  records every connection attempt and every failed authentication with the
  peer address, which is what shows whether an NVR reached the stream at all.
- mediamtx 1.20 enables MoQ by default, opening two further host ports this
  app has no use for; it is now switched off along with RTMP, HLS, WebRTC
  and SRT.

## [1.1.1] - 2026-08-30

### Fixed

- NVRs (UniFi Protect among them) failed to add the camera with "invalid
  credentials". mediamtx offers only Basic authentication by default, while
  NVRs commonly authenticate with Digest and report nothing more specific
  than bad credentials when it is not offered. The generated RTSP config now
  sets `rtspAuthMethods: [basic, digest]`; verified against mediamtx v1.20.0,
  whose 401 previously carried a `Basic` challenge alone and now carries both.
- Chromium's `Registration response error message: DEPRECATED_ENDPOINT`
  lines survived the 1.0.2 flags. `--log-level` only takes effect once
  logging has been initialised, so it is now paired with
  `--enable-logging=stderr`, and the GCM/D-Bus noise lines are dropped from
  Chromium's stderr as a backstop. Everything else Chromium logs still
  reaches the app log, and `log_level: debug` keeps it all.

### Added

- ONVIF requests are now logged with the peer address and the outcome:
  which operation was called, how it authenticated, or precisely why it was
  refused (unknown username, wrong password, clock skew beyond 300 s,
  missing WS-Security header) - and a warning naming any operation an NVR
  asks for that this device does not implement. Passwords are never logged.

## [1.1.0] - 2026-08-30

### Added

- `advertise_ip` option: the address handed to ONVIF/RTSP clients in the
  stream URL, the ONVIF service addresses and the WS-Discovery replies.
  Left empty it keeps the previous behavior (the address of the host's
  default route). On a host with several interfaces or VLANs that address
  can be one the NVR cannot reach, which made the camera appear
  unreachable even though the stream was being served on every interface
  all along. An invalid value falls back to auto-detection with a warning.

### Changed

- The startup log now states which address is advertised and where it came
  from (`advertise_ip` or auto-detection), and says what to set if the NVR
  cannot reach it.
- DOCS.md now spells out that Home Assistant does not proxy the stream at
  all: with host networking the RTSP/ONVIF/snapshot ports sit directly on
  the host's interfaces and NVRs connect to them straight.

## [1.0.5] - 2026-08-30

### Fixed

- The panel's dashboard dropdown only ever offered the default dashboard and
  the one configured in the app options, never the instance's actual
  dashboards. It queried `GET /core/api/lovelace/dashboards`, which does not
  exist - Home Assistant has no REST endpoint for this, its own frontend uses
  the WebSocket command `lovelace/dashboards/list`. The app now uses that
  command too, over the Supervisor's WebSocket proxy, falling back to
  `ha_url` with `ha_long_lived_token` if the Supervisor is not reachable.
  Because this app uses host networking (where the `supervisor` hostname may
  not resolve), the Supervisor's fixed address is tried as well as its name.

## [1.0.4] - 2026-08-30

### Fixed

- The ingress panel reported "The app is not ready yet, it may still be
  starting" and never opened. It was bound to `127.0.0.1`, but with
  `host_network` the Supervisor's ingress proxy connects to the gateway of
  its own Docker network (`172.30.32.0/23`), not to the app's loopback, so
  it could never reach the panel. The panel now listens on all interfaces
  and refuses any request whose peer is outside that network (or loopback)
  with `403`, which keeps it off the LAN as before. Refused peers are
  logged.
- The Xvfb log filter added in 1.0.3 used `grep --line-buffered`, which
  BusyBox grep does not support - it printed a usage error on every start
  instead of filtering. It now uses `awk` with `fflush()`, which this image
  does have, and which (unlike BusyBox grep piping into a pipe) does not
  block-buffer a genuine X error out of sight.

## [1.0.3] - 2026-08-30

### Fixed

- Xvfb printed a block of `Could not resolve keysym XF86...` warnings from
  the XKEYBOARD keymap compiler on every start (current Alpine ships
  xkeyboard-config data newer than the keysym table `xkbcomp` was built
  with). Exactly those lines are now filtered out of Xvfb's stderr; real X
  server errors still reach the log.
- ffmpeg warned `Stream #0: not enough frames to estimate rate; consider
  increasing probesize` on every capture start: a single raw 1920x1080
  frame is ~8 MB, above ffmpeg's 5 MB default probe size, so the input
  probe never saw a full frame. Capture now runs with `-probesize 64M`.
- Xvfb ran with `-nolisten unix`, which suppressed the `/tmp/.X11-unix/X99`
  socket entirely, so the Chromium service's readiness check for it could
  never succeed and always burned its full 30 second timeout before
  starting the browser.

### Changed

- Xvfb now uses `-nolisten local` instead of `-nolisten unix`: with
  `host_network` enabled, X's *abstract* socket is scoped to the shared
  network namespace and therefore reachable from the host, while the plain
  socket it now uses lives in this container's own `/tmp`.

## [1.0.2] - 2026-08-30

### Fixed

- Chromium flooded the app log on every start with
  `Failed to connect to the bus: Failed to connect to socket
  /run/dbus/system_bus_socket`,
  `Failed to connect to the bus: Could not parse server address: Unknown
  address type` and
  `Failed to call method: org.freedesktop.DBus.NameHasOwner`. The container
  now runs its own minimal, container-local D-Bus system and session bus
  (`dbus` / `dbus-session` services), so those probes get a clean answer
  instead of failing and retrying. The session bus also removes the
  `autolaunch:` fallback address Chromium's libdbus cannot parse.
- Chromium repeatedly logged
  `Registration response error message: DEPRECATED_ENDPOINT` from Google
  Cloud Messaging. Background networking, sync, component updates,
  domain reliability, crash reporting and the secret-service password
  store are now disabled - none of them are used by a kiosk renderer.

### Changed

- Chromium's own stderr logging is limited to fatal errors
  (`--log-level=3`) unless the app's `log_level` option is set to `debug`,
  so residual browser-internal chatter cannot drown out the app's log.

## [1.0.1] - 2026-08-16

### Fixed

- Docker build failed on Home Assistant Supervisor with
  `ERROR: unable to select packages: mesa-dri-swrast (no such package)`.
  Current Alpine (as used by `ghcr.io/home-assistant/base:3.23`) merged the
  software-rasterizer DRI driver into the `mesa-dri-gallium` package;
  switched to that.
- Replaced `ttf-freefont` (no longer present in current Alpine aports)
  with `font-noto`, which also gives broader Unicode/Latin/Cyrillic/Greek
  glyph coverage for rendered dashboards.

## [1.0.0] - 2026-08-08

### Added

- Initial release.
- Headless Chromium + Xvfb + ffmpeg pipeline rendering a configurable Home
  Assistant dashboard to an authenticated RTSP stream (via mediamtx).
- Minimal ONVIF device/media SOAP service and WS-Discovery responder, with
  WS-Security (digest and plain) authentication, for UniFi Protect and
  other ONVIF NVR integration.
- HTTP Basic-authenticated JPEG snapshot endpoint.
- Ingress web panel with a live dropdown of the instance's real Home
  Assistant dashboards, backed by the Home Assistant API.
- Automatic sign-in for the headless browser via Trusted Networks or an
  injected Long-Lived Access Token.
- s6 process supervision, an internal CDP-based hang-detection watchdog,
  and a Supervisor-level container watchdog.
