### Hi 👋 I'm Eaindray, a Software Engineering student at Mae Fah Luang University who builds robots and AI.

I designed and built an autonomous mobile robot and a robotic arm from scratch, on my own, and I'm an AI engineer on CareMind, an AI assistant for nurses.

<p align="center">
  <img src="./profile/stats.svg" alt="Eaindray's GitHub stats" height="165" />
  <img src="./profile/top-langs.svg" alt="Most used languages" height="165" />
</p>

---

## 🛠️ Tech Stack & Skills

### 🤖 Robotics & Embedded

![ROS](https://img.shields.io/badge/ROS-22314E?style=for-the-badge&logo=ros&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![ARM Cortex-M](https://img.shields.io/badge/ARM_Cortex--M-0091BD?style=for-the-badge&logo=arm&logoColor=white)
![LiDAR](https://img.shields.io/badge/LiDAR-00897B?style=for-the-badge)
![PLC](https://img.shields.io/badge/PLC-455A64?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### 💻 Languages

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

### 🧠 AI & Machine Learning

![Machine Learning](https://img.shields.io/badge/Machine_Learning-FF6F00?style=for-the-badge)
![LLMs](https://img.shields.io/badge/LLMs-6E40C9?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-8E44AD?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)

### ⚙️ Backend & Tools

![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F03C2E?style=for-the-badge&logo=git&logoColor=white)

---

## 🚀 Projects

| Project | What it is | Built with |
|---|---|---|
| **Autonomous Mobile Robot** | Built from scratch, on my own, using affordable yet industrial-grade components | STM32, ROS, Python, LiDAR, MPU6050 |
| **CareMind** | AI assistant that drafts nursing notes from patient records. Every statement links to its source, and a nurse approves before anything reaches the chart. Built with MFU Medical Center Hospital. | LLMs, Python, Next.js, Docker |

---

## 📦 Open Source Contributions

- 🔀 **[EvolvingLMMs-Lab/the-harness #804](https://github.com/EvolvingLMMs-Lab/the-harness/pull/804)** (merged, Dec 2026): fixed the Linux sandbox of LMMs-Lab's agent harness in two setups where it broke. As root, it hid system folders such as `/usr`, so its code kernel could not even start; with `HOME=/`, as in some containers, it hid nothing at all, not even the folders it was told to hide. Regression tests cover both cases, fixing issue [#802](https://github.com/EvolvingLMMs-Lab/the-harness/issues/802).
- 🔀 **[PyThaiNLP/pythainlp #1623](https://github.com/PyThaiNLP/pythainlp/pull/1623)** (merged, Dec 2026): stopped the thaisum sentence splitter leaking its internal placeholders into the output, so `split_into_sentences("เขามีแต่หลังจากไป")` no longer returns `["เขามีแต่<langjak>ไป"]`. Leaks in 40,000 random texts went from 759 to 0, and in 1,614 real ThaiCoref documents from 8 to 0, fixing a known bug from the maintainers' bug ledger.
- 🔀 **[PyThaiNLP/pythainlp #1622](https://github.com/PyThaiNLP/pythainlp/pull/1622)** (merged, Dec 2026): fixed `remove_repeated_ngrams()`, which with `n` of 3 or more added the last words again even when nothing was repeated, so `["ผม", "ชอบ", "กิน", "ข้าว"]` gave `["ผม", "ชอบ", "กิน", "ข้าว", "กิน", "ข้าว"]`. A new test checks the tail, fixing a known bug from the maintainers' bug ledger.
- 🔀 **[PyThaiNLP/pythainlp #1621](https://github.com/PyThaiNLP/pythainlp/pull/1621)** (merged, Dec 2026): fixed `nercut`, the tokenizer that joins the words of a named entity into one token. When the next word started another entity or had a tag outside `taglist`, it dropped the entity it was building, so `[("a", "B-PERSON"), ("b", "B-PERSON")]` gave `["b"]`; in 200,000 random tag sequences, a third lost text this way. A new test checks that no text is lost, fixing a known bug from the maintainers' bug ledger.
- 🔀 **[PyThaiNLP/pythainlp #1618](https://github.com/PyThaiNLP/pythainlp/pull/1618)** (merged, Dec 2026): made `thaiword_to_time()`, which turns Thai time words into a clock time, raise a `ValueError` for an hour above 23 or a minute above 59 instead of returning impossible times such as `13:321` and `25:16`. The tests now check the error and both bounds, fixing a known bug from the maintainers' bug ledger.
- 🔀 **[PyThaiNLP/pythainlp #1617](https://github.com/PyThaiNLP/pythainlp/pull/1617)** (merged, Dec 2026): fixed `sent_tokenize()` with the `whitespace` and `whitespace+newline` engines, which added an empty last sentence when a word list ended with a separator, so `["ก", " ", "ข", " "]` gave `[["ก"], ["ข"], []]`. The updated test covers one more case, fixing a known bug from the maintainers' bug ledger.
- 🔀 **[PyThaiNLP/pythainlp #1615](https://github.com/PyThaiNLP/pythainlp/pull/1615)** (merged, Dec 2026): switched the Thai NLP library's PyPI releases to Trusted Publishing, so uploads use short-lived tokens issued for each run instead of a long-lived API token stored as a secret, and each uploaded file now comes with a PEP 740 attestation. The release guide documents the one-time PyPI setup, resolving the maintainer's issue [#1611](https://github.com/PyThaiNLP/pythainlp/issues/1611).
- 🔀 **[ros-industrial/vda5050_core #113](https://github.com/ros-industrial/vda5050_core/pull/113)** (merged, Dec 2026): made the VDA 5050 vehicle adapter list the instant actions it handles itself in the factsheet it sends to fleet control, which used to leave them out: `factsheetRequest`, `stateRequest`, and `initPosition` when a localization handler is registered. Custom factsheets get the missing ones too, with a test for each case, fixing issue [#101](https://github.com/ros-industrial/vda5050_core/issues/101).
- 🔀 **[ros-industrial/vda5050_core #114](https://github.com/ros-industrial/vda5050_core/pull/114)** (merged, Dec 2026): added a `clear_action_states(ActionStatus)` overload to the state manager, so a vehicle can clear only its finished or failed actions instead of all of them. It publishes a new state only when it removed something, the existing version now does the same at the maintainer's request, and both can be called from Python, resolving issue [#94](https://github.com/ros-industrial/vda5050_core/issues/94).
- 🔀 **[ros-tooling/nodl #354](https://github.com/ros-tooling/nodl/pull/354)** (merged, Dec 2026): made the tools for NoDL, the ROS 2 Node Definition Language, accept custom parameter validators such as `my_ns::positive`. The JSON schema allowed them but the data model rejected them, so a NoDL file using one passed validation and then failed to load. They now load and are passed on to the C++ and Python code generators, typos are still rejected, and new tests cover loading, both generators and the docs generator, resolving issue [#338](https://github.com/ros-tooling/nodl/issues/338).
- 🔀 **[ros-industrial/vda5050_core #115](https://github.com/ros-industrial/vda5050_core/pull/115)** (merged, Dec 2026): documented how to connect to a secured MQTT broker with ROS-Industrial's library for VDA 5050, the standard interface between AGVs and their fleet control. The new guide section has a compile-checked example that sets a user name, password and TLS, lists the defaults, and explains when the options take effect, resolving issue [#23](https://github.com/ros-industrial/vda5050_core/issues/23).
- 🔀 **[autowarefoundation/openadkit #260](https://github.com/autowarefoundation/openadkit/pull/260)** (merged, Dec 2026): fixed five usability bugs in the `openadkit` CLI, which deploys the Autoware self-driving stack in containers: `~` in the install path, commands listed twice in help, a missing `--version`, the data check printing its report after its errors when piped, and download sizes shown as raw byte counts. Each fix has a regression test.
- 🔀 **[autowarefoundation/openadkit #261](https://github.com/autowarefoundation/openadkit/pull/261)** (merged, Dec 2026): made the same CLI catch kit mistakes it used to pass over silently: `openadkit build` now accepts a kit's own folder, it warns about config files in folders it never reads and deployment files in the wrong place, and `openadkit clean` lists the other deployments that still use shared data before deleting it.
- 🔀 **[ros-tooling/topic_tools #162](https://github.com/ros-tooling/topic_tools/pull/162)** (merged, Dec 2026): fixed the docs for configuring the ROS 2 `mux`, `demux` and `throttle` nodes and added a tested example that loads them as components, resolving user-reported issue [#128](https://github.com/ros-tooling/topic_tools/issues/128).

---

## 🏆 Achievements

- 🚀 **Fast Track Award, TED Venture Catalyst 2026 (Northern Region)**: with CareMind, one of two MFU teams to win in a field of 23
- 🥇 **1st Prize, Software Engineering Hackathon 2025**: MFU School of Applied Digital Technology × LINE Developer Thailand
- 🥈 **2nd Prize, Hackathon CE 2026 for Anti-Online Scams**
- 🥉 **3rd Prize, ADT MediHack 2026**: Exploring AI for Healthcare Solution
- 🌏 **FACE IT 2026**: one of 17 MFU students selected for an AI in Healthcare exchange at Universitas Brawijaya, Indonesia

---

## 🧭 Programming Journey

I started with maths, tutoring students from algebra to college-level calculus. In 2024 I worked as a junior backend engineer in C# and .NET, then began my Software Engineering degree at Mae Fah Luang University. Since then I've built an autonomous mobile robot and a robotic arm from scratch, won three hackathon prizes, and joined CareMind as an AI engineer. Robotics is where all of it comes together: maths, embedded code and AI.

---

## 📜 Certifications

- 🔌 [Embedded Systems Programming on ARM Cortex-M3/M4 Processor](https://ude.my/UC-6aa1a3de-980e-455c-a396-7a1cd77528ac) · Udemy, 2024
- 🏭 [PLC Fundamentals (Level I)](https://ude.my/UC-533c2d58-6399-4712-87af-bf083009cb1b) · Udemy, 2024
- 🎓 AI Career Readiness Training · ASEAN Ahead, ASEAN Foundation, 2026

---

## 🙋 About Me

- 🎓 Software Engineering student at Mae Fah Luang University, Thailand
- 🤖 Working toward a career in robotics engineering
- 💼 AI Engineer on CareMind; previously a junior backend engineer in C# and .NET
- 🗣️ English, German (B1) and Mandarin
- 🤝 Open to robotics and embedded software internships

---

## 🌐 Connect with Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/eaindray-iscoding/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:eaindrayfromearth@gmail.com)

---

## 💡 Fun Facts

- 🔧 I built both of my robots alone, from scratch.
- 🧮 I taught maths for years, from algebra to college-level calculus.
- 🏆 Three hackathon prizes in seven months.

---

## 🐍 Contribution Snake

![Contribution snake](./profile/snake.svg)
