---
title: Dubbing & TTS Channels
description: An overview of all available Text-to-Speech (TTS) channels
---

# Dubbing & TTS Channels


Dubbing (TTS) is the third step in video translation. It converts translated subtitle text into speech audio. pyVideoTrans supports 30+ dubbing channels.

> You can also use the dubbing feature independently via the left panel: `Batch Dub Subtitles`. It supports importing multiple SRT subtitle files or TXT files.
>
> The `clone` voice role uses the speaker's original voice timbre from the video to perform voice cloning. This role is only available in the main interface's `Video Translation` feature.
>
> All channels that support the `clone` role also support custom reference audio. This allows you to clone a voice from a 3–10 second audio clip you provide. See [Create and Use Reference Audio](#create-and-use-reference-audio) below for details.
---

## Out of the Box (Free)

No complex configuration required—perfect for beginners.

| Channel | Description | Recommendation |
|------|------|--------|
| [Edge-TTS (Free)](/edgetts) | Microsoft's free interface, natural-sounding voices, supports all languages | ⭐⭐⭐ **Default recommendation** |
| gTTS (Free) | Google TTS, basic quality, requires a VPN in mainland China | ⭐⭐ |

---

## Locally Built-in (Free)

Models are downloaded automatically on first use.

>

| Channel | Description | GPU Acceleration | Supports cloning (`clone` role) | Recommendation |
|------|------|---------|--------|--------|
| [Audio.cpp](/audiocpp) | Choose from 10+ TTS models; the audiocpp binary is downloaded automatically on first use | ✅ | Supports NVIDIA/Metal/Vulkan acceleration | ⭐⭐⭐ |
| [Qwen3-TTS (Built-in)](/qwen-tts) | Supports Chinese, English, Japanese, Korean, German, French, Russian, Portuguese, Spanish, and Italian; relatively slow | Supports NVIDIA/MPS acceleration | ✅ | ⭐⭐⭐ Recommended |
| [F5-TTS (Built-in)](/f5tts) | Chinese, English, Japanese, French, German, Russian, Italian, Spanish, Hindi, Arabic | Supports NVIDIA/MPS acceleration | ✅ | ⭐⭐⭐ |
| [OmniVoice-TTS](/ominivoice) | Supports all built-in languages (built in since v4.05) | Supports NVIDIA/MPS acceleration | ✅ | ⭐⭐⭐ Recommended |
| Confucius-TTS (Built-in) *since v4.06* | Chinese, English, Japanese, Korean, German, French, Spanish, Indonesian, Italian, Thai, Portuguese, Russian, Malay, Vietnamese | Supports NVIDIA/MPS acceleration | ✅ | ⭐⭐⭐ |
| MOSS-TTS-Nano (Built-in) | Chinese, English, German, Spanish, French, Japanese, Italian, Hungarian, Korean, Russian, Persian, Arabic, Polish, Portuguese, Czech, Swedish, Greek, Turkish | Supports NVIDIA/MPS acceleration | ✅ | ⭐⭐ |
| ZipVoice (Built-in) | Chinese and English only | Runs on CPU only | ✅ | ⭐⭐⭐ Recommended |
| [Piper (Built-in)](/vitspiper) | Lightweight, supports 20 languages | Runs on CPU only | ❌ | ⭐⭐ |
| ChatterBox (Built-in) | Arabic, German, Greek, English, Spanish, Finnish, French, Hebrew, Hindi, Italian, Japanese, Korean, Malay, Dutch, Norwegian, Polish, Portuguese, Russian, Swedish, Swahili, Turkish, Chinese | Supports NVIDIA/MPS acceleration | ✅ | ⭐⭐⭐ Recommended |
| Supertonic3 (Built-in) | English, Korean, Japanese, Arabic, Czech, German, Greek, Spanish, French, Hindi, Hungarian, Indonesian, Italian, Dutch, Polish, Portuguese, Romanian, Russian, Swedish, Turkish, Ukrainian, Vietnamese | Runs on CPU only | ❌ | ⭐⭐ |
| [VITS (Built-in)](/vitspiper) | Supports Chinese and English dubbing only | Supports NVIDIA/MPS acceleration | ❌ | ⭐⭐ |
| Higgs-audio-v3 (Built-in) | All built-in languages; requires 20 GB of RAM on CPU only, or more than 10 GB of VRAM with GPU acceleration | Supports NVIDIA/MPS acceleration | ✅ | ⭐⭐ |

> TTS models supported by audio.cpp: omnivoice, qwen3_tts, ming3_tts, confucius4_tts, cosyvoice3, moss_tts_nano, voxcpm2, fish_audio, index_tts2, higgs_audio_tts, dots_tts, firered_audio, breeze_tts, irodori_tts, chatterbox, audio8_tts, moss_tts_local
>
> On first use, ChatterBox requires downloading 2 additional files (besides the model) from github.com into the `models` folder. If the download fails, manually download them from [https://github.com/explosion/spacy-pkuseg/releases/download/v0.0.26/spacy_ontonotes.zip](https://github.com/explosion/spacy-pkuseg/releases/download/v0.0.26/spacy_ontonotes.zip). After downloading, extract the archive to get 2 files, `features.msgpack` and `weights.npz`, and copy them into `software directory/models/pkuser_home`. If the folder does not exist, create it.

**Due to network conditions in mainland China and the large size of the models, automatic downloads may fail. If that happens, [please click here to view model download addresses and manual download instructions](/aboutmodels).**

---

## Locally Self-Deployed

| Channel | Description | Supports cloning (`clone` role) | Recommendation |
|------|------|---------|--------|
| [GPT-SoVITS](/gptsovits) | Supports Chinese, English, Japanese, Korean, and Cantonese | ✅ | ⭐⭐⭐ Recommended |
| [Index-TTS](/gradiowin) | Chinese and English | ✅ | ⭐⭐⭐ Recommended |
| [VoxCPM-TTS](/gradiowin) | Arabic, Burmese, Chinese, Danish, Dutch, English, Finnish, French, German, Greek, Hebrew, Hindi, Indonesian, Italian, Japanese, Khmer, Korean, Lao, Malay, Norwegian, Polish, Portuguese, Russian, Spanish, Swahili, Swedish, Tagalog, Thai, Turkish, Vietnamese | ✅ | ⭐⭐⭐ |
| [CosyVoice](/cosyvoice) | Chinese, English, Japanese, Korean, German, Spanish, French, Italian, Russian | ✅ | ⭐⭐ |
| [FireRed3-TTS](/gradiowin) | Arabic · Cantonese · Chinese · Czech · Dutch · English · Finnish · French · German · Greek · Hindi · Indonesian · Italian · Japanese · Korean · Polish · Portuguese · Romanian · Russian · Spanish · Thai · Turkish · Ukrainian · Vietnamese | ✅ | ⭐⭐ |
| [ChatTTS](/chattts) | Supports Chinese and English | — | ⭐⭐ |
| [Fish-TTS](/fishtts) | Supports all built-in languages | — | ⭐ |
| [Kokoro-TTS](/kokorotts) | Chinese, English, Korean, Italian, Portuguese, German, French, Hindi | — | ⭐ |
| [Spark-TTS](/gradiowin) | Chinese and English | ✅ | ⭐⭐ |
| [clone-voice](/clone-voice) | No longer maintained | ✅ | ⭐ |


### Create and Use Reference Audio

> Any dubbing channel that supports voice cloning (where the role list includes `clone`) can use reference audio. Once configured, simply select your reference audio as the voice role, and the software will automatically dub the audio using that voice timbre. Reference audio is configured under `Menu → TTS Settings → Reference Audio Settings`.

#### Step-by-Step Guide
0. Record or trim a `3–10s` audio clip from existing audio. Save it as a `.wav` file, making sure the pronunciation is clear and free of background noise.
1. Open the `Menu → TTS Settings → Reference Audio Settings` window.
2. Enter your reference audio info in the text box using the following format:
```
audio_filename#matching_text_content
```
3. Place the reference audio file inside the `pyVideoTrans_folder/f5-tts` folder (create this folder manually if it doesn't exist).

#### Example

Suppose you have an audio file named `nverguo.wav`, and the spoken words in that audio are "The text content corresponding to the audio". You would enter:

```
nverguo.wav#The text content corresponding to the audio
```

![](https://pvtr2.pyvideotrans.com/1786777915357_image.png)



#### Reference Audio Requirements

| Item | Requirement |
|------|------|
| Format | WAV format (recommended); MP3 and other common formats are also supported |
| Duration | 3–10 seconds |
| Audio Quality | Clear speech, no background noise |
| Text | Must match the spoken words in the audio exactly |


---

## Professional Cloud Services (API Key Required)

| Channel | Description | Rating |
|------|------|--------|
| [Azure TTS](/azuretts) | Microsoft's enterprise-grade voice service | ⭐⭐⭐ |
| [OpenAI TTS](/openaitts) | Industry-leading audio technology | ⭐⭐⭐ |
| [ByteDance TTS 2.0](/doubao2tts) | Authentic Chinese pronunciation | ⭐⭐⭐ |
| [Alibaba Qwen-TTS](/qwen-tts) | Alibaba Cloud text-to-speech | ⭐⭐⭐ |
| [Gemini TTS](/gemini-tts) | Google TTS | ⭐⭐ |
| [Elevenlabs.io](/elevenlabstts) | High-end AI voice generation | ⭐⭐⭐ |
| [302.AI](/302ai) | API aggregation platform | ⭐⭐ |
| [Minimaxi](/minimaxi) | MiniMax TTS (requires paid balance) | ⭐⭐ |
| deepseek | v4.19+,普通话（zh）、粤语（yue）、英语（en）、日语（ja）、韩语（ko）、马来语（ms）、阿拉伯语（ar）、印尼语（id）、泰语（th）、越南语（vi） | ⭐⭐ |
| [Xiaomi TTS](/mitts) | Xiaomi AI Open Platform | ⭐⭐ |
| [Aniwaffle](/aniwaffle) | Anime-style character voices for English and Japanese, with emotion tags and native stereo | — |
| [X.AI TTS](/xaitts) | x.ai platform | ⭐⭐ |


---