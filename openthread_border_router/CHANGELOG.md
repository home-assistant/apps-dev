# Changelog since 3.5.0
- Update home-assistant/base-debian image to trixie-2026.12.0 (#59)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Drop automatic disabling of beta mode (#54)

When the previous beta was promoted to stable, a one-time migration was
added which turns off the beta option on the first start. It relies on a
marker file in /data, which is also missing on new installs. Enabling beta
before the first start therefore got reverted, with a misleading warning
about the previous beta now being stable.

The promotion was a while ago, so most installs have migrated by now. Remove
the migration and simply follow the beta option.

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com> 
- Keep OTBR settings across a reset in the beta build (#53)

A reset through the REST API (DELETE /node) re-creates the OpenThread
instance inside the running otbr-agent. The settings which
otbr-agent-configure.sh applied at startup are lost with the old
instance: mDNS ends up with the default host name, and TREL, NAT64 and
the DNS upstream query fall back to their defaults. They only come back
when the app is restarted.

Apply openthread/ot-br-posix#3734, backported to v2026.12.0, to the beta
build. It makes otbr-agent re-apply these settings to the new instance.

Patches for the beta build live in patches/beta and are applied with
git apply. A patch that is already part of the pinned version makes the
build fail, which is the signal to drop it.

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com> 
- Update home-assistant/workflows action to v0.2.0 (#47)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
