# Changelog since 3.4.0
- Update OTBR stable to v2026.11.0 (#45)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com> 
- Replace universal-silabs-flasher with aiospinel (#27)

* Replace universal-silabs-flasher with aiospinel

The app no longer flashes firmware. universal-silabs-flasher was only
used by migrate_otbr_settings.py for its Spinel protocol implementation,
which upstream moved into the standalone aiospinel package in
universal-silabs-flasher 1.2.0 (the old universal_silabs_flasher.spinel
module no longer exists).

Depend on aiospinel directly and open the serial port with serialx
instead of zigpy.serial, which was only pulled in transitively. This
drops zigpy, bellows and their dependencies from the image.

Bump serialx to 1.15.1 and use the per-pin dtr/rts_on_open/close
kwargs, replacing the deprecated rtsdtr_on_open/close.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* Use stdlib logging instead of coloredlogs in migration script

coloredlogs was only installed as a transitive dependency of
universal-silabs-flasher and is imported under __main__, so the
migration would fail at startup without it. Use logging.basicConfig
instead of adding it back as a dependency.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> 
- Update OTBR beta to v2026.12.0 (#43)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update home-assistant/base-debian image to trixie-2026.11.1 (#41)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Move the s6 user bundle to user-bundles.d (#33)

s6-overlay 3.2.3.2, which the base image ships since 2026.10.0, reads
the user bundle from /etc/s6-overlay/user-bundles.d. Defining it under
s6-rc.d still works through a compatibility shim, but every start logs
a deprecation warning, and the shim goes away in the next major
s6-overlay release.

Move contents.d to user-bundles.d/user. The stage 2 hook removes
otbr-web and adds socat-otbr-tcp in that bundle, so point it at the new
location too: with the old path, its rm fails under errexit and
S6_BEHAVIOUR_IF_STAGE2_FAILS=2 halts the container. The type file comes
from s6-overlay's own user-bundles.d/user. 
