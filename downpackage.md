---
title: Download pyVideoTrans Video Translation Software for Free
date: 2026-01-21 08:33:00
description: Free download of pyVideoTrans video translation software
---

# Win10/11 Pre-packaged Version Download

> [macOS/Linux Installation Guide](/deply)

::: details Small donations help sustain open-source development

If this project helps you, please consider a small donation to support ongoing development and maintenance.

- **Donate via ko-fi:** https://ko-fi.com/jianchang512


:::


### v4.20 Full Package (2.7G)

- HuggingFace: https://huggingface.co/mortimerme/repocollect/resolve/main/win-pyvideotrans-v4.20.7z?download=true

### v4.20 Patch (400MB)

> The patch cannot be used standalone — only for overlaying the existing full package. If the app crashes after patching, download the full package. If extracting the patch causes errors, download the full package.

- HuggingFace: https://huggingface.co/mortimerme/repocollect/resolve/main/win-PatchUpdate-v4.20.7z?download=true




::: details Previous versions (v4.19 / v4.03)

> If the new version has bugs, try the previous version.

**v4.20 Full Package (2.7G)**
- HuggingFace: https://huggingface.co/mortimerme/repocollect/resolve/main/win-pyvideotrans-v4.20.7z?download=true

**v4.18 Full Package (2.7G)**
- HuggingFace: https://huggingface.co/mortimerme/repocollect/resolve/main/win-pyvideotrans-v4.18.7z?download=true

**v4.03 Full Package (2.7G)**

- HuggingFace: https://huggingface.co/mortimerme/repocollect/resolve/main/win-pyvideotrans-v4.03-0626.7z?download=true

:::

---


**Extraction notes:**

- Extract the 7z archive. After extraction, locate `sp.exe` and double-click to launch. Do NOT run inside the archive.
- Do NOT extract to the desktop or system folders requiring admin permissions (e.g., `Program Files` on C drive).
- Avoid path issues: extraction path must NOT contain Chinese characters, spaces, or special symbols.
- If 7zip reports errors, try [Bandizip](https://bandisoft.com/bandizip/)

---


## v4.20 ChangeLog

* fix(tts): load the Spanish F5-TTS model with the settings of F5-TTS v0 by @tanishqbaweja in https://github.com/jianchang512/pyvideotrans/pull/1315
* fix(translator): use the Responses API with an api.openai.com URL ending in /responses by @tanishqbaweja in https://github.com/jianchang512/pyvideotrans/pull/1316
* feat(translator): add OpenLLM translation channel by @apewithllm in https://github.com/jianchang512/pyvideotrans/pull/1319
* fix(dubbing): don't reuse cached Audio.cpp dubbing from another model by @tanishqbaweja in https://github.com/jianchang512/pyvideotrans/pull/1321
* fix(tts): speak English ordinals as ordinal words when normalizing text by @nurlanmnn in https://github.com/jianchang512/pyvideotrans/pull/1323
* feat(translator): add AIGROW translation channel by @guglielmo-io in https://github.com/jianchang512/pyvideotrans/pull/1320
* Allow a local Qwen3-ASR checkpoint in the subtitle CLI by @Nathan-Roll1 in https://github.com/jianchang512/pyvideotrans/pull/1324
* chore(translator): rename UberLLM channel to MartLLM by @al-global-tech in https://github.com/jianchang512/pyvideotrans/pull/1325
* fix(dubbing): don't reuse cached dubbing from another model of the channel by @tanishqbaweja in https://github.com/jianchang512/pyvideotrans/pull/1326
* test(tts): expect the full model path that the Audio.cpp channel now passes by @tanishqbaweja in https://github.com/jianchang512/pyvideotrans/pull/1327
* fix(tts): list the voices entered in the TTS API window instead of raising TypeError by @tanishqbaweja in https://github.com/jianchang512/pyvideotrans/pull/1328
* fix(dubbing): don't reuse cached dubbing made with other style settings of the channel by @tanishqbaweja in https://github.com/jianchang512/pyvideotrans/pull/1331
* feat(translator): add onomeo translation channel by @Owaid0723666 in https://github.com/jianchang512/pyvideotrans/pull/1329
* feat(translator): add TeamoRouter subtitle translation channel by @2867297362mjb-sketch in https://github.com/jianchang512/pyvideotrans/pull/1330
* fix(tts): don't fail ChatterBox dubbing when every line comes from the cache by @tanishqbaweja in https://github.com/jianchang512/pyvideotrans/pull/1333
* fix(tts): read decimal digits one by one and $1.5 as fifty cents by @nurlanmnn in https://github.com/jianchang512/pyvideotrans/pull/1337
* fix(settings): keep fractional translation and dubbing delays by @nurlanmnn in https://github.com/jianchang512/pyvideotrans/pull/1336
* fix(recogn): restore the punctuation in video translation without Denoise by @tanishqbaweja in https://github.com/jianchang512/pyvideotrans/pull/1338
* fix(tts): convert only the matched number before a Chinese quantifier by @nurlanmnn in https://github.com/jianchang512/pyvideotrans/pull/1340
* fix(srt): strip opening tags that have attributes by @nurlanmnn in https://github.com/jianchang512/pyvideotrans/pull/1342
* fix(tts): read £ amounts as pounds when normalizing English text by @leninworld in https://github.com/jianchang512/pyvideotrans/pull/1347
* fix(quit): keep .pid status files when cleaning the temp folder by @nurlanmnn in https://github.com/jianchang512/pyvideotrans/pull/1349
* feat(tts): add IndexTTS2 emotion vector control to the Index-TTS channel by @leninworld in https://github.com/jianchang512/pyvideotrans/pull/1350
* feat(translator): add Straitly subtitle translation channel by @HashimSyedUBC in https://github.com/jianchang512/pyvideotrans/pull/1343
* feat(translator): add LLMTR subtitle translation channel by @knowhycodata in https://github.com/jianchang512/pyvideotrans/pull/1345
* feat(translator): add AtmoRouter translation channel by @BeckleyTenriajeng in https://github.com/jianchang512/pyvideotrans/pull/1344
* fix(quit): kill every listed process on Windows by @nurlanmnn in https://github.com/jianchang512/pyvideotrans/pull/1357
* fix(tts): read euro amounts and percent signs when normalizing English text by @leninworld in https://github.com/jianchang512/pyvideotrans/pull/1352
* feat(tts): set the IndexTTS2 emotion per role for the Index-TTS channel by @leninworld in https://github.com/jianchang512/pyvideotrans/pull/1353
* fix(tts): don't reuse cached Index-TTS dubbing from another Index-TTS version by @leninworld in https://github.com/jianchang512/pyvideotrans/pull/1359
* fix(srt): copy subtitles already in the target format in the Batch Subtitle Format Converter by @leninworld in https://github.com/jianchang512/pyvideotrans/pull/1361
* fix(srt): show progress for TXT output in the Batch Subtitle Format Converter by @leninworld in https://github.com/jianchang512/pyvideotrans/pull/1363
* fix(proxy): keep the proxy URL's case by @nurlanmnn in https://github.com/jianchang512/pyvideotrans/pull/1365
* fix(srt): skip ASS drawing commands when converting .ass to SRT by @leninworld in https://github.com/jianchang512/pyvideotrans/pull/1367
* fix(stt): retry Gemini upload errors instead of returning (None, None) by @leninworld in https://github.com/jianchang512/pyvideotrans/pull/1369
* fix(stt): strip MOSS timestamp and speaker tags from chunked results by @nurlanmnn in https://github.com/jianchang512/pyvideotrans/pull/1371
* fix(stt): delete the audio uploaded for Gemini speech recognition by @leninworld in https://github.com/jianchang512/pyvideotrans/pull/1372


