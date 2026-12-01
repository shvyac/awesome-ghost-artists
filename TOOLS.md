# Generation Tools Behind the Scene

[日本語版はこちら / Japanese](TOOLS.ja.md) · [← Artist list](README.md)

AI tools that can make songs like the ones in this list: vocal J-pop and love songs, ragga and street tracks, and Wa-rock or ritual ambient. The tools are grouped by what they do. Status is **as of 2026-12-01**. Plans, licenses and model versions change often, so check each tool's own terms before you release anything commercially. ⭐ badges show live GitHub star counts (via shields.io); release badges show the date of the latest GitHub release (YYYY/MM/DD, as of the last refresh); last-commit badges show live commit activity (via shields.io).

Legend: 🎤 vocals · 🎹 instrumental only · 🇯🇵 Japanese lyrics confirmed or widely used · 💻 runs locally · ☁️ cloud service

---

## 1. Commercial text-to-song (vocals + lyrics)

Most tracks in this list were probably made with one of these.

| Tool | | Status (2026-11) | Notes |
| --- | --- | --- | --- |
| [Suno](https://suno.com) | 🎤🇯🇵☁️ | **v6 / v6-wild / v6-mini** released 2026-09-09 (v6 / v6-wild paid, v6-mini for all) | The dominant tool in this scene. Licensing deal with Warner Music. Section editing, mashups and audio/image/video prompts. Credited by **Echo Scroll** and **Cyana**. **Suno Speech** (beta, 2026-10) generates spoken narration and a matching backing track in one pass. **Suno Bridge** (beta, 2026-11-13) is a free Mac app that generates vocal and instrument stems inside Ableton Live 12 sessions, following the session's tempo, key and chords (Premier plan, uses credits). Faces more publisher suits: Reservoir Media (filed 2026-10, amended 2026-11 to 1,368 works) and, filed 2026-11-06, Elvis Presley rightsholders (citing Tennessee's ELVIS Act) and Eminem's publisher Eight Mile Style. |
| [Google Lyria 3.5](https://gemini.google/overview/music-generation/) | 🎤🇯🇵☁️ | Lyria 3.5 released 2026-07-29 | Available in the Gemini app, [Flow Music](https://blog.google/innovation-and-ai/models-and-research/google-labs/lyria-3-5/) and the [Gemini API](https://ai.google.dev/gemini-api/docs/music-generation). Outputs carry a SynthID watermark. **Cyana** credits Gemini. |
| [ElevenLabs Music](https://elevenlabs.io/docs/overview/capabilities/music) | 🎤☁️ | Music v2.5 released 2026-09 | Multilingual, marketed for commercial use, lossless downloads. Music Finetunes (custom-trained styles) added; v1 to be deprecated. Video-to-music API (2026-10-19) scores up to 10 uploaded clips, with optional sound effects as separate tracks. |
| [Mureka](https://www.mureka.ai) | 🎤☁️ | V9.5 (2026-08-31) | Similar to Suno. Higher plans export stems, MIDI and DAW files. |
| [Udio](https://www.udio.com) | 🎤☁️ | Licensed "walled garden" after the UMG settlement | **Downloads disabled since 2025-10** and the licensed platform had still not launched as of 2026-10, so it is unlikely to be a source for distributed tracks. |
| [Boomy](https://boomy.com) | 🎤☁️ | Active | Entry-level. Paid plans can distribute to streaming services. |

## 2. Instrumental / BGM generators

| Tool | | Notes |
| --- | --- | --- |
| [Stable Audio 3](https://stableaudio.com) | 🎹💻☁️ | Released 2026-05. Small and Medium are open weights. Up to about 6 minutes. |
| [AIVA](https://www.aiva.ai) | 🎹☁️ | Orchestral and cinematic. You own the copyright only on the Pro plan. |
| [SOUNDRAW](https://soundraw.io) | 🎹☁️ | From Tokyo. Royalty-free BGM with a perpetual license. |
| [Mubert](https://mubert.com) | 🎹☁️ | API and creator plans. Creator output cannot go to streaming services. |
| [Beatoven.ai](https://www.beatoven.ai) | 🎹☁️ | From India. Royalty-free BGM for videos and podcasts. Its Maestro model is trained on licensed music, with payouts to contributing artists. |

## 3. Open-source song generation (GitHub / local)

| Model | | License | Notes |
| --- | --- | --- | --- |
| [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) ![GitHub stars](https://img.shields.io/github/stars/ace-step/ACE-Step-1.5?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ace-step/ACE-Step-1.5?style=flat) | 🎤🇯🇵💻 | MIT | Lyrics in 50+ languages. Runs in about 6 GB of VRAM. Songs up to 10 minutes. LoRA training. Mac, AMD and CUDA. XL (4B) added 2026-04. |
| [YuE / YuE2](https://github.com/multimodal-art-projection/YuE) ![GitHub stars](https://img.shields.io/github/stars/multimodal-art-projection/YuE?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/multimodal-art-projection/YuE?style=flat) | 🎤🇯🇵💻 | Apache 2.0 code (YuE); YuE2-3B weights CC BY-NC 4.0 | Supports English, Chinese, **Japanese** and Korean. Needs a lot of VRAM (24 GB or more). [YuE2-3B](https://huggingface.co/m-a-p/YuE2-3B) released 2026-09 (symbolic planning, zero-shot covers, agentic editing); its model card lists only zh/en, so Japanese support in YuE2 is unconfirmed. Many community LoRAs and GGUFs. |
| [SongGeneration / LeVo 2](https://huggingface.co/tencent/SongGeneration) | 🎤💻 | Tencent (non-commercial) | High audio quality. About 10 GB or more of VRAM. The GitHub repo (tencent-ailab/SongGeneration) returns 404 as of 2026-10-10, so this links the Hugging Face weights. |
| [HeartMuLa](https://github.com/HeartMuLa/heartlib) ![GitHub stars](https://img.shields.io/github/stars/HeartMuLa/heartlib?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/HeartMuLa/heartlib?style=flat) | 🎤💻 | Apache 2.0 | Multilingual song foundation model, 2026. |
| [DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) ![GitHub stars](https://img.shields.io/github/stars/ASLP-lab/DiffRhythm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ASLP-lab/DiffRhythm?style=flat) | 🎤💻 | Apache 2.0 | Fast full-song generation with diffusion. |
| [MiniMax Music 3](https://github.com/MiniMax-AI/MiniMax-Music3) ![GitHub stars](https://img.shields.io/github/stars/MiniMax-AI/MiniMax-Music3?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/MiniMax-AI/MiniMax-Music3?style=flat) | 🎤🇯🇵💻 | MiniMax-Music3 Community License | Open-weight lyrics-to-song model released 2026-08-13 ([weights](https://huggingface.co/MiniMaxAI/MiniMax-Music3)). Songs up to 5 minutes, 32 kHz stereo. Japanese vocals reported. Check the custom license before commercial use. |
| SongBloom | 🎤💻 | see model card | Needs a reference audio clip. The official GitHub repo (tencent-ailab/SongBloom) returns 404 as of 2026-10-10. |
| [InspireMusic / FunMusic](https://github.com/QwenAudio/FunMusic) ![GitHub stars](https://img.shields.io/github/stars/QwenAudio/FunMusic?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/QwenAudio/FunMusic?style=flat) | 🎹💻 | Apache 2.0 | Instrumental only. The repo moved from FunAudioLLM/InspireMusic to QwenAudio/FunMusic (no code pushes since 2025-05). |
| [MusicGen (AudioCraft)](https://github.com/facebookresearch/audiocraft) ![GitHub stars](https://img.shields.io/github/stars/facebookresearch/audiocraft?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/facebookresearch/audiocraft?style=flat) | 🎹💻 | MIT code / CC BY-NC weights | Classic text-to-music baseline. |
| [audio.cpp](https://github.com/0xShug0/audio.cpp) ![GitHub stars](https://img.shields.io/github/stars/0xShug0/audio.cpp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/0xShug0/audio.cpp?style=flat) | 🎤💻 | Own license (weights keep their original licenses) | Pure C++ (ggml) engine for 140+ audio model families with no Python. Runs ACE-Step 1.5, YuE2, HeartMuLa, MiniMax Music 3 and Stable Audio 3 locally on CUDA, Vulkan, Apple Silicon, Intel (SYCL) and in the browser (WebGPU), with a WebUI and server API. |

## 4. AI singers / singing voice synthesis

For "AI singer" personas such as 音奏羽アリナ, Cyana and MINORI. You can write the melody yourself and give the voice to a synth.

| Tool | | Notes |
| --- | --- | --- |
| [Synthesizer V](https://dreamtonics.com/synthesizerv/) | 🎤🇯🇵💻 | Dreamtonics. AI singing voices, strong Japanese voicebank lineup. Current version: Synthesizer V Studio 2 Pro (choir voices added). |
| [VOCALOID7 / VOCALOID6](https://www.vocaloid.com) | 🎤🇯🇵💻 | Yamaha. The original vocal synth, with AI voicebanks. **[VOCALOID7](https://www.vocaloid.com/news/news_47) released 2026-11-11** (announced 2026-10-09; bundled "asa" voicebank and AI Megpoid). VOCALOID6 is at 6.13.2. |
| [ACE Studio](https://acestudio.ai) | 🎤🇯🇵💻 | AI singing with many licensed voices. Now ACE Studio 2.0. |
| [NEUTRINO](https://studio-neutrino.com) | 🎤🇯🇵💻 | Free Japanese neural singing synthesis. NEUTRINO Tau v3.2.5 (2026-10-09); a web version, Neutrino Orbit, is in alpha testing. |
| [OpenUtau](https://github.com/openutau/OpenUtau) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/openutau/OpenUtau?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/openutau/OpenUtau?style=flat) | 🎤🇯🇵💻 | Free, open-source successor to UTAU (MIT). Supports classic UTAU voicebanks and DiffSinger AI voicebanks, with Japanese phonemizers and a plugin system. Desktop for Windows, macOS and Linux. |
| [VoiSona](https://voisona.com/) | 🎤🇯🇵💻 | Techno-Speech. Japanese AI singing synthesis, also runs as a VST3/AU plugin. The editor and the 知声 voice are free; other voices are paid. |
| [RVC](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI) ![GitHub stars](https://img.shields.io/github/stars/RVC-Project/Retrieval-based-Voice-Conversion-WebUI?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/RVC-Project/Retrieval-based-Voice-Conversion-WebUI?style=flat) | 🎤💻 | Open-source voice conversion. Only use voices you have rights to. |
| [Seed-VC](https://github.com/Plachtaa/seed-vc) ![GitHub stars](https://img.shields.io/github/stars/Plachtaa/seed-vc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Plachtaa/seed-vc?style=flat) | 🎤💻 | Zero-shot voice and singing conversion. The repo is now archived (read-only). |
| [SoulX-Singer](https://github.com/Soul-AILab/SoulX-Singer) ![GitHub stars](https://img.shields.io/github/stars/Soul-AILab/SoulX-Singer?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Soul-AILab/SoulX-Singer?style=flat) | 🎤💻 | Open-source (Apache-2.0) zero-shot singing voice synthesis controlled by F0 or MIDI (2026-02), plus an SVC model. Documented languages: Mandarin, English and Cantonese. |

## 5. Post-production & release

| Tool | Role |
| --- | --- |
| [Demucs](https://github.com/adefossez/demucs) ![GitHub stars](https://img.shields.io/github/stars/adefossez/demucs?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/adefossez/demucs?style=flat) / [UVR](https://github.com/Anjok07/ultimatevocalremovergui) ![GitHub stars](https://img.shields.io/github/stars/Anjok07/ultimatevocalremovergui?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2023%2F09%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Anjok07/ultimatevocalremovergui?style=flat) | Stem separation (open source). The original facebookresearch/demucs repo is archived; the original author maintains it at adefossez/demucs. |
| [Moises](https://moises.ai) | Stems, chords, lyric transcription. Now a "creative suite" with Moises Studio. |
| [LANDR](https://www.landr.com) | AI mastering + distribution |
| [TuneCore Japan](https://www.tunecore.co.jp) | Distribution. Used by **de〜ku**, who describes themselves as an AI music creator there. |

---

## Which tools fit which cluster?

| Cluster | Likely tools |
| --- | --- |
| **A. Soft Melodic** | Suno, Lyria 3.5 / Gemini, Mureka. AI-singer projects use Synthesizer V, ACE Studio or VOCALOID. |
| **B. Hard Edge** | Suno (v6-wild for grittier textures), ElevenLabs Music. Dance and EDM beds from Stable Audio. |
| **C. Wa Spiritual** | Suno (credited by Echo Scroll), plus Stable Audio or AIVA for ambient and ritual beds. Human vocals + AI assist, as in AI AINU. |
| **Wa-rock group** | Suno with J-rock / 和楽器 prompts. ACE-Step, YuE or MiniMax Music 3 for local Japanese lyrics (audio.cpp runs them without Python). |

Only a few artists state which tool they use (see "Explicit AI notes" in the README). The rest of this table is inference, not attribution.

Since 2026-10-14, [YouTube Music labels songs created primarily with generative AI](https://blog.youtube/news-and-events/youtube-music-ai-labels/) on the player page, using partner information and its own detection tools.

---

*Last updated: 2026-12-01*
