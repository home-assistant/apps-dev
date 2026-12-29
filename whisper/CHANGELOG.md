# Changelog since 3.10.0
- Update home-assistant/base-debian image to trixie-2026.12.0 (#49)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Make the Release Drafter config work with both v7 and v8 (#48) 
- Update ctranslate2 to v4.9.5 (#46)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update funasr to v1.5.0 (#45)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Fail the build when a dependency bump breaks a backend (#44)

The build only proved pip could install the pinned versions, so a bump that
broke a backend at runtime still passed CI. torch 2.16.0 (#42) removes
torch.jit.script, which FunASR's Paraformer models use at import time; FunASR
swallows that error, and the model only fails as "not registered" when loaded.

- Run check_backends.py as the last install step: it fails if FunASR did not
  register SenseVoice, Paraformer or Fun-ASR-Nano, and imports each of
  wyoming-faster-whisper's backend modules and transformers' Whisper code.
- Install wyoming-faster-whisper with every extra the app uses, so pip rejects
  a pin outside its requirements (e.g. transformers other than 5.23.0). Install
  CPU torch first and list it again so a conflict fails instead of pulling the
  CUDA build, and run pip check.
- Stop Renovate bumping torch on its own: it follows wyoming-faster-whisper's
  Dockerfile, so its update PRs now say to set TORCH_VERSION from there.

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> 
- Update ctranslate2 to v4.9.4 (#43)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
