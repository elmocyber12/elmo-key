# Third-party notices: ELMO_key voice input (Ctrl+Shift+M)

Voice input runs only on this PC. The microphone audio is never sent
anywhere and is not saved. Files: mozc_elmo_voice.exe and the files in
`elmo_voice\`.

## NVIDIA Parakeet TDT-CTC 0.6B Japanese (speech recognition model)

- Model: nvidia/parakeet-tdt_ctc-0.6b-ja — https://huggingface.co/nvidia/parakeet-tdt_ctc-0.6b-ja
- Author: NVIDIA
- License: Creative Commons Attribution 4.0 International (CC BY 4.0),
  https://creativecommons.org/licenses/by/4.0/
- Used as converted to ONNX (int8) by the sherpa-onnx project:
  sherpa-onnx-nemo-parakeet-tdt_ctc-0.6b-ja-35000-int8,
  https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models
- Included files: elmo_voice\model.int8.onnx, elmo_voice\tokens.txt
  (not modified by ELMO_key; only the CTC branch of the model is used).

## Silero VAD (finds where sentences start and end)

- https://github.com/snakers4/silero-vad — Copyright (c) 2020-present Silero Team
- MIT License → silero-vad-LICENSE.txt
- Included file: elmo_voice\silero_vad.onnx

## sherpa-onnx 2.0.4 (speech recognition runtime)

- https://github.com/k2-fsa/sherpa-onnx — Copyright (c) Xiaomi Corporation and sherpa-onnx contributors
- Apache License 2.0 → Apache-2.0.txt
- Included file: sherpa-onnx-c-api.dll (prebuilt release
  sherpa-onnx-v2.0.4-win-x64-shared-MD-Release-no-tts-lib, not modified)
- Components inside it → sherpa-onnx-components.txt

## ONNX Runtime 1.28.2

- https://github.com/microsoft/onnxruntime — Copyright (c) Microsoft Corporation
- MIT License → onnxruntime-LICENSE.txt
- Components inside it → onnxruntime-ThirdPartyNotices.txt
  (Eigen is MPL 2.0; its source for the version ONNX Runtime 1.28.2 uses,
  commit 1d8b82b0740839c0de7f1242a3585e3390ff5f33, is available at
  https://github.com/eigen-mirror/eigen/archive/1d8b82b0740839c0de7f1242a3585e3390ff5f33.zip ;
  ELMO_key does not modify Eigen.)
- Included files: onnxruntime.dll, onnxruntime_providers_shared.dll
