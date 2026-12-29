# Changelog since 6.3.1
- Update home-assistant/base image to 3.24-2026.12.0 (#26)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update home-assistant/workflows action to v0.2.0 (#21)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Exit with code 0 when stopped (#19)

Supervisor stops the app with SIGTERM. The finish script then wrote
128 + 15 = 143 as the container exit code. Supervisor treats a
non-zero exit as a failure, so the app showed Error after each
requested stop, and Supervisor logged that the app did not handle
SIGTERM.

Keep the container exit code at 0 when the service ends on SIGTERM.
Other signals still set 128 + signal.

Co-authored-by: Paulus Schoutsen <balloob@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> 
- Update home-assistant/base image to 3.24-2026.11.1 (#17)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update home-assistant/workflows action to v0.1.2 (#16)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Move the s6 user bundle to user-bundles.d (#14)

s6-overlay 3.2.3.2, which the base image ships since 2026.11.0, reads
the user bundle from /etc/s6-overlay/user-bundles.d. Defining it under
s6-rc.d still works through a compatibility shim, but every start logs
a deprecation warning, and the shim goes away in the next major
s6-overlay release.

Move contents.d to user-bundles.d/user. Service definitions and
dependencies stay in s6-rc.d.
The user bundle's type file comes from the base image, and nothing
edits the bundle at runtime, so no script changes are needed. 
