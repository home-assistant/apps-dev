# Changelog since 3.6.1
- Update wyoming-faster-whisper to 3.10.0 (#33)

Moves the pins that must match wyoming-faster-whisper 3.10.0: transformers
5.23.0, onnx-asr 0.12.0, sherpa-onnx 2.0.3 and torch 2.15.0.

torchaudio is dropped. It stopped following torch releases at 2.11, so there
is no torchaudio 2.15.0, and its only user here was FunASR's feature
extraction. funasr[knf] installs kaldi-native-fbank for that instead, as
wyoming-faster-whisper's own funasr extra does.

DOCS: 3.10.0 sends German, Spanish, Hungarian, Italian, Dutch, Polish,
Portuguese and Romanian to parakeet v3 under stt_library auto, Bulgarian and
Slovak to Canary (or parakeet v3 with less than 5 GB of memory), and
Lithuanian to LT_ausys. The Recommendations, initial_prompt, sherpa_streaming
and translate notes now say so; sherpa_streaming also no longer names the old
2023 zipformer.

Built and tested before the 3.10.0 tag with wyoming-faster-whisper main
(5a47c69): amd64 and aarch64 images build; on amd64 en (parakeet v2), de/es
(parakeet v3), bg (Canary), zh (SenseVoice without torchaudio), de with
sherpa_streaming (Kroko), transformers, tiny-int8 and vad_clip all transcribe
real recordings; on aarch64 under an emulated Cortex-A72 (no LSE atomics),
SenseVoice, transformers, parakeet v3 and faster-whisper run without SIGILL.

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> 
- Exclude sherpa models from backup. (#30) 
- Update wyoming to v1.12.0 (#31)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update home-assistant/base-debian image to trixie-2026.11.1 (#28)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update funasr to v1.4.29 (#27)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update ctranslate2 to v4.9.1 (#25)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update funasr to v1.4.28 (#24)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Update home-assistant/workflows action to v0.1.2 (#26)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
