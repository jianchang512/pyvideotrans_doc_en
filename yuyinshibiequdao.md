---
title: Speech Recognition Channels
description: An overview of all available Speech Recognition (ASR) channels
---

# Speech Recognition Channels

Speech recognition (ASR) is the first step in video translation. It converts the spoken audio or video into subtitle files with timestamps. pyVideoTrans supports 15+ recognition channels.

> If you are not sure what language is spoken in the video, you can use the `Speech-To-Text` feature in the left panel. Set the spoken language to `Auto Detect` and choose a recognition channel with broad language support, such as `faster-whisper/openai-whisper/Omnilingual/Dolphin`.

---

## Local Offline Recognition

Works completely offline without an internet connection. Models are downloaded automatically upon first use.

| Channel | Description | GPU Acceleration | Recommendation |
|------|------|---------|--------|
| [faster-whisper(built-in)](/faster) | Fast and high quality, supports all built-in languages. | Supports NVIDIA GPU acceleration (on Windows, if hardware acceleration is selected but the machine does not support CUDA while supporting Vulkan, it will automatically route to the `Whisper.cpp` channel for execution, so as to make the most of hardware acceleration) | ⭐⭐⭐ **Default recommendation** |
| [openai-whisper(built-in)](/openaiwhisper) | Compared with faster-whisper, higher accuracy but slightly slower speed, supports all built-in languages | Supports NVIDIA GPU acceleration | ⭐⭐⭐ |
| [Aduio.cpp](/audiocpp) | Speech recognition based on Audio.cpp, with multiple optional models (qwenasr/funasr/parakeet/nemotron, etc.), automatically downloads precompiled binaries | Supports NVIDIA/Vulkan/MPS acceleration | ⭐⭐ |
| [Qwen-ASR(built-in)](/qwenasrlocal) | Good Chinese performance, supports most of 10+ major languages, relatively slow speed | Supports NVIDIA/MPS acceleration | ⭐⭐⭐  |
| [FunASR(built-in)](/funasr) | Mainly Chinese and English, good Chinese performance, multiple models available | Supports NVIDIA acceleration | ⭐⭐⭐  |
| Nemotron-3.5-asr-0.6(built-in) | [Latin languages and 40 languages including Japanese, Korean, Vietnamese, etc.](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b#supported-languages) | Supports NVIDIA/MPS acceleration | ⭐⭐ |
| Firered Chinese(built-in) | Supports only Chinese and 20 Chinese dialects | CPU-only | ⭐⭐ |
| Dolphin(built-in) | Dedicated model for Asian languages, supports 40+ East Asian, Southeast Asian, and South Asian languages | CPU-only | ⭐⭐ |
| Omnilingual ASR(built-in) | Supports 1600+ languages, including various niche and rare languages | CPU-only | ⭐⭐ |
| Huggingface_ASR(built-in) | Multiple language models and minority languages available, see below on this page for details | Supports NVIDIA/MPS acceleration | ⭐⭐ |
| Moss-Diarize(built-in) | Supports 50+ languages, can separate speakers simultaneously within 90 minutes; beyond 90 minutes, a separate speaker model is required for separation | Supports NVIDIA/MPS acceleration | ⭐⭐ |
| `Whisper.cpp(built-in)` | Automatically downloads precompiled binary packages on Windows/Linux; on macOS, whisper.cpp needs to be installed separately | Supports NVIDIA/Vulkan/Metal acceleration | ⭐⭐⭐|
| VibeVoice-ASR(built-in) | By Microsoft, multilingual support, extremely VRAM-intensive (not recommended below 15G) | Supports NVIDIA/MPS acceleration | ⭐⭐⭐  |
| [Faster-Whisper-XXL.exe](/xxl) | Windows wrapper version of faster-whisper, **requires additional download** and specifying the exe | Supports NVIDIA acceleration | ⭐⭐ |



> Because models are quite large and network environments vary, automatic downloads might sometimes fail. If a download fails, [click here to view model download links and manual setup instructions](/aboutmodels).

### Model Selection Guide for faster-whisper / openai-whisper

| Model | Speed | Accuracy | VRAM Required |
|------|------|--------|---------|
| tiny | Fastest | Low | ~1GB |
| base | Fast | Low-Medium | ~1GB |
| small | Medium | Medium | ~2GB |
| medium | Slow | High | ~5GB |
| large-v3 | Slowest | Highest | ~8GB |
| large-v3-turbo | Fast | High | ~6GB |

**Recommendation**: `large-v3-turbo` offers the best balance between speed and quality.

---

## Online Recognition

| Channel | Description |
|------|------|
| [Alibaba Cloud Bailian Qwen3-ASR](/qwen-mt) | Requires activating the Alibaba Cloud Bailian service |
| Xiaomi | The mimo-v2.5-asr model works great for Chinese and mixed Chinese-English. [Requires activating the Xiaomi AI platform, topping up, and getting an API key](https://platform.xiaomimimo.com/console/api-keys). Enter it under `Menu -> Translation Settings -> Xiaomi AI` |
| [ByteDance Speech Recognition Large Model Express Edition](/zijierecognmodel) | Outstanding performance on Chinese |
| [Elevenlabs.io Speech Recognition](/elevenlabsrecogn) | Free accounts have strict rate limits and are barely usable |
| [Deepgram.com](/deepgram) | Requires registering for an API Key |
| [Gemini AI](/gemini-recognition) | Strong at recognizing low-resource/minority languages; requires proxy/VPN access in restricted regions |
| deepseek | v4.19+,中文（zh）、粤语（yue）、英语（en）、日语（ja）、韩语（ko）、德语（de）、法语（fr）、西班牙语（es）、葡萄牙语（pt）、意大利语（it）、俄语（ru）、阿拉伯语（ar）、印地语（hi）、印尼语（id）、越南语（vi）、泰语（th）、土耳其语（tr）、马来语（ms）、菲律宾语（fil）、波兰语（pl）、匈牙利语（hu） |
| [302.AI](/302ai) | Apply on 302.ai |
| [OpenAI Speech Recognition API](/openairecogn) | Excellent quality, requires an OpenAI API key (SK key) |

---

## Advanced & Custom

| Channel | Description |
|------|------|
| [Parakeet-tdt(LocalAPI)](/parakeet) | Requires separate manual deployment |
| [WhisperX(LocalAPI)](/whisperx) | Requires separate manual deployment |
| [STT(LocalAPI)](/stt) | Requires separate manual deployment |
| [Whisper.NET](/whisper_net_setup) | Supports AMD GPU acceleration. Requires source code installation and downloading the required DLL files according to the guide |
| [Custom Speech Recognition API](/openairecogn) | Allows you to connect your own custom speech recognition API endpoint |

---

## Available Models for Huggingface_ASR(Built-in)

| Model | Supported Languages |
|------|---------|
| nvidia/parakeet-tdt-0.6b-v3 | en,bg,hr,cs,da,nl,et,fi,fr,de,el,hu,it,lv,lt,mt,pl,pt,ro,sk,sl,es,sv,ru,uk |
| nvidia/nemotron-3.5-asr-streaming-0.6b | [en,bg,hr,cs,ko,ja,vi,.eg 40](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b#supported-languages) |
| reazon-research/japanese-wav2vec2-large-rs35kh | Japanese |
| kotoba-tech/kotoba-whisper-v2.0 | Japanese |
| biodatlab/whisper-th-large-v3 | Thai |
| vinai/Phowhisper-large | Vietnamese |
| anke01/whisper-small-uyghur | Uyghur |
| openai/whisper-large-v3 | All languages |
| zai-org/GLM-ASR-Nano-2512 | Zhipu AI model, excellent for Mandarin and Cantonese |
| Audio8/ARK-ASR-0.6B/3B | Chinese, English, German, Japanese, French, Korean, Spanish, Polish, Italian, Romanian, Hungarian, Czech, Dutch |
| ibm-granite/granite-speech-4.1-2b | English, French, German, Spanish, Portuguese, Japanese |
|nguyenvulebinh/wav2vec2-base-vietnamese-250h|vietnamese|
|sakares/wav2vec2-large-xlsr-thai-demo|thai|
|SiangLao/xlsr-53-lao-asr|lao|
|chuuhtetnaing/whisper-large-v3-myanmar|myanmar|
|1morecupofhottea/whisper-turbo-khmer-v9|khmer|
|anke01/whisper-small-uyghur|uyghur|
|kingabzpro/whisper-large-v3-turbo-urdu|urdu|
|vasista22/whisper-tamil-small|tamil|
|theainerd/Wav2Vec2-large-xlsr-hindi|hindi|
|cautroi/whisper-large-v3-id|Indonesia|
|Khalsuu/filipino-wav2vec2-l-xls-r-300m-official|Filipino|
|navai-uz/whisper-medium-uzbek|uzbek|
|jonatasgrosman/wav2vec2-large-xlsr-53-persian|persian|
|Ghost3454/translynx-pakistani-punjabi-whisper-small|pakistani|
|turkmedstt/whisper-large-v3-turkish-general|turkish|
|anton-l/wav2vec2-large-xlsr-53-mongolian|mongolian|
|HNO333333/w2v-bert-2.0-Tibetan-Amdo|Tibetan|


---