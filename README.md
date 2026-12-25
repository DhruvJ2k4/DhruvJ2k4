[![Dhruv Jadav · Product engineer working across audio, data and applied AI](img/cover.svg)](https://dhruvj2k4.github.io/)

I build software around decisions people have to make. A guitarist needs to know which way to turn a peg. An analyst needs to know which facts were public last Tuesday. A team using AI needs to see where an answer came from.

I like working directly with users, then following the problem all the way down to the signal processing, database or interface.

**[Play with the projects](https://dhruvj2k4.github.io/)** · [Research & experiments](https://dhruvj2k4.github.io/lab/) · [Connect on LinkedIn](https://www.linkedin.com/in/dhruv-kalpesh-jadav-937993247/)

## Selected work

**01 · [ElectricGuitar101](https://github.com/DhruvJ2k4/ElectricGuitar101)**<br>
A guitar teacher that listens on your device. The tuner turns a reading like −13 cents into “Tighten a little.” [Pluck a string and find the pitch →](https://dhruvj2k4.github.io/work/guitar/)

**02 · [Market data platform](https://github.com/DhruvJ2k4/platform)**<br>
A historical data engine for Indian equities. I built the pipeline to keep future announcements out of past decisions. [Move the market close →](https://dhruvj2k4.github.io/work/market-data/)

**03 · [SquadWriter](https://github.com/DhruvJ2k4/squadwriter)**<br>
A collaborative editor for my team. Reviewers work on separate drafts, compare changes word by word and leave the final merge to the owner. [Review a change →](https://dhruvj2k4.github.io/work/squadwriter/)

**04 · [AI systems](https://dhruvj2k4.github.io/work/ai-systems/)**<br>
I combined vector search and graph retrieval in [KnowledgeGraph-RAG](https://github.com/DhruvJ2k4/KnowledgeGraph-RAG). I also built [Conversation Lab](https://github.com/DhruvJ2k4/bot-conversation-lab) to inspect simulated conversations against a rubric. [Trace an answer →](https://dhruvj2k4.github.io/work/ai-systems/)

## A measurement that changed the design

I compared two pitch detectors with the pitchy library on **180 GuitarSet solo recordings**. My McLeod implementation matched the reference within 50 cents on **96.2%** of eligible pickup frames and **93.0%** of room-mic frames.

Then I watched the tuner needle. Smoothing helped it settle, but the median error grew slightly. That leaves a question for the next session with a beginner. Which display helps them tune faster?

[Benchmark data](https://github.com/DhruvJ2k4/ElectricGuitar101/blob/main/docs/audio/w1-real-guitar.json) · [Needle comparison](https://github.com/DhruvJ2k4/ElectricGuitar101/blob/main/docs/audio/w1-tuner-steadiness.json) · [Reproduction steps](https://github.com/DhruvJ2k4/ElectricGuitar101/tree/main/scripts/audio-eval)
