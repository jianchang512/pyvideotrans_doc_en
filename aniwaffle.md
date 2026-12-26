---
title: Aniwaffle Voice Synthesis
date: 2026-12-25 14:33:00
description: Aniwaffle offers anime-style character voices for English and Japanese dubbing, with emotion and sound tags and native stereo
---

## Aniwaffle Voice Channel

**What is it?**

Aniwaffle is an online text-to-speech service with anime-style character voices for English and Japanese. The same voice speaks both languages.

**Features:**
- Anime-style character voices in English and Japanese
- Tags for emotions, whispering and sounds such as laughing
- Native stereo that places the voice close to the left or right ear, for ASMR and headphone listening
- Voices from your own Aniwaffle workspace

**Prerequisites:**
- pyVideoTrans in a version after 4.21
- An Aniwaffle account and API Key

## Get Your API Key

1. Log in to Aniwaffle and open https://aniwaffle.com/app/keys
2. Click **Create API key**, enter a name and create the key
3. **Copy and save it immediately** — the full key is only shown once

## Using It in pyVideoTrans

### Step 1: Enter Your API Key

1. Open pyVideoTrans
2. Go to **Menu → TTS Settings → Aniwaffle TTS**
3. Paste the API Key into **Secret Key (SK)**
4. Select a **Model**:

| Model | Use it for |
|-------|------------|
| `waffle:0.1-flash-preview` | Everyday dialogue, default |
| `waffle:0.1-preview` | Expressive character acting |
| `waffle:0.1-stereo-preview` | Stereo with the voice on the left or right |

5. Click the **Test** button
6. If it says `Test Ok`, click **Save Changes**

### Step 2: Select a Voice

1. Return to the main interface
2. Select `Aniwaffle` from the **TTS Service** dropdown
3. Select English or Japanese as the **Target** language
4. Choose a voice from the **Voices** dropdown, for example `Kohana`

> **Note**: On the command line, use the voice name or its ID, for example `--tts_type 42 --voice_role Kohana` or `--voice_role builtin_voice_068`.

### Updating the Voice List

The built-in voices are already in the list. To add the voices of your own workspace:

1. Go to **Menu → TTS Settings → Aniwaffle TTS**
2. Click **Update my voice** and wait for it to complete
3. On the main interface, choose the voice again, because the update resets it to `No`

## Emotion, Sound and Position Tags

Tags direct how a line is spoken. See the full list of [emotion and sound tags](https://aniwaffle.com/docs/emotion-tags) and [position tags](https://aniwaffle.com/docs/stereo).

When you translate a single video, you can add tags before dubbing starts:

1. In the **Edit Subtitles & Assign Voice Roles** window, stop the countdown
2. Double-click the subtitle text and add the tags
3. Click **Save Changes & Proceed**

Write sounds in square brackets. For all other tags, write `&lt;` and `&gt;` instead of `<` and `>`, because plain angle tags are removed when the subtitles are read.

**Example 1: A happy line, then a laugh**

```
&lt;happy&gt;The cat ate the first slice!&lt;/happy&gt; [laughing]
```

**Example 2: A whisper into the left ear**

Position tags need the model `waffle:0.1-stereo-preview`.

```
&lt;left:near&gt;&lt;whispering&gt;Can you hear the rain?&lt;/whispering&gt;&lt;/left:near&gt;
```

> **Note**: Tags written with `&lt;` and `&gt;` do not show up in burned-in subtitles. Sound tags in square brackets do.

## Important Notes

1. **Commercial use**: Of the built-in voices only Kohana, Miharu and Shiho may be used commercially, and that also requires [eligible account access](https://aniwaffle.com/docs/api-reference#billing)
2. **Dubbing speed**: The manual dubbing speed has no effect on this channel. Automatic speed-up to fit the subtitles works
3. **Concurrency**: If more lines are dubbed at once than your account allows, the extra lines wait
4. **Dubbing again**: Starting a task again can charge again for lines that are not in the cache

## Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `HTTP 401 unauthorized` | Invalid API Key | Check the key, or create a new one |
| `HTTP 402 insufficient_credit` | The line is longer than your account allows, or the balance is too low | Shorten the line or check your account |
| `HTTP 403 capability_disabled` with the stereo model | No [stereo trials](https://aniwaffle.com/docs/api-reference#billing) are left on a Free or Starter account. Each subtitle line uses one | Choose another model or check your account |
| No dubbing after updating the voices | The voice is set to `No` | Choose the voice again |
