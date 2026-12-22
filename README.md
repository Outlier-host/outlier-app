<div align="center">

# Outlier

### AI without the data center.

**Outlier runs open AI models on your own Mac or Windows PC. Free to chat, no account, and chat works offline once a model is downloaded.**

[Download for Mac or Windows](https://outlier.host/download/?utm_source=github) · [Website](https://outlier.host/?utm_source=github) · [Discord](https://discord.gg/Hapennmdn9)

**Outlier Pro: 50% off, only $19.50 until December 24, then 33% off, only $26.13 until January 31.** One payment, up to 3 computers. [Pricing](https://outlier.host/pricing/?utm_source=github)

</div>

---

## Free and Pro

| | What you get |
|---|---|
| **Free** (Mac and Windows) | Nano and Lite, chat, saved chats, 8K of context |
| **Pro on Mac** | Four bigger models, coding agent, web research, memory, projects, up to 128K of context |
| **Pro on Windows** | Web search, projects, memory across chats, and more than 8K of context when the PC has the memory for it. Windows runs Nano and Lite; the bigger models need a Mac |

Pro is paid once, with no subscription, and has a 30-day refund: email matt@outlier.host with your order number.

## Models

| Model | Built on | Plan | Download | Least memory |
|---|---|---|---|---|
| Nano | Qwen3.5-4B | Free | 2.37 GB | 6 GB (any M1 Mac) |
| Lite | Qwen3.5-9B | Free | 5.04 GB | 12 GB |
| Quick | Gemma 4 26B | Pro, Mac | 15.61 GB | 16 GB, better with 24 |
| Core | Qwen3.6-27B | Pro, Mac | 15.13 GB | 24 GB |
| Vision 3.8 | Qwen3.8-27B | Pro, Mac | 15.5 GB | 24 GB |
| Plus | Qwen3.5-397B | Pro, Mac | 209 GB | 64 GB, better with 128 |

The models were made by their makers (Qwen and Google). Memory figures are worked out from file sizes, not tested on every Mac.

On a 64 GB Mac, Plus reads most of the model from the SSD as it answers. It is slow there: 2.0 tokens a second and 79 seconds to the first token, measured on version 1.11.593 on 24 June 2026 ([method](https://outlier.host/data/?utm_source=github)).

## Measured

Core, on version 1.11.804, 24 August 2026: MMLU 179 of 200 (89.5%, margin 4 to 7 points) and HumanEval 156 of 164 (95.1%; an old public test, probably in the training data). Raw data and method: [outlier.host/data](https://outlier.host/data/?utm_source=github).

## When it goes online

To download a model, check for updates and check a Pro licence, and for web search when you turn that on. A cloud model is used only if you add your own API key. Details: [privacy](https://outlier.host/privacy.html?utm_source=github).

## Requirements

- **Mac:** M1 or newer, macOS 15 or later. No Intel Macs. Signed and notarized.
- **Windows:** 10 22H2 or 11, 64-bit x86 with AVX2. Signed by Kerr & Company LLC.
- No Linux or phone app.

## Questions

**Is it as good as Claude or another cloud AI?** Not on the hardest work, and we don't claim it. It is for work you want to run on your own computer with no meter.

**Is it open source?** No. The app and its engine are private (provisional patents filed). The model files are on Hugging Face: [Outlier-Ai](https://huggingface.co/Outlier-Ai). This repository is for information and [Issues](https://github.com/Outlier-host/outlier-app/issues).

---

<div align="center">

**Built solo in Grand Rapids, Michigan · Kerr & Company LLC**

</div>
