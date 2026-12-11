# Third-party notices

ELMO_key includes third-party software, model files, and generated
dictionary data. This repository publishes ELMO_key's releases and these
notices; ELMO_key's own source code is not published here.

## Bundled runtime and model notices

Platform-specific notices for bundled Zenz runtime and model files are maintained at:

- [src/win32/installer/zenz_runtime/licenses/THIRD_PARTY_NOTICES.md](src/win32/installer/zenz_runtime/licenses/THIRD_PARTY_NOTICES.md)

These notices cover the bundled Zenz GGUF model, llama.cpp / ggml runtime
components, and the local inference privacy note.

Voice input (Windows, ELMO_key 1.3.0 and later) bundles a speech recognition
model and its runtime; the notices are at
[src/win32/installer/elmo_voice_runtime/licenses/VOICE_THIRD_PARTY_NOTICES.md](src/win32/installer/elmo_voice_runtime/licenses/VOICE_THIRD_PARTY_NOTICES.md):

- NVIDIA Parakeet TDT-CTC 0.6B Japanese (nvidia/parakeet-tdt_ctc-0.6b-ja),
  by NVIDIA, CC BY 4.0, as converted to ONNX (int8) by the sherpa-onnx
  project, not modified
- Silero VAD (MIT), sherpa-onnx 2.0.4 (Apache-2.0), ONNX Runtime 1.28.2 (MIT)

## Generated dictionary data

Release-bundled dictionary notices, source revisions and upstream legal
attributions are maintained in
[DICTIONARY_NOTICES.md](src/data/installer/DICTIONARY_NOTICES.md).
The bundled notice also includes `SudachiDict-LEGAL.txt`.

ELMO_key bundles a `daily` dictionary profile generated from dictionary
data derived from the third-party sources below.

### Mozc

* Source: [https://github.com/google/mozc](https://github.com/google/mozc)
* Used for: base dictionary, id.def, dictionary build system
* License note: Mozc code is BSD-3-Clause. Dictionary data under
  `src/data/dictionary_oss/` is mixed; see
  `src/data/dictionary_oss/README.txt` in the upstream Mozc source tree.

### merge-ut-dictionaries

* Source: [https://github.com/utuhiro78/merge-ut-dictionaries](https://github.com/utuhiro78/merge-ut-dictionaries)
* Used for: merge-ut daily dictionary profile
* License note: the pinned upstream README describes the generated
  `mozcdic-ut.txt` as `Mixed`, while its LICENSE file says `Combined`.
  These descriptions are not a single license grant for all entries.
* Data/license note: upstream lists source-specific license notes including
  Japanese Wikipedia-derived data, Mozc dictionary data, id.def, and source code.

### dic-nico-intersection-pixiv (not used in mozc-live)

* mozc-live does not build or bundle the nico/pixiv delta dictionary,
  because the reuse terms of its source data are unclear.

### mozcdic-ut-personal-names

* Source: [https://github.com/utuhiro78/mozcdic-ut-personal-names](https://github.com/utuhiro78/mozcdic-ut-personal-names)
* Used for: personal names dictionary
* License: Apache License, Version 2.0

### Mozkey syntax guard dictionary

* Source: Mozkey (koyasi777), as modified for ELMO_key
* Used for: small grammar-boundary guard dictionary
