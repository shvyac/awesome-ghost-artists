# このシーンを支える生成ツール

[English](TOOLS.md) · [← アーティスト一覧](README.ja.md)

このリストにあるような曲を作れる AI ツールを、用途別にまとめています。対象はボーカル入りの J-POP や恋愛曲、ラガ／ストリート、和ロック、儀式アンビエントなどです。情報は **2026-12-01 時点** のものです。プランやライセンス、モデルのバージョンはよく変わるので、商用で配信する前には必ず各ツールの規約を確認してください。⭐ バッジは GitHub のスター数をリアルタイム表示します(shields.io)。release バッジは GitHub の最新リリース日(YYYY/MM/DD、最終更新時点)を示します。last commit バッジは最新コミット日をリアルタイム表示します(shields.io)。

凡例: 🎤 ボーカル対応 · 🎹 インストのみ · 🇯🇵 日本語歌詞の対応を確認済み、または日本語での利用が多い · 💻 ローカル実行 · ☁️ クラウド

---

## 1. 商用 テキスト→楽曲生成(ボーカル・歌詞あり)

このリストの曲の多くは、おそらくこのどれかで作られています。

| ツール | | 状況(2026-11) | メモ |
| --- | --- | --- | --- |
| [Suno](https://suno.com) | 🎤🇯🇵☁️ | **v6 / v6-wild / v6-mini** を 2026-09-09 に公開(v6 / v6-wild は有料、v6-mini は全員利用可) | このシーンで一番使われているツール。Warner Music とライセンス契約。部分編集、マッシュアップ、音声・画像・動画からの生成に対応。**Echo Scroll**・**Cyana** がクレジットに記載。2026-10 に **Suno Speech**(β)を公開し、ナレーションと伴奏を一度に生成できる。2026-11-13 に **Suno Bridge**(β)を公開。Ableton Live 12 のセッション内で、テンポ・キー・コードに合わせてボーカルや楽器のステムを生成する無料の Mac アプリ(Premier プランが必要、クレジットを消費)。音楽出版社からの提訴も増えている: Reservoir Media(2026-10 提訴、2026-11 に対象を 1,368 曲へ拡大)、2026-11-06 にはエルヴィス・プレスリーの権利者(テネシー州の ELVIS Act を根拠に含む)と Eminem の音楽出版社 Eight Mile Style が提訴。 |
| [Google Lyria 3.5](https://gemini.google/overview/music-generation/) | 🎤🇯🇵☁️ | Lyria 3.5 を 2026-07-29 に公開 | Gemini アプリ、[Flow Music](https://blog.google/innovation-and-ai/models-and-research/google-labs/lyria-3-5/)、[Gemini API](https://ai.google.dev/gemini-api/docs/music-generation) で使える。出力には SynthID の透かしが入る。**Cyana** が Gemini をクレジットに記載。 |
| [ElevenLabs Music](https://elevenlabs.io/docs/overview/capabilities/music) | 🎤☁️ | Music v2.5 を 2026-09 に公開 | 多言語対応。商用利用を前提にしている。ロスレスでダウンロード可能。Music Finetunes(独自スタイルの学習)を追加。v1 は廃止予定。2026-10-19 に動画→音楽 API を追加(動画を最大10本アップロードして曲を付け、効果音を別トラックで出力することもできる)。 |
| [Mureka](https://www.mureka.ai) | 🎤☁️ | V9.5(2026-08-31) | Suno と似たツール。上位プランではステム・MIDI・DAW 形式で書き出せる。 |
| [Udio](https://www.udio.com) | 🎤☁️ | UMG と和解した後、ライセンス済みの「囲い込み型」サービスに移行 | **2025-10 からダウンロード不可**。2026-10 時点でもライセンス済みプラットフォームは未公開。配信されている曲の制作元である可能性は低い。 |
| [Boomy](https://boomy.com) | 🎤☁️ | 稼働中 | 初心者向け。有料プランならストリーミング配信できる。 |

## 2. インスト／BGM 生成

| ツール | | メモ |
| --- | --- | --- |
| [Stable Audio 3](https://stableaudio.com) | 🎹💻☁️ | 2026-05 公開。Small と Medium はモデルの重みも公開。最長およそ6分。 |
| [AIVA](https://www.aiva.ai) | 🎹☁️ | オーケストラ・映画音楽向け。著作権を自分のものにできるのは Pro プランのみ。 |
| [SOUNDRAW](https://soundraw.io) | 🎹☁️ | 東京発。ロイヤリティフリーの BGM で、ライセンスは無期限。 |
| [Mubert](https://mubert.com) | 🎹☁️ | API とクリエイター向けプラン。クリエイタープランの曲はストリーミング配信できない。 |
| [Beatoven.ai](https://www.beatoven.ai) | 🎹☁️ | インド発。動画やポッドキャスト向けのロイヤリティフリー BGM。Maestro モデルは権利処理済みの音楽で学習し、提供したアーティストに収益を分配する。 |

## 3. オープンソース楽曲生成(GitHub／ローカル)

| モデル | | ライセンス | メモ |
| --- | --- | --- | --- |
| [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) ![GitHub stars](https://img.shields.io/github/stars/ace-step/ACE-Step-1.5?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ace-step/ACE-Step-1.5?style=flat) | 🎤🇯🇵💻 | MIT | 歌詞は50以上の言語に対応。VRAM 6GB 程度から動く。最長10分。LoRA 学習に対応。Mac・AMD・CUDA で動作。2026-04 に XL(4B)を追加。 |
| [YuE / YuE2](https://github.com/multimodal-art-projection/YuE) ![GitHub stars](https://img.shields.io/github/stars/multimodal-art-projection/YuE?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/multimodal-art-projection/YuE?style=flat) | 🎤🇯🇵💻 | コードは Apache 2.0(YuE)、YuE2-3B の重みは CC BY-NC 4.0 | 英語・中国語・**日本語**・韓国語に対応。VRAM を多く使う(24GB 以上)。2026-09 に [YuE2-3B](https://huggingface.co/m-a-p/YuE2-3B) を公開(記号的プランニング、ゼロショットカバー、エージェント的編集)。モデルカードの対応言語は中国語・英語のみで、YuE2 の日本語対応は未確認。コミュニティ製の LoRA や GGUF が多い。 |
| [SongGeneration / LeVo 2](https://huggingface.co/tencent/SongGeneration) | 🎤💻 | Tencent 独自(非商用のみ) | 音質が高い。VRAM 10GB 以上が目安。GitHub リポジトリ(tencent-ailab/SongGeneration)は 2026-10-10 時点で 404 のため、Hugging Face の重みにリンク。 |
| [HeartMuLa](https://github.com/HeartMuLa/heartlib) ![GitHub stars](https://img.shields.io/github/stars/HeartMuLa/heartlib?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/HeartMuLa/heartlib?style=flat) | 🎤💻 | Apache 2.0 | 2026年の多言語対応の楽曲生成モデル。 |
| [DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) ![GitHub stars](https://img.shields.io/github/stars/ASLP-lab/DiffRhythm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ASLP-lab/DiffRhythm?style=flat) | 🎤💻 | Apache 2.0 | 拡散モデルで1曲を丸ごと高速に生成する。 |
| [MiniMax Music 3](https://github.com/MiniMax-AI/MiniMax-Music3) ![GitHub stars](https://img.shields.io/github/stars/MiniMax-AI/MiniMax-Music3?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/MiniMax-AI/MiniMax-Music3?style=flat) | 🎤🇯🇵💻 | MiniMax-Music3 Community License | 2026-08-13 公開のオープンウェイト歌詞→楽曲生成モデル([重み](https://huggingface.co/MiniMaxAI/MiniMax-Music3))。最長5分、32kHz ステレオ。日本語ボーカルの生成が報告されている。商用利用の前に独自ライセンスを確認すること。 |
| SongBloom | 🎤💻 | モデルカード参照 | 参照用の音声が必要。公式 GitHub リポジトリ(tencent-ailab/SongBloom)は 2026-10-10 時点で 404。 |
| [InspireMusic / FunMusic](https://github.com/QwenAudio/FunMusic) ![GitHub stars](https://img.shields.io/github/stars/QwenAudio/FunMusic?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/QwenAudio/FunMusic?style=flat) | 🎹💻 | Apache 2.0 | インストのみ。リポジトリは FunAudioLLM/InspireMusic から QwenAudio/FunMusic に移転(2025-05 以降コードの更新なし)。 |
| [MusicGen (AudioCraft)](https://github.com/facebookresearch/audiocraft) ![GitHub stars](https://img.shields.io/github/stars/facebookresearch/audiocraft?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/facebookresearch/audiocraft?style=flat) | 🎹💻 | コードは MIT、重みは CC BY-NC | テキスト→音楽生成の定番ベースライン。 |
| [audio.cpp](https://github.com/0xShug0/audio.cpp) ![GitHub stars](https://img.shields.io/github/stars/0xShug0/audio.cpp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/0xShug0/audio.cpp?style=flat) | 🎤💻 | 独自ライセンス(モデルの重みは元のライセンスに従う) | Python 不要の純 C++(ggml)推論エンジンで、140以上の音声モデルファミリーに対応。ACE-Step 1.5、YuE2、HeartMuLa、MiniMax Music 3、Stable Audio 3 をローカルで動かせる。CUDA・Vulkan・Apple Silicon・Intel(SYCL)・ブラウザ(WebGPU)で動作し、WebUI とサーバー API もある。 |

## 4. AIシンガー／歌声合成

音奏羽アリナ、Cyana、MINORI のような「AIシンガー」を作るためのツールです。メロディは自分で作り、歌声だけを合成させる使い方もできます。

| ツール | | メモ |
| --- | --- | --- |
| [Synthesizer V](https://dreamtonics.com/synthesizerv/) | 🎤🇯🇵💻 | Dreamtonics 製。AI 歌声合成で、日本語ボイスが充実している。現行は Synthesizer V Studio 2 Pro(コーラス用ボイスを追加)。 |
| [VOCALOID7 / VOCALOID6](https://www.vocaloid.com) | 🎤🇯🇵💻 | ヤマハ製。歌声合成の元祖で、AI ボイスバンクもある。**[VOCALOID7](https://www.vocaloid.com/news/news_47) を 2026-11-11 に発売**(2026-10-09 発表。ボイスバンク「asa」と AI Megpoid を同梱)。VOCALOID6 は 6.13.2。 |
| [ACE Studio](https://acestudio.ai) | 🎤🇯🇵💻 | 権利処理済みのボイスが多い AI 歌声合成。現在は ACE Studio 2.0。 |
| [NEUTRINO](https://studio-neutrino.com) | 🎤🇯🇵💻 | 無料で使える日本語の AI 歌声合成。NEUTRINO Tau v3.2.5(2026-10-09)。Web 版「Neutrino Orbit」をα版でテスト中。 |
| [OpenUtau](https://github.com/openutau/OpenUtau) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/openutau/OpenUtau?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/openutau/OpenUtau?style=flat) | 🎤🇯🇵💻 | UTAU の後継となる無料のオープンソース歌声合成ソフト(MIT)。従来の UTAU 音源と DiffSinger の AI 音源の両方に対応し、日本語フォネマイザーやプラグインも使える。Windows / macOS / Linux 対応。 |
| [VoiSona](https://voisona.com/) | 🎤🇯🇵💻 | テクノスピーチ製の日本語 AI 歌声合成。VST3/AU プラグインとしても動く。エディタと「知声」ボイスは無料、他のボイスは有料。 |
| [RVC](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI) ![GitHub stars](https://img.shields.io/github/stars/RVC-Project/Retrieval-based-Voice-Conversion-WebUI?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/RVC-Project/Retrieval-based-Voice-Conversion-WebUI?style=flat) | 🎤💻 | オープンソースの声質変換。自分に権利がある声にだけ使うこと。 |
| [Seed-VC](https://github.com/Plachtaa/seed-vc) ![GitHub stars](https://img.shields.io/github/stars/Plachtaa/seed-vc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Plachtaa/seed-vc?style=flat) | 🎤💻 | 事前学習なしで話し声・歌声を変換できる。リポジトリはアーカイブ済み(読み取り専用)。 |
| [SoulX-Singer](https://github.com/Soul-AILab/SoulX-Singer) ![GitHub stars](https://img.shields.io/github/stars/Soul-AILab/SoulX-Singer?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Soul-AILab/SoulX-Singer?style=flat) | 🎤💻 | F0 や MIDI で制御するオープンソース(Apache-2.0)のゼロショット歌声合成(2026-02)。歌声変換(SVC)モデルもある。対応言語は中国語・英語・広東語(日本語は未記載)。 |

## 5. 仕上げ・配信

| ツール | 役割 |
| --- | --- |
| [Demucs](https://github.com/adefossez/demucs) ![GitHub stars](https://img.shields.io/github/stars/adefossez/demucs?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/adefossez/demucs?style=flat) / [UVR](https://github.com/Anjok07/ultimatevocalremovergui) ![GitHub stars](https://img.shields.io/github/stars/Anjok07/ultimatevocalremovergui?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2023%2F09%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Anjok07/ultimatevocalremovergui?style=flat) | パートごとの分離(オープンソース)。元の facebookresearch/demucs はアーカイブ済みで、作者本人が adefossez/demucs で保守している。 |
| [Moises](https://moises.ai) | パート分離、コード検出、歌詞の書き起こし。Moises Studio を加えた「クリエイティブスイート」に拡大。 |
| [LANDR](https://www.landr.com) | AI マスタリング＋配信 |
| [TuneCore Japan](https://www.tunecore.co.jp) | 配信代行。**de〜ku** がここで「AIミュージッククリエイター」と名乗っている。 |

---

## クラスタ別に合いそうなツール

| クラスタ | 合いそうなツール |
| --- | --- |
| **A. Soft Melodic** | Suno、Lyria 3.5 / Gemini、Mureka。AIシンガー系のプロジェクトは Synthesizer V、ACE Studio、VOCALOID。 |
| **B. Hard Edge** | Suno(荒い質感が欲しいなら v6-wild)、ElevenLabs Music。ダンス・EDM 系の下地は Stable Audio。 |
| **C. Wa Spiritual** | Suno(Echo Scroll がクレジットに記載)。アンビエントや儀式系の下地は Stable Audio や AIVA。AI AINU のように、歌は人間で AI は補助という作り方もある。 |
| **和ロック群** | Suno で J-Rock・和楽器系のプロンプトを使う。日本語歌詞をローカルで作るなら ACE-Step、YuE、MiniMax Music 3(audio.cpp なら Python なしで動かせる)。 |

使っているツールを本人が明かしているアーティストは少数です(README の「AIに関する明示メモ」を参照)。それ以外のこの表の内容は推測で、そのツールで作られたと断定するものではありません。

2026-10-14 から、[YouTube Music は主に生成 AI で作られた曲にラベルを表示](https://blog.youtube/news-and-events/youtube-music-ai-labels/)しています(プレーヤー画面に表示。音楽パートナーの情報と YouTube 独自の検出ツールで判定)。

---

*最終更新: 2026-12-01*
