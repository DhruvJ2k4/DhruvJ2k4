<p><img src="img/hero.svg" width="100%" alt="I build software that hears, sees, reads, remembers and decides. Each word is drawn out of the source code of the project behind it"></p>

I'm dhruv. You can play guitar at my software, or hold up a hand to it.

The guitar app works out which note you hit, on your own device. The sign readers know 24 letters and 20 words so far. The rest of what's here reads PDFs, keeps every version of a prompt, or puts two bots in a conversation and marks it.

[Five to start with](#five-to-start-with) &nbsp;&nbsp; [Three results](#three-results-worth-a-look) &nbsp;&nbsp; [Everything I've made](#everything-ive-made) &nbsp;&nbsp; [What I haven't proved](#what-i-havent-proved) &nbsp;&nbsp; [Say hello](#say-hello)

**Right now, December 2026:** I'm building the guitar teacher, and a trading desk that runs on practice money.

## Five to start with

The letters in each picture are that project's own code.

<a href="https://github.com/DhruvJ2k4/electricguitar101"><img src="img/guitar.svg" width="100%" alt="ElectricGuitar101"></a>

**It hears.** Play into your phone or laptop, and it marks each note: clean, early, late, wrong fret, or missed.

| Read this first | Made with | How far along |
|---|---|---|
| [The two pitch detectors](https://github.com/DhruvJ2k4/electricguitar101/blob/main/app/lab/_dsp/pitch.ts), about 100 lines | TypeScript, Next.js, the browser's own audio | Tuner and first lessons work. Not hosted yet |

<a href="https://github.com/DhruvJ2k4/ASL_alphabets"><img src="img/signs.svg" width="100%" alt="ASL alphabets"></a>

**It sees.** Hold a hand up to a webcam and it names the letter you're signing. [Its sibling](https://github.com/DhruvJ2k4/ASL_liveWordsRecognition_webSockets) reads 20 whole words while you move.

| Read this first | Made with | How far along |
|---|---|---|
| [The finger rules](https://github.com/DhruvJ2k4/ASL_alphabets/blob/main/app.py), one function | Python, MediaPipe, TensorFlow | Finished experiments. Both run |

<a href="https://github.com/DhruvJ2k4/KnowledgeGraph-RAG"><img src="img/graph.svg" width="100%" alt="KnowledgeGraph-RAG"></a>

**It reads.** Upload some PDFs and ask a question. It searches by meaning and by shared ideas, then gives one answer with the page it came from.

| Read this first | Made with | How far along |
|---|---|---|
| [Both searches, one answer](https://github.com/DhruvJ2k4/KnowledgeGraph-RAG/blob/main/KG_RAG_backend/modules/agent.py) | Python, Neo4j, React | Working prototype. Needs your own keys |

<a href="https://github.com/DhruvJ2k4/squadwriter"><img src="img/prompts.svg" width="100%" alt="squadwriter"></a>

**It remembers.** An editor for the long instructions you give an AI. It keeps every version and shows which words changed.

| Read this first | Made with | How far along |
|---|---|---|
| [Who may change what](https://github.com/DhruvJ2k4/squadwriter/blob/main/supabase/migrations/0001_init.sql), as database rules | TypeScript, React, Supabase | Built for my team at work |

<p><img src="img/trades.svg" width="100%" alt="Trading desk"></p>

**It decides.** A program that picks Indian shares by itself, on practice money, and writes down why. The code is private, so this picture is drawn from a made-up log.

| Read this first | Made with | How far along |
|---|---|---|
| Nothing to open yet | Python, Next.js | Started this month. Too early to say if it's any good |

## Three results worth a look

### 1. A string repeats itself, and that's the note

The guitar app slides a copy of the sound along itself until the two line up. Here they line up after 401 samples, which is 110 times a second, which is an A.

<p><img src="img/how-guitar.svg" width="100%" alt="A wave and its copy sliding over it. They line up 401 samples along, which is 110.0 hertz, the note A2"></p>

I wrote two detectors around that idea and scored them on 180 recordings of real players, next to a well-known library given the same 29 ms of sound.

| Right note | Plugged in | Through a room mic |
|---|---|---|
| **McLeod, the one the app uses** | 96.2% | 93.0% |
| YIN, drawn above | 95.5% | 92.0% |
| pitchy, the library | 95.7% | 91.7% |

[The code, the raw numbers and how to rerun it](https://github.com/DhruvJ2k4/electricguitar101#how-often-its-right)

### 2. The fairest loan model rejected everybody

I made 50,000 pretend loan applicants with unfairness built in, and trained four models on them.

<p><img src="img/how-bias.svg" width="100%" alt="Loans approved per 1,000 men and per 1,000 women. In the data 228 and 5. Logistic regression 104 and 0. Decision tree 88 and 1. Random forest 0 and 0. Gradient boosting 29 and 0"></p>

The random forest approved no men and no women. No gap, so it passes a fairness check, and it's still 85% accurate, because most people in the data were turned down anyway. [The whole study](https://github.com/DhruvJ2k4/Bias_Detection_Mitigation-ResearchPaper)

### 3. Pure noise is the sign for "hat"

The word reader looks at your last ten webcam frames together. I sent it ten frames of random dots, and it answered "hat" with a score of 0.61. It has learned 20 words and has never been taught what "nothing" looks like.

<details>
<summary>How it reads a word</summary>
<br>
<p><img src="img/how-words.svg" width="100%" alt="Ten webcam frames go into a MobileNetV2 and GRU network, which returns one word of 20 if it scores more than 0.50"></p>
</details>

<details>
<summary>How the PDF reader finds an answer</summary>
<br>
<p><img src="img/how-graph.svg" width="100%" alt="PDFs are cut into chunks, a language model lists the ideas in each, and the best chunks by meaning and by shared idea go into one answer"></p>
</details>

## Everything I've made

<p><picture>
<source media="(prefers-color-scheme: dark)" srcset="img/time-dark.svg">
<img src="img/time-light.svg" width="100%" alt="When each project was worked on, from Happy.me in May 2025 to the guitar app and the trading desk in December 2026">
</picture></p>

| Project | What it does | Made with | Lines | Now |
|---|---|---|---|---|
| [ElectricGuitar101](https://github.com/DhruvJ2k4/electricguitar101) | Listens to you play and marks every note | TypeScript | 19,600 | Building |
| Trading desk | Picks shares on practice money | Python, TypeScript | private | Building |
| [Market data platform](https://github.com/DhruvJ2k4/platform) | Knows what was public on any past day | Python | 10,800 | Paused |
| [squadwriter](https://github.com/DhruvJ2k4/squadwriter) | Keeps every version of a prompt | TypeScript | 8,300 | Team tool |
| [bot-conversation-lab](https://github.com/DhruvJ2k4/bot-conversation-lab) | Two bots talk, a third one marks it | TypeScript | 2,900 | Team tool |
| [ASL live words](https://github.com/DhruvJ2k4/ASL_liveWordsRecognition_webSockets) | Reads 20 signed words from a webcam | Python | 500 | Finished |
| [ASL alphabets](https://github.com/DhruvJ2k4/ASL_alphabets) | Reads 24 signed letters from a webcam | Python | 260 | Finished |
| [KnowledgeGraph-RAG](https://github.com/DhruvJ2k4/KnowledgeGraph-RAG) | Answers questions about your PDFs | Python, TypeScript | 4,100 | Prototype |
| [Bias in loan models](https://github.com/DhruvJ2k4/Bias_Detection_Mitigation-ResearchPaper) | Shows how models copy unfairness | Python | 700 | Research |
| [Query anomaly detector](https://github.com/DhruvJ2k4/Query_Anomaly_detector) | Finds worrying searches without labels | Python | notebooks | Finished |
| [Happy.me](https://github.com/DhruvJ2k4/Happy.me-Chatbot) | Reads your mood before it replies | Python, TypeScript | 1,200 | Finished |

Every project page says how to run it, what to look at first, and what it gets wrong.

## What I haven't proved

- Nobody has learned guitar with the guitar app yet.
- The sign readers have no accuracy figure, because I haven't measured them on enough people.
- I don't know yet whether the PDF reader's graph beats plain search.
- The trading desk has no result worth showing.

## Say hello

Played with something? I'd like to know what happened, above all if it broke. Open an issue on that project and tell me what you did.
