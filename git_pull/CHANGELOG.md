# Changelog since 9.1.1
- Update home-assistant/base image to 3.24-2026.12.0 (#19)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Use cp -R instead of cp -r in shell scripts (#15)

ShellCheck 0.12.0 reports SC2336 for cp -r because POSIX leaves its
behavior to the implementation. CI picks up the new version because
the app CI workflow runs the unpinned stable ShellCheck. That broke
the ShellCheck job in unrelated PRs.

Use cp -R, which POSIX defines. GNU and BusyBox cp treat both flags
the same, so the copy does not change. 
- Update home-assistant/base image to 3.24-2026.11.1 (#12)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update home-assistant/workflows action to v0.1.2 (#11)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
