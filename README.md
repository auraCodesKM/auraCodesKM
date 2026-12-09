
# Kavin Thakur

Never thought I'd go from debugging college projects to researching computer vision in Taiwan, building AI products at IIM Ahmedabad, and spending an unreasonable amount of time figuring out why something that worked five minutes ago suddenly doesn't.

I'm a third-year (Penultimate-Year) B.E. Computer Science (AI & ML) student at Chitkara University, graduating in 2028.

**A little about my journey:**
- **Data Science Intern @ Infomo Global** — My first internship, just after my first semester. My first look at working with production-scale data.
- **Visiting AI/ML Researcher @ National Ilan University, Taiwan** — Four months of computer vision research, living independently in a new country and learning what research looks like beyond the results on a screen.
- **AI Resident '26 @ IIMA Ventures, IIM Ahmedabad** — Selected among 43 from 11,000 applicants. Six weeks of building, talking to potential customers, meeting founders and learning to think beyond the code.

Most of my work sits somewhere between AI/ML and systems engineering: agent environments and evaluation, LLMs, RAG, agentic memory, computer vision and backend infrastructure.

I'm especially interested in what happens after the demo works: messy data, unreliable model outputs, limited compute and systems that need to hold up in the real world. When an agent says it did something, I'd rather check the database than trust the reply, and I usually end up owning the whole thing: the code, the benchmark and the write-up of where it still fails.

**Looking for SWE, AI/ML and research internships for January–June 2027 or Summer 2027.**

[Portfolio](https://kavinthakur.vercel.app) · [LinkedIn](https://linkedin.com/in/kavin070810) · [LeetCode](https://leetcode.com/u/auraCodes/) · [Kaggle](https://www.kaggle.com/kavinthakurkm) · [Hugging Face](https://huggingface.co/auraCodes) · [Email](mailto:kavinthakur@gmail.com)

---

## Open source

Some of my favourite engineering lessons have come from reading code written by people much smarter than me, understanding why things work the way they do, and finding something worth fixing.

**4 merged PRs** across Jaeger, Kubeflow Trainer and sbi.

- **Jaeger** (23.5k ★) · [#9811](https://github.com/jaegertracing/jaeger/pull/9811) — Zero or negative Badger settings passed `jaeger validate`: the intervals panicked at startup, and a bad TTL made new traces silently unqueryable. They're now rejected up front, with an error that names the exact config key. *Merged.*
- **Kubeflow Trainer** (2.3k ★) · [#4166](https://github.com/kubeflow/trainer/pull/4166) — The MPI end-to-end test passed even when all 8 ranks ran on the launcher and the worker node sat idle. I reproduced it on Kind and made the test check that both nodes actually run. *Merged.*
- **Kubeflow Trainer** · [#4199](https://github.com/kubeflow/trainer/pull/4199) — The Volcano guide and example never set `schedulerName`, so gang scheduling quietly did nothing. Fixed both. *Merged.*
- **sbi** (0.9k ★) · [#2303](https://github.com/sbi-dev/sbi/pull/2303) — Training on very few simulations crashed with a confusing PyTorch error (`batch_size=0`). It now fails with a clear message that gives the split sizes and the fix, with tests. *Merged.*
- **Kubeflow Trainer** · [#4211](https://github.com/kubeflow/trainer/pull/4211) — MPI runtimes put launcher pods into the worker hostfile when a runtime set more than one node. *Open.*

## Projects

A few things I've been building, researching and occasionally debugging at unreasonable hours. Best first.

### [RefundGym](https://github.com/auraCodesKM/refundGym)
`Python` `FastAPI` `SQLite` `Ollama` `React`

An AI agent says it refunded a customer. Did it actually?

- **Built:** A test environment where an agent works a support ticket through 7 real tools over its own database. The environment enforces refund policy, and a deterministic grader checks the final database, not the agent's reply.
- **Numbers:** 720 episodes across 6 local LLMs and 9 scenarios, 0 harness errors. `qwen3.5:9b` passed 88/90; the 3–4B models passed 4–73/90.
- **Caught:** 130 of 203 failed episodes ended with a reply saying the ticket was handled while it was still open in the database. 28 episodes tried something the policy forbids and were blocked; 5 got a violation into the database.

### [Judgebench](https://github.com/auraCodesKM/judgebench)
`Python` `Google ADK` `Gemini` `PostgreSQL + pgvector` `Google Cloud`

Can a judging system tell the difference between a convincing demo and something that actually works?

- **Built:** A multi-agent pipeline that reads a team's repo, CI and live app, checks their claims against that evidence, and hands judges a short summary. It never runs submitted code.
- **Numbers:** Right claim outcome in 17 of 18 benchmark runs. 52/52 security tests (SSRF, archive bombs, prompt injection). Majority-of-3 voting cut score variance from 9.56 to 2.67 on a repeated test repo. $0 model cost on the free tier.
- **Engineering:** Crash-safe state machine with a transactional outbox, and a critic that can only lower scores.

### [Backstory](https://github.com/auraCodesKM/backStory)
`Python` `SQLite + FTS5` `Ollama`

Long-term memory for a chat assistant, where the model proposes facts and plain code decides what's kept.

- **Built:** Learns durable facts after a conversation, retrieves only the relevant ones, replaces facts that change, and hard-deletes on request.
- **Numbers:** p95 69 ms on the reply path at 3,000 memories (budget: 300 ms). 0 cross-user leaks, 0/20 money facts and 0/26 child facts stored in the held-out test.
- **Honest gap:** Deleting from plain-language requests worked 1 time in 12, and it's written up as the main weakness.

### [AfterCircular](https://github.com/auraCodesKM/AfterCircular)
`Python` `FastAPI` `Azure AI Search` `Next.js`

Regulatory PDFs aren't exactly anyone's idea of a fun afternoon.

- **Built:** An agent that reads SEBI circulars, pulls out obligations and checks them against company policy with hybrid search. Every conflict needs a verbatim quote, and nothing is filed without human approval.
- **Numbers:** On 6 live circulars, 6/7 and 5/7 expected outcomes for two test companies, about $0.05 per scan.
- **Shipped:** Deployed on Azure Container Apps (September 2026), rebuildable from an empty subscription.

### [PingSight](https://github.com/auraCodesKM/PingSight)
`PyTorch` `OpenCV` `SciPy`

Can you reconstruct a table tennis ball's 3D trajectory from a single broadcast camera? That became one of my favourite research problems.

- **Built:** Physics-based 3D reconstruction of ball flight, bounces and landing zones, on top of Kienzle et al. (WACV 2026).
- **Numbers:** Run on 519 World Tour broadcast clips (518 completed).
- **Context:** Research at National Ilan University, Taiwan. Results are public; code is private.

### [Soundcheck](https://github.com/auraCodesKM/soundCheck)
`Python` `PyTorch` `Sarvam API` `Hugging Face`

A speech dataset is only as good as the clips you throw away.

- **Built:** A pipeline that turns licence-checked YouTube audio into a text-to-speech dataset. Bad audio is rejected before any paid API call, and every clip gets a human listen.
- **Numbers:** 640 clips in → 558 pass audio checks → 555 accepted. 73.2 minutes of Indian English and Hindi, published on [Hugging Face](https://huggingface.co/datasets/auraCodes/indian-english-hindi-tts-60min) and [Kaggle](https://www.kaggle.com/datasets/kavinthakurkm/indian-english-hindi-tts-dataset).
- **Lesson:** My first clipping threshold rejected 83 of 88 clips. Relaxing it to 1% brought the pass rate to 72%.

### [VocalWell](https://github.com/auraCodesKM/vocalB)
`Python` `Flask` `scikit-learn` `Praat`

Our hackathon model looked great until I checked it properly and found it was guessing.

- **Built:** An API that screens a 3–5 second "aaah" for laryngitis and vocal polyps and returns a PDF report. It started as our team's 1st-place project out of 436 teams at Swasth-a-thon (IIT Delhi).
- **Numbers:** After the rebuild, 115/174 sessions classified correctly (up from 58), and ROC-AUC 0.83 (up from 0.54), on 169 held-out speakers. 5.7× faster (p50 344 ms, down from 1,961 ms).
- **Context:** A research prototype, not a diagnostic device.

**Also:**
- [BRD Agent](https://github.com/auraCodesKM/brdAgentBackend) — Turns scattered emails into an eight-section requirements doc with graph + keyword retrieval, routing prose to a 7B model and tables to a 32B one on a single GPU. Team project at HackFest 2.0 (GDG Cloud New Delhi).
- [GitReason](https://github.com/auraCodesKM/gitReason) — Maps a GitHub repo into an architecture graph and checks every node against the real file tree, so it can't describe files that don't exist. Live at [git-reason.vercel.app](https://git-reason.vercel.app).

---

## Experience

- **Co-founder, Cloutly:** Building a WhatsApp-first AI agent for content creators, with persistent memory and a brand-side dashboard. MVP in beta. Built during the IIMA Ventures AI Summer Residency 2026.
- **Visiting AI/ML Researcher, National Ilan University, Taiwan (2026):** Computer vision research, international lab collaboration and volunteering with lab members to introduce elderly residents to AI tools.
- **Technical Head, IEEE-CIET Student Branch:** Lead 20+ student developers. Built Split or Steal, an event platform that handled 10,000+ burst registrations with zero downtime. Led the branch website migration to Next.js, TypeScript and Supabase.
- **Data Science Intern, Infomo Global:** My first internship, just after my first semester. A first look at production-scale data and the people who helped me find my feet in the industry.

---

## Also

- Major in Artificial Intelligence, IIT Ropar
- 9 national hackathon wins, including 1st place among 436 teams at Swasth-a-thon, IIT Delhi
- LeetCode Knight: 1,926 rating (top 4%), 550+ problems

---

## Tools

**Languages:** Python, Go, Java, TypeScript, JavaScript, SQL

**AI/ML:** PyTorch, OpenCV, scikit-learn, LLMs, RAG, LightRAG, multi-agent systems (Google ADK), Ollama, Gemini, Hugging Face

**Agents & evaluation:** tool-calling environments, deterministic graders, benchmarks with confidence intervals

**Backend:** FastAPI, Flask, Pydantic, PostgreSQL + pgvector, SQLite (FTS5), MongoDB, Redis, WebSockets, Docker, Kubernetes

**Frontend:** React, Next.js, React Native, Vite

**Cloud & ops:** Google Cloud (Cloud Run), Azure (Container Apps, AI Search), GitHub Actions, OpenTelemetry

**Testing:** pytest, Vitest, Ruff, mypy

---

I tend to have a few things going on at once. If something here interests you, feel free to reach out.

Fastest way to reach me: [LinkedIn](https://linkedin.com/in/kavin070810) or [**kavinthakur@gmail.com**](mailto:kavinthakur@gmail.com).
