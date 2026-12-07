# Changelog since 3.7.1
- Update wyoming-faster-whisper to 3.11.1 (#37)

* Update wyoming-faster-whisper to 3.11.0

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* Exclude the Hugging Face blob store from backups

huggingface_hub 2.x, which the app has shipped since 3.7.0, keeps the model
files in /data/blobs and only symlinks to them from /data/models--*, so
"models*" no longer kept the downloaded models out of backups.

Update wyoming-faster-whisper to 3.11.1.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> 
- Update home-assistant/workflows action to v0.2.0 (#36)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
