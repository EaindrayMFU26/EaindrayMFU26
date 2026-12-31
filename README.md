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

- 🔀 **[borglab/gtsam #3107](https://github.com/borglab/gtsam/pull/3107)** (merged, Dec 2026): added exact derivatives for Sim(3), poses that also have a scale, to GTSAM, Georgia Tech's robotics and SLAM library. Its prior and between factors used an approximation that is only right at zero error, so the optimizer needed 15 to 19 trial steps on simulated pose graphs and stopped just short of the minimum. It now takes 5 to 6 and reaches it. The derivatives match a 40-digit reference to 4e-13, and two wrong formulas in the project's documentation are corrected. A follow-up, **[#3132](https://github.com/borglab/gtsam/pull/3132)**, adds the same for Sim(2), the 2D version, and cuts the trial steps there by about half.
- 🔀 **[BabylonJS/Babylon.js #19607](https://github.com/BabylonJS/Babylon.js/pull/19607)** (merged, Dec 2026): fixed how Babylon.js, an open-source 3D engine for the web, loads Gaussian splats from SOG files written by older export tools. It read too few of the spherical harmonics, the values that make colors change with the viewing angle, or the wrong ones, and files from splat-transform 0.7.0 didn't load at all. In test files written by the real tools, the squared error of these values dropped from about 112% to 9% of the signal. 17 new tests cover the different layouts.
- 🔀 **[ArthurBrussee/brush #600](https://github.com/ArthurBrussee/brush/pull/600)** (merged, Dec 2026): made training without a starting point cloud work again in Brush, an app that turns photos into 3D Gaussian splats. It placed every random starting point behind the camera it was meant for, so the training made no progress. In a small test scene, the image quality (PSNR) stayed at 8 dB; now it reaches 26 dB after 3,000 steps.
- 🔀 **[mujocolab/mjlab #1393](https://github.com/mujocolab/mjlab/pull/1393)** (merged, Dec 2026): gave each task variant its own experiment directory in mjlab, which brings the Isaac Lab API to MuJoCo Warp for robot learning. Four pairs of built-in tasks (the flat and rough velocity tasks of G1 and of Go1, the two G1 tracking tasks, and cartpole balance and swingup) shared one, so `play --checkpoint-file latest` and `--agent.resume` could load the other variant's checkpoint: the G1 pairs failed with a state dict size mismatch, and cartpole silently loaded the wrong policy. A new test checks that no two registered tasks share an experiment name.
- 🔀 **[EvolvingLMMs-Lab/lmms-eval #2016](https://github.com/EvolvingLMMs-Lab/lmms-eval/pull/2016)** (merged, Dec 2026): fixed two scoring bugs in SPAR-Bench, a benchmark for spatial reasoning in vision-language models. Its "middle" score left out one of its three tasks, how the camera moved between two images. That task's own score divided each error by the model's answer instead of the correct one, so answering "no motion" could still earn points. New tests cover both, and the fix shipped in lmms-eval 0.7.5. The benchmark authors' own code has the same two bugs, reported in [SPAR #17](https://github.com/LogosIntelligenceLab/SPAR/issues/17).
- 🔀 **[marcomusy/vedo #1401](https://github.com/marcomusy/vedo/pull/1401)** (merged, Dec 2026): fixed extruded shapes in vedo, a Python library for 3D analysis and visualization. Some of their faces pointed inwards, so volumes were wrong (0 for an extruded star) and exported STL files were inconsistent. All faces now point outwards, tested with 907 characters from 10 fonts.
- 🔀 **[EvolvingLMMs-Lab/the-harness #804](https://github.com/EvolvingLMMs-Lab/the-harness/pull/804)** (merged, Dec 2026): fixed the Linux sandbox of LMMs-Lab's agent harness in two setups where it broke. As root, it hid system folders such as `/usr`, so its code kernel could not even start; with `HOME=/`, as in some containers, it hid nothing at all, not even the folders it was told to hide. Regression tests cover both cases, fixing issue [#802](https://github.com/EvolvingLMMs-Lab/the-harness/issues/802).
- 🔀 **[PyThaiNLP/pythainlp #1623](https://github.com/PyThaiNLP/pythainlp/pull/1623)** (merged, Dec 2026): stopped the thaisum sentence splitter leaking its internal placeholders into the output, so `split_into_sentences("เขามีแต่หลังจากไป")` no longer returns `["เขามีแต่<langjak>ไป"]`. Leaks in 40,000 random texts went from 759 to 0, and in 1,614 real ThaiCoref documents from 8 to 0, fixing a known bug from the maintainers' bug ledger.
- 🔀 **[PyThaiNLP/pythainlp #1621](https://github.com/PyThaiNLP/pythainlp/pull/1621)** (merged, Dec 2026): fixed `nercut`, the tokenizer that joins the words of a named entity into one token. When the next word started another entity or had a tag outside `taglist`, it dropped the entity it was building, so `[("a", "B-PERSON"), ("b", "B-PERSON")]` gave `["b"]`; in 200,000 random tag sequences, a third lost text this way. A new test checks that no text is lost, fixing a known bug from the maintainers' bug ledger.
- 🔀 **[ros-tooling/nodl #354](https://github.com/ros-tooling/nodl/pull/354)** (merged, Dec 2026): made the tools for NoDL, the ROS 2 Node Definition Language, accept custom parameter validators such as `my_ns::positive`. The JSON schema allowed them but the data model rejected them, so a NoDL file using one passed validation and then failed to load. They now load and are passed on to the C++ and Python code generators, typos are still rejected, and new tests cover loading, both generators and the docs generator, resolving issue [#338](https://github.com/ros-tooling/nodl/issues/338).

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
