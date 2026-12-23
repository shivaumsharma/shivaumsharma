<div align="center">

# Shivaum Shekhar Sharma

AI Engineer • Final Year Data Science Student

[![Portfolio](https://img.shields.io/badge/Portfolio-C2410C?style=for-the-badge&logo=firefoxbrowser&logoColor=white)](https://shivaumsharma.github.io) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/shivaum-sharma) [![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sshivaum@gmail.com)

</div>

---

## About

I'm a final-year B.Tech student in Computer Science (Data Science) at Manipal Institute of Technology, Bengaluru, graduating in 2027. I build AI agents, retrieval systems and graph tools.

I'm looking for AI/ML engineering, AI validation or product roles.

---

## Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)

---

## AI and data

![RAG](https://img.shields.io/badge/RAG-6E40C9?style=for-the-badge) ![LLM agents](https://img.shields.io/badge/LLM%20agents-8250DF?style=for-the-badge) ![FinBERT](https://img.shields.io/badge/FinBERT-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![ChromaDB](https://img.shields.io/badge/ChromaDB-E4572E?style=for-the-badge) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![NetworkX](https://img.shields.io/badge/NetworkX-2C7FB8?style=for-the-badge) ![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-C99A00?style=for-the-badge)

---

## Development

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## Projects

The live demos run on free hosting, so the first load can take a minute.

**[FinSight AI](https://github.com/shivaumsharma/FinSight-AI)** ([demo with saved reports](https://web-ten-blond-39.vercel.app), [case study](https://shivaumsharma.github.io/work/finsight.html))<br>
Ask about a listed company and it writes a research report with a DCF valuation. An earlier version showed 70% accuracy, until I noticed that only measured agreement with analysts. Measured against what the stocks did over the next 12 months, it gets 38.6%, and always saying "buy" gets 58.4%. That comparison is now on every report.

**[Argus](https://github.com/shivaumsharma/argus)** ([live demo](https://argus-fraud-demo.onrender.com), [case study](https://shivaumsharma.github.io/work/argus.html))<br>
Finds groups of fake accounts abusing promo and referral offers, by looking at what the accounts share: devices, payment methods, referral chains. On YelpChi, a real dataset of fake reviews, 99.2% of what it flags is right, but it only finds 17% of the fakes. Built for the Razorpay AI Buildathon 2026.

**[Nexus](https://github.com/shivaumsharma/Nexus)** ([live demo](https://nexus-bhel-demo.onrender.com), [case study](https://shivaumsharma.github.io/work/nexus.html))<br>
Works out what else breaks when one system or supplier fails, and what to fix first. It started as my internship project at BHEL. I wrote the graph algorithms myself instead of using a library.

**DigiNyaya** ([case study](https://shivaumsharma.github.io/work/diginyaya.html))<br>
A prototype for small money disputes in India, like an unpaid invoice, a refund or a bounced cheque, where hiring a lawyer costs too much. Both sides submit their evidence, and five AI agents read the claim, find similar past judgments, weigh both sides, propose a settlement and draft the resolution.

- **When a person decides:** a safety gate passes weak, out-of-scope or unclear cases to a human reviewer. The AI is never allowed to dismiss a case on its own.
- **No invented numbers or citations:** amounts are limited by a set of 217 past judgments, and only citations it actually retrieved are kept.
- **Records:** every step goes into a log where later changes can be detected.
- **For the people using it:** the interface is in 11 Indian languages, evidence can be scanned or spoken, and proposals can be read aloud. Decisions run in English for now.
- **How it tested:** on 603 contested court cases it wasn't tuned on, it answered 93% and picked the right winner in 80.1% of those. Always picking the claimant gets 79.4%, so that part isn't much help yet. Handing cases over works better: in a separate setup where a classifier decides, 43% of them go to a person, and those include 79% of the ones the claimant lost.
- **Built with:** Python, FastAPI, React, PostgreSQL, Sarvam AI, AWS and Terraform. It has no live users.

The code is private right now because the research papers are still in progress.

---

## Research

- [Does an LLM Know More Than the Type of Suit?](https://github.com/shivaumsharma/district-court-default-decrees) Tests whether language models predict Indian district-court outcomes any better than the case type alone.
- [DreamChannel](https://github.com/shivaumsharma/dreamchannel) People can signal from inside a lucid dream by moving their eyes. This measures how often detectors see a signal that isn't there. Preprint, not peer reviewed. The main check was [registered on OSF](https://osf.io/cr2yd/) before I ran it.

---

## Open source

Merged so far:

- Tabularis: [reorder result columns](https://github.com/TabularisDB/tabularis/pull/1772), [refresh the Explorer after schema changes](https://github.com/TabularisDB/tabularis/pull/1791), [warn before a reload loses unsaved edits](https://github.com/TabularisDB/tabularis/pull/1796)
- eventyay: [return people to checkout after they confirm their email](https://github.com/fossasia/eventyay/pull/8501)
- vectorbt: [docs fixes](https://github.com/polakowo/vectorbt/pull/937)

I also have pull requests in review at Rucio, Panel, eventyay and vectorbt.

---

## Work

- **Everpure**, Data and AI Validation Intern, 2026 (6 months). I joined after building their hiring case study, the [Pure Insights Command Center](https://github.com/shivaumsharma/pure-insights-command-center).
- **PwC**, Advisory Intern, Mumbai, Jun to Aug 2026. Assessed where AI agents could help a Fortune 500 e-commerce client, prototyped a small RAG agent, and wrote 22 SOPs for the client's fintech AI systems.
- **BHEL**, IT Intern, Bhopal, May to Jun 2025. Built the graph engine that became Nexus.
- **Department of Telecommunications, Govt. of India**, Research Intern, Bhopal, May to Jun 2024. Analysed gaps in a national telecom programme and presented the findings to senior officials.

At college I was President of the MAHE Innovation Centre (Aug 2025 to Sep 2026), working with 8 to 9 student startups, and President of 64 Squares, the chess club. I used to be FIDE rated, with a peak of 1400.
