![Chonky: talk to your Mac. It listens, looks at your screen, and does it, with the AI model you choose.](hero.png)

**Chonky is a voice assistant that uses your Mac for you.** Say what you want in plain words. It moves the pointer, types, browses, handles files, and tells you when there is something worth hearing.

### [Download Chonky for Mac](https://github.com/chillstudouest/voxmose-download/releases/latest/download/Vox.dmg)

Apple silicon, macOS 15.2 or later. **Run it free with a model on your Mac, or with your own API key from the service you like.** You can switch at any time in Settings.

See it at work: **[the film](https://chillstudouest.github.io/voxmose-download/)**.

## Any AI model

Chonky is not tied to an AI company. In Settings, Intelligence, choose:

- **The model it comes with**: free, on your Mac, 16 GB of memory or more.
- **Any model from Hugging Face**, GGUF or MLX, downloaded from the settings. Those you have in Ollama or LM Studio show up too.
- **Your API key** with more than 20 services: Cohere, DeepSeek, Gemini, Grok, Groq, Hugging Face, Kimi, Mistral, OpenAI, OpenRouter, Qwen, Together and others.
- **Your own server**, if it speaks the OpenAI format.

| | **On your Mac** | **Online, with your key** |
|---|---|---|
| Price | free | what the service charges you |
| What leaves your Mac | nothing, except web searches and the pages it opens | your words, a picture of your screen, recent exchanges |

Either way, your voice is transcribed on your Mac and the recording never leaves it.

## Things to say

- “Circle the cheapest lamp on this page.”
- “Put the PDFs from my desktop in a folder called Invoices.”
- “In the background, compare three energy providers.”
- “Every morning at 8, tell me the weather in Lyon.”
- “Make me a small timer in the top right corner.”

Longer jobs run in the background and live in the notch.

![The Chonky panel, open from the notch, with one task running and one done](notch.png)

## How it works

![Chonky listens on your Mac, the model you chose picks the next action, Chonky acts, then looks at the screen again until the job is done](how.png)

Say “Pause Chonky” and it waits for “OK Chonky”.

Before it sends, pays, orders or deletes, the app itself stops and asks you. It goes by the names of buttons, so one that shows only an icon can slip through: keep an eye on anything that matters.

## Benchmarks

Measured on a **MacBook Pro with M5 Pro and 24 GB of memory**, in December 2026.

![On the same 100 test requests, the built-in model picks the right action 82 times and one online model 92 times. Median time to choose it: 1.3 seconds on the Mac, 0.9 seconds online](speed.png)

| | **Built-in model** | **One online model** | Measured on |
|---|---|---|---|
| Right action chosen | 82 / 100 | **92 / 100** | the same 100 test requests, one run |
| Time to choose it, median | 1.3 s | **0.9 s** | 40 of them, one at a time |
| Whole request in real use, median | 4.8 s | **1.2 s** | 41 local and 183 online requests |
| Finished within 5 s in real use | 54% | **87%** | the same |
| Memory used by Chonky | 7 GB, about 10 GB at peak | **about 3 GB** | hearing, voice and model together |

How to read this:

- The online column was measured with a single hosted model. Another one will give other numbers.
- The test requests come with a plain test picture. A busy real screen takes longer, above all locally.
- Real use is one person, mostly in French, with different requests in each mode. The local ones date from a day when that mode was still being fixed. Time starts once the sentence is understood.
- Chonky tells what is meant for it from what is not 95 to 96% of the time in conversation, and 91 to 94% on a request out of the blue, in both modes and across six languages. Outside French, the test sentences were translated or written by a model, not spoken by people.

## Install

1. Open the downloaded file and drag Chonky to Applications.
2. Open Chonky. It walks you through the three macOS permissions and the choice of a model, then downloads its speech models (2.8 GB).

Chonky speaks English, French, Spanish, German, Italian and Portuguese. It updates itself; see [what’s new](CHANGELOG.md).
