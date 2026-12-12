# Nora models

The speech model Nora's Qur'an Practice mode downloads on first use. Files are attached to
the [releases](../../releases), not kept in the repository.

## whisper-base-ar-quran, Core ML

- Source model: [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran), Apache License 2.0.
- These files are that model converted to Core ML for [WhisperKit](https://github.com/argmaxinc/WhisperKit). The weights are unchanged apart from the conversion.
- `tokenizer.json` and `tokenizer_config.json` come from [openai/whisper-base](https://huggingface.co/openai/whisper-base), Apache License 2.0.

A release has no folders, so a path such as `AudioEncoder.mlmodelc/weights/weight.bin` is
stored as `AudioEncoder.mlmodelc__weights__weight.bin`. `SHA256SUMS` lists every file.

Distributed under the Apache License 2.0; see `LICENSE`.
