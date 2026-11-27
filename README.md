
<div align="center">

`> whoami`

# Shreyaj Pal Choudhury

**Software Engineer · Applied AI · ML Research**

University of Toronto — Engineering Science, Machine Intelligence

I build AI systems, test where they fail,  
and engineer them to work better.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-161B22?style=for-the-badge&logo=linkedin&logoColor=58A6FF)](https://www.linkedin.com/in/shreyaj-pal-choudhury-826465271/)
[![Resume](https://img.shields.io/badge/Resume-161B22?style=for-the-badge&logo=googledrive&logoColor=7EE787)](https://drive.google.com/file/d/17yHPQFcBXMkTHwpbDx_h0SSDXCNznnl4/view?usp=drive_link)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-161B22?style=for-the-badge&logo=huggingface&logoColor=FFD21E)](https://huggingface.co/Shreyaj-pseudo)
[![Email](https://img.shields.io/badge/Email-161B22?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shreyaj.palchoudhury@mail.utoronto.ca)

</div>

---

### A little about me

I'm an Engineering Science student specializing in Machine Intelligence
at the University of Toronto.

My interests sit at the intersection of software engineering,
machine learning, and systems that interact with the real world.

I enjoy building things from scratch, running experiments,
debugging unexpected behaviour, and figuring out why a system
works — or why it doesn't.

- Currently working as a Python Developer at UHN.
- Building AI applications and experimenting with multimodal ML.
- Previously worked on reinforcement learning, audio detection,
  and retrieval-augmented generation systems.
- Outside of engineering: chess, football, billiards, and rap.

---


## Currently building

### ♟️ [AI Chess Coach](https://github.com/Shreyaj-pseudo/AI-Chess-Coach)

![Status](https://img.shields.io/badge/Status-In_Development-238636?style=flat-square)

**Beyond the best move. Understand why.**

Chess engines are great at telling you what move to play.
I'm interested in building something that teaches you why.

As a chess player myself, I want to explore how AI can make
chess analysis more intuitive, personalized, and educational.

The goal is to build a coach, not just another chess engine.

This is one of my most exciting personal projects right now,
and I'm actively working on it.

[Follow the development →](https://github.com/Shreyaj-pseudo/AI-Chess-Coach)

---


## Engineering in numbers

<div align="center">

| Audio Detection | Reinforcement Learning | RAG Retrieval |
| :---: | :---: | :---: |
| **30% → 95%** | **13% → 71%** | **50% → 83%** |
| Scream/shout F1 | Geometric coverage | Retrieval accuracy |
| Toronto Transit Commission | UofT DORL Lab | FireCompass |

</div>

---

## Selected projects

### [Sentient Signals](https://github.com/Shreyaj-pseudo/Sentient-Signal)

*Can a machine reason about more than just what we say?*

A local multimodal speech-understanding prototype combining
language and audio features, emotion classification,
and interruptible browser responses.

```text
                       ┌─ Whisper ─ MiniLM ─┐
  Speech input ────────┤                    ├─ Fusion
                       └─── wav2vec2 ───────┘
                                                │
                                      Emotion prediction
```

- Evaluated on 2,610 held-out MELD clips.
- Reduced median CPU feature-extraction latency from 536ms to 268ms.
- Implemented bounded WebSocket inference and stale-turn cancellation.
- Found that audio fusion did not outperform the text-only baseline.

`PyTorch` `Whisper` `wav2vec2` `MiniLM` `WebSockets`

[Source code](https://github.com/Shreyaj-pseudo/Sentient-Signal) ·
[Watch demo](https://www.loom.com/share/55a55c2358de4ff4a66e1a4402f7fc2e)

---

### [Bibintell](https://github.com/BoyaZhangNB/Bibintell)

*A slightly judgmental beaver living in your browser.*

An AI-powered Chrome extension that understands what you're
supposed to be studying and nudges you when you get distracted.

- Semantic evaluation of browsing activity.
- Per-tab state management and escalating reminders.
- Session analytics with PostgreSQL and Supabase.
- Privacy-conscious storage without retaining raw page text.

`JavaScript` `Chrome MV3` `FastAPI` `Groq` `PostgreSQL`

[Source code](https://github.com/BoyaZhangNB/Bibintell) ·
[Watch demo](https://www.loom.com/share/bd6233e7b9b74e2a8c0a76aef59c7927)

---

### [MiniGPT-Shakespeare](https://github.com/Shreyaj-pseudo/Mini-Shakespeare-Transformer-model-)

*Understanding transformers by building one from scratch.*

A character-level, decoder-only Transformer implemented in PyTorch
and trained on Shakespeare's works.

```text
Transformer blocks     4
Attention heads        4
Embedding dimension    256
Context length         128
Training iterations    Up to 90,000
Validation loss        ~2.2 → 1.7
```

`Python` `PyTorch` `Transformers` `Hugging Face`

[Source code](https://github.com/Shreyaj-pseudo/Mini-Shakespeare-Transformer-model-) ·
[Model weights](https://huggingface.co/Shreyaj-pseudo/shreyaj-mini-gpt-shakespeare)

---

### [TruckGuard](https://github.com/Shreyaj-pseudo/TruckGuard)

*Exploring how voice AI can support safer driving.*

A voice-first prototype for driver check-ins,
fatigue-signal monitoring, and fleet visibility.

Includes scheduled voice interactions, wake-word detection,
rule-based fatigue scoring, LLM-generated explanations,
and a fleet monitoring dashboard.

An exploratory prototype, not a clinically validated fatigue detector.

`Node.js` `Express` `ElevenLabs` `Groq` `Web Speech API`

[Source code](https://github.com/Shreyaj-pseudo/TruckGuard) ·
[Watch demo](https://www.loom.com/share/d7632394b33d4fb5a374106e715a8459)

---

<details>
<summary><b>More experiments and side projects</b></summary>

<br>

- **[Intelligent Email Classifier](https://github.com/Shreyaj-pseudo/Personal-Mail-Classifier-using-different-models)** —
  Compared classical ML against an LSTM across nine email categories.
  Naive Bayes achieved 87.3% test accuracy.

- **[Parallel Self-Decision Maker](https://github.com/Shreyaj-pseudo/Parallel-Self-decision-maker)** —
  An AI application that simulates a debate between four reasoning personas.

- **Web Search MCP Server** —
  An asynchronous Python server exposing web-search tools
  to LLMs through the Model Context Protocol.

</details>

[Explore all repositories →](https://github.com/Shreyaj-pseudo?tab=repositories)

---

## Beyond personal projects

**University Health Network / KHERG**  
*Python Developer I · Oct 2026 — Present*

Investigating failures and logging behaviour within a
multi-study clinical research data system.

**Toronto Transit Commission**  
*AI & Data Analyst Intern · Jun — Sep 2026*

Built an evaluation pipeline for an embedded audio-detection
system across 20 field-testing sessions. Improved scream/shout
F1 from 30% to 95% through system configuration and testing.

**University of Toronto / DORL Lab**  
*Undergraduate Research Assistant · May — Sep 2026*

Trained reinforcement learning agents for EV battery cooling-channel
design. Improved mean geometric coverage to 71% through reward shaping.

Our team earned third place in the Data/Computer Science/AI
podium presentation category at UnERD 2026.

**FireCompass**  
*Applied AI/ML Engineering Intern · May — Jul 2025*

Built a LangGraph-based RAG agent, indexed 300+ cybersecurity
attack trees, and improved retrieval accuracy from 50% to 83%
across 200 benchmark prompts.

---

## Tools I build with

**Machine Learning & AI**

![PyTorch](https://img.shields.io/badge/PyTorch-161B22?style=flat-square&logo=pytorch)
![scikit-learn](https://img.shields.io/badge/scikit--learn-161B22?style=flat-square&logo=scikitlearn)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-161B22?style=flat-square&logo=huggingface)
![LangGraph](https://img.shields.io/badge/LangGraph-161B22?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-161B22?style=flat-square&logo=opencv)
![Gymnasium](https://img.shields.io/badge/Gymnasium-161B22?style=flat-square)

**Languages**

![Python](https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python)
![JavaScript](https://img.shields.io/badge/JavaScript-161B22?style=flat-square&logo=javascript)
![C](https://img.shields.io/badge/C-161B22?style=flat-square&logo=c)
![SQL](https://img.shields.io/badge/SQL-161B22?style=flat-square&logo=postgresql)
![R](https://img.shields.io/badge/R-161B22?style=flat-square&logo=r)

**Backend & Infrastructure**

![FastAPI](https://img.shields.io/badge/FastAPI-161B22?style=flat-square&logo=fastapi)
![Node.js](https://img.shields.io/badge/Node.js-161B22?style=flat-square&logo=nodedotjs)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161B22?style=flat-square&logo=postgresql)
![MongoDB](https://img.shields.io/badge/MongoDB-161B22?style=flat-square&logo=mongodb)
![Docker](https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker)
![Linux](https://img.shields.io/badge/Linux-161B22?style=flat-square&logo=linux)
![Git](https://img.shields.io/badge/Git-161B22?style=flat-square&logo=git)
![pytest](https://img.shields.io/badge/pytest-161B22?style=flat-square&logo=pytest)

---

## Currently exploring

```python
interests = {
    "ai": ["Multimodal ML", "Agents", "Model Evaluation"],
    "research": ["Reinforcement Learning", "Scientific ML"],
    "engineering": ["AI Infrastructure", "Reliable Systems"],
    "availability": "2027 Internships / PEY Co-op"
}
```

---

<div align="center">

Good engineering starts with curiosity.  
Good research starts with being willing to be wrong.

**[Let's connect](https://www.linkedin.com/in/shreyaj-pal-choudhury-826465271/)**

`> always_building`

</div>
