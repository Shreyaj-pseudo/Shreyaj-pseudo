# Shreyaj Pal Choudhury

![Software engineering and applied AI workbench with a custom CRT illustration. Toronto, Ontario.](workbench.svg)

**University of Toronto · Engineering Science, Machine Intelligence**  
I build and evaluate AI systems. At UHN, I investigate recurring failures in Python jobs that support clinical research.

[Resume](https://drive.google.com/file/d/17yHPQFcBXMkTHwpbDx_h0SSDXCNznnl4/view?usp=drive_link) · [LinkedIn](https://www.linkedin.com/in/shreyaj-pal-choudhury-826465271/) · [Email](mailto:shreyaj.palchoudhury@mail.utoronto.ca) · [Hugging Face](https://huggingface.co/Shreyaj-pseudo)

Open to **2027 software engineering and applied AI internships** and **PEY co-op**.

## AI Chess Coach

<a href="https://github.com/Shreyaj-pseudo/AI-Chess-Coach"><img src="chess-coach.svg" alt="AI Chess Coach illustration showing the opening move Nf3 from g1 to f3." width="760" /></a>

I'm building a local-first coach that uses engine evidence to explain why a move matters. The current workbench replays PGNs, analyzes moves with Stockfish, and surfaces board facts for coaching explanations. The integrated coaching experience is in development.

**[Explore AI Chess Coach on GitHub →](https://github.com/Shreyaj-pseudo/AI-Chess-Coach)**

## Experiment log

![Before and after results for TTC audio detection, DORL geometric coverage, and FireCompass retrieval.](benchmarks.svg)

- **TTC Innovation · 30% → 95% scream/shout F1.** Built a Python scoring pipeline and evaluated an embedded audio detector across 20 field sessions.
- **U of T DORL Lab · ~13% → 71% geometric coverage.** Shaped rewards for RL agents designing EV battery cooling channels. The new baseline averaged 71% across three packs.
- **FireCompass · 50% → 83% retrieval accuracy.** Added hybrid search and metadata filtering, then measured the change across 200 benchmark prompts.

## ![Selected work](section-work.svg)

### `./` [Sentient Signals](https://github.com/Shreyaj-pseudo/Sentient-Signal)

A local multimodal speech-understanding prototype with emotion classification and interruptible browser responses.

Whisper transcribes speech. MiniLM and wav2vec2 encode text and audio for emotion classification.

- Evaluated on 2,610 held-out MELD clips.
- CPU thread tuning cut median feature-extraction latency from 536 ms to 268 ms.
- Controlled experiments found audio fusion did not outperform text alone on macro-F1.
- Bounded WebSocket inference and stale-turn cancellation.

`PyTorch` · `Whisper` · `wav2vec2` · `MiniLM` · `WebSockets`

[Source](https://github.com/Shreyaj-pseudo/Sentient-Signal) · [Demo](https://www.loom.com/share/55a55c2358de4ff4a66e1a4402f7fc2e)

### `./` [Bibintell](https://github.com/BoyaZhangNB/Bibintell)

A Chrome extension that checks whether browsing supports your study topic and delivers escalating reminders. I built per-tab state and session analytics that store aggregate metrics and hostnames.

`Chrome MV3` · `JavaScript` · `FastAPI` · `Groq` · `PostgreSQL`

[Source](https://github.com/BoyaZhangNB/Bibintell) · [Demo](https://www.loom.com/share/bd6233e7b9b74e2a8c0a76aef59c7927)

### `./` [MiniGPT-Shakespeare](https://github.com/Shreyaj-pseudo/Mini-Shakespeare-Transformer-model-)

A character-level, decoder-only transformer built from scratch in PyTorch.

```text
blocks / heads   4 / 4
embedding        256
context length   128
training         up to 90k steps
val loss         ~2.2 → 1.7
```

`Python` · `PyTorch` · `Hugging Face`

[Source](https://github.com/Shreyaj-pseudo/Mini-Shakespeare-Transformer-model-) · [Model weights](https://huggingface.co/Shreyaj-pseudo/shreyaj-mini-gpt-shakespeare)

### `./` [TruckGuard](https://github.com/Shreyaj-pseudo/TruckGuard)

A voice-first prototype for driver check-ins and fleet visibility, with scheduled voice interactions, rule-based fatigue scoring and LLM explanations. Built as an exploratory prototype.

`Node.js` · `Express` · `ElevenLabs` · `Groq` · `Web Speech API`

[Source](https://github.com/Shreyaj-pseudo/TruckGuard) · [Demo](https://www.loom.com/share/d7632394b33d4fb5a374106e715a8459)

<details>
<summary><code>ls ./experiments</code> · More experiments</summary>

- [Intelligent Email Classifier](https://github.com/Shreyaj-pseudo/Personal-Mail-Classifier-using-different-models) · compared Naive Bayes and an LSTM across nine categories. Naive Bayes reached 87.3% test accuracy.
- [Parallel Self-Decision Maker](https://github.com/Shreyaj-pseudo/Parallel-Self-decision-maker) · four reasoning personas in an AI decision-making application.
- Spiking Neural Networks · surrogate-gradient training experiments.
- Chess Board Recognition · OpenCV pipeline for reading physical chessboard states.
- Seam Carving & Autocomplete · C projects using dynamic programming and binary search.

</details>

[Browse all repositories →](https://github.com/Shreyaj-pseudo?tab=repositories)

## ![Experience](section-experience.svg)

- **UHN / KHERG · Python Developer I** · `Oct 2026–present`  
  Investigating recurring failures and logging issues in scheduled jobs within a multi-study clinical research system.

- **TTC Innovation · AI & Data Analyst Intern** · `Jun–Sep 2026`  
  Evaluated an embedded audio detector and presented results that advanced the product to yard testing.

- **U of T DORL Lab · Undergraduate Research Assistant** · `May–Sep 2026`  
  Worked on reinforcement learning and geometry processing. Our team placed third in the Data/Computer Science/AI podium category at UnERD 2026.

- **FireCompass · Applied AI/ML Engineering Intern** · `May–Jul 2025`  
  Built a LangGraph RAG agent, automated its evaluation, and implemented a separate FastAPI service.

## ![Toolkit](section-toolkit.svg)

- `languages` · Python, JavaScript, SQL, C, R
- `ml & ai` · PyTorch, scikit-learn, LangGraph, Gymnasium, OpenCV
- `backend` · FastAPI, Node.js, PostgreSQL, MongoDB
- `engineering` · Docker, Linux, Git, pytest, Ruff

---

`> contact` · [Email](mailto:shreyaj.palchoudhury@mail.utoronto.ca) · [LinkedIn](https://www.linkedin.com/in/shreyaj-pal-choudhury-826465271/)
