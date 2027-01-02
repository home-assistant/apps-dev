# Changelog since 1.2.0
- Make the Release Drafter config work with both v7 and v8 (#11) 
- Update home-assistant/base image to 3.24-2026.12.0 (#12)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Send discovery from a oneshot, once per container start (#10)

* Send discovery only until it succeeded once

pulse-monitor restarts the vlc service whenever the PulseAudio socket
goes away, and each restart sent the discovery message again. When
Supervisor restarts and updates the audio plugin during its setup, that
message is sent while the Supervisor API is not available and fails.

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Send discovery from a oneshot instead

Replace the marker file with a discovery oneshot that depends on the
vlc service. It waits at most 5 seconds for VLC to listen, so a stop
during that wait stays below the 10 second stop timeout.

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com> 
- Call the Supervisor API over its Unix socket (#9)

Set supervisor_api_tcp to false. The app only calls the Supervisor API
for discovery through bashio, which uses the socket since 0.20.0.

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com> 
- Update home-assistant/workflows action to v0.2.0 (#8)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update home-assistant/base image to 3.24-2026.11.1 (#7)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update home-assistant/workflows action to v0.1.2 (#6)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
