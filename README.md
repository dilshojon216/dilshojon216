<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Dilshodjon%20Hasanboyev&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Backend%20engineer%20%C2%B7%20IoT%20telemetry%20and%20data%20systems&descSize=18&descAlignY=58&animation=fadeIn" alt="Dilshodjon Hasanboyev" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/dilshojon216">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=620&lines=From+a+sensor+in+the+field+to+a+number+you+can+trust;NestJS+%C2%B7+Kafka+%C2%B7+TimescaleDB+%C2%B7+MQTT;Flutter+apps+for+real+field+operations;Tabular+ML+%E2%86%92+ONNX+%E2%86%92+production" alt="Typing intro"/>
  </a>
</p>

<p align="center">
  <a href="https://t.me/dilshodjon216"><img src="https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/></a>
  <a href="https://www.linkedin.com/in/dilshodjon-xasanboyev/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:dilshodjon216@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://leetcode.com/u/dilshodjon216/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
  <a href="https://huggingface.co/dilshodjon216"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
</p>

<p align="center">
  📍 Tashkent, Uzbekistan &nbsp;·&nbsp; 🌐 <b>English</b> | <a href="README.uz.md">Oʻzbekcha</a> &nbsp;·&nbsp;
  <img src="https://komarev.com/ghpvc/?username=dilshojon216&style=flat-square&color=38BDF8&label=profile+views" alt="Profile views" align="center"/>
</p>

---

## 👨‍💻 What I do

I build the path from a device in a field to a number somebody signs off on.

```text
 sensor ──LoRaWAN/MQTT──▶ broker ──▶ Kafka ──▶ TimescaleDB
                                                  │
                                    raw ──▶ hourly ──▶ daily ──▶ monthly
                                                  │
                                             API ──▶ Flutter app · web dashboard
```

The hard part is not the protocol. It is that **nothing on this path throws an error when it goes wrong.** A meter under-reports, a device clock drifts into 2080, a late reading never reaches the aggregate — and the dashboard still shows a clean number.

> 🔍 Most of my work is finding those **silent failures** and putting a measurement where the assumption was.

Lately I have been taking that habit into **ML**: tabular models, ONNX for Python-free serving, and wiring predictions into an existing NestJS backend.

---

## ⭐ Featured: Tashkent housing price

<table>
<tr>
<td width="60%" valign="top">

**[tashkent-housing-price](https://github.com/dilshojon216/tashkent-housing-price)** predicts apartment prices from Tashkent listings.

CatBoost trains in Python — production has **no Python at all**. The deploy artifact is one Node image and two files.

The risk: preprocessing now lives in **two languages**. If they drift, production silently disagrees with the notebook. So agreement is proven automatically, at four levels 👉

- 🎯 **MAPE 12.38 %** — 34 % better than a district-median baseline
- 🧭 **14.09 %** with a spatial split (6 400 rows share only 702 geocoded points) — reported, not hidden

<a href="https://huggingface.co/spaces/dilshodjon216/tashkent-housing-price"><img src="https://img.shields.io/badge/▶_Live_demo-runs_in_your_browser-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Live demo"/></a>

</td>
<td width="40%" valign="top">

| Level | Compared | Max diff |
|:--:|---|--:|
| 1 | features (200×22) | `2.2e-12` |
| 2 | ONNX output | `1.9e-6` |
| 3 | price, relative | `1.9e-4 %` |
| 4 | `/predict` HTTP | ✅ ±$1 |

<p align="center">
<img src="https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black" alt="CatBoost"/>
<img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX"/>
<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS"/>
</p>

</td>
</tr>
</table>

---

## 📦 Open source

<table>
<tr>
<td width="50%" valign="top">

### 🛰️ [commander](https://github.com/dilshojon216/commander)
One control centre for Claude Code sessions across Mac, Ubuntu and Windows. Signed commands, approvals, usage limits — web, macOS menu bar, Flutter and Telegram clients.

<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white"/> <img src="https://img.shields.io/badge/TimescaleDB-FDB515?style=flat-square&logo=timescale&logoColor=black"/> <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white"/>

</td>
<td width="50%" valign="top">

### 🧱 [flutter_page_generator](https://github.com/dilshojon216/flutter_page_generator)
CLI that scaffolds Flutter Clean Architecture projects and pages — BLoC, repository and test files from one command.

<img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white"/> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white"/> <img src="https://img.shields.io/badge/BLoC-1E88E5?style=flat-square"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏦 [bank-churn](https://github.com/dilshojon216/bank-churn)
Bank customer churn probability.
**ROC AUC 0.9338** CV · **0.93845** public LB.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square"/>

</td>
<td width="50%" valign="top">

### 🩺 [diabetes-classification](https://github.com/dilshojon216/diabetes-classification)
Pima diabetes screening.
ROC AUC **0.791 → 0.838**, recall **0.50 → 0.75**.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧬 [cirrhosis-outcomes](https://github.com/dilshojon216/cirrhosis-outcomes)
Multi-class cirrhosis outcome prediction — Mayo Clinic PBC data, Kaggle S3E26.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white"/>

</td>
<td width="50%" valign="top">

### 🧩 [neetcode-submissions](https://github.com/dilshojon216/neetcode-submissions) · [AoC](https://github.com/dilshojon216/AoC)
Algorithm practice — NeetCode solutions and Advent of Code.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Algorithms-6E40C9?style=flat-square"/>

</td>
</tr>
</table>

---

## 🏭 Systems I work on

Built at **Smart Solutions System (SSS MChJ)**. The code belongs to the company, so only my part is described.

| | System | My part |
|:--:|---|---|
| 🌊 | **Smart Water** | Hydropost telemetry for rivers and canals — water level (H) and flow (Q) via rating curves, Kafka ingest, TimescaleDB aggregates, anomaly detection, reporting. An eleven-table aggregation path with a `pg_cron` health check that alerts on **silence**, not on a single failure |
| 🚰 | **Smart Channel** | Irrigation canal water management — NestJS monorepo of 7 services, MQTT device ingest, MongoDB, water volume and water-tax accounting, Modbus integration, Flutter app |
| 🌱 | **AgroFlow AI** | Smart irrigation — FAO-56 water balance, NDVI and weather integration, 12 backend microservices |
| 🚪 | **GateIQ** | Remote control of canal gates: backend ⇄ MQTT ⇄ gateway ⇄ PLC over Modbus. Running in Xorazm |
| 💧 | **Smart Well** | Groundwater observation-well monitoring, to the Ministry of Water Resources specification |
| 📟 | **UzWatMet** | Management for LoRaWAN ultrasonic water meters |
| 🛠️ | **Smart Installation** | Meter installation workflow — five roles, large deployed fleet |

---

## 🚀 Personal projects

| | Project | Stage |
|:--:|---|---|
| 🐄 | **HerdOS** | Livestock monitoring for Central Asia: SC-01 smart collar (STM32L476 + LoRa) + NestJS + Flutter. Hardware at Rev.C — PCB rules and enclosure settled, no prototype yet |
| 🗣️ | **Yodla** | Language-learning platform (NestJS + Flutter + Telegram bot), MVP stage |

<sub>Both are independent of my employer.</sub>

---

## 🧰 Tech stack

<table>
<tr><td><b>Backend</b></td><td><img src="https://skillicons.dev/icons?i=nestjs,ts,nodejs,postgres,redis,kafka,mongodb&perline=10" alt="Backend"/></td></tr>
<tr><td><b>Mobile & Web</b></td><td><img src="https://skillicons.dev/icons?i=flutter,dart,nextjs,react,tailwind&perline=10" alt="Mobile and web"/></td></tr>
<tr><td><b>ML</b></td><td><img src="https://skillicons.dev/icons?i=python,sklearn,pytorch&perline=10" alt="ML"/></td></tr>
<tr><td><b>Embedded</b></td><td><img src="https://skillicons.dev/icons?i=arduino&perline=10" alt="Embedded"/> &nbsp;<img src="https://img.shields.io/badge/STM32_HAL-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white" alt="STM32" height="40"/> <img src="https://img.shields.io/badge/LoRaWAN-1F6FEB?style=for-the-badge" alt="LoRaWAN" height="40"/> <img src="https://img.shields.io/badge/Modbus-555555?style=for-the-badge" alt="Modbus" height="40"/></td></tr>
<tr><td><b>Infra</b></td><td><img src="https://skillicons.dev/icons?i=docker,nginx,githubactions,linux,ubuntu,git&perline=10" alt="Infra"/> &nbsp;<img src="https://img.shields.io/badge/MQTT_·_EMQX-660066?style=for-the-badge&logo=mqtt&logoColor=white" alt="MQTT" height="40"/></td></tr>
</table>

---

## 🧠 Problem solving

<table>
<tr>
<td valign="middle">

**872 LeetCode problems solved**

- 🟢 Easy — 293
- 🟡 Medium — 446
- 🔴 Hard — 133

</td>
<td>
<a href="https://leetcode.com/u/dilshodjon216/"><img src="https://leetcard.jacoblin.cool/dilshodjon216?theme=dark&font=Fira%20Code&ext=heatmap" alt="LeetCode stats"/></a>
</td>
</tr>
</table>

---

## 🎓 Certifications

| | Certificate | Issuer | Date | |
|:--:|---|---|---|---|
| 🤖 | **Data Science & Artificial Intelligence** — practicum<br><sub>TensorFlow · PyTorch · Keras · scikit-learn · Pandas · NumPy · fast.ai</sub> | Mohirdev | Sep 2026 | [📄 PDF](certificates/2026-mohirdev-data-science-ai.pdf) |
| ⚙️ | **Express Backend** | 42.uz | May 2026 | [📄 PDF](certificates/2026-42uz-express-backend.pdf) |
| 📱 | **Flutter Advanced — Clean Architecture & MVVM**<br><sub>22 hours</sub> | Udemy | Oct 2024 | [✅ Verify](https://ude.my/UC-b5a1c941-c39a-41ee-bf25-9acc4927306c) · [📄 PDF](certificates/2024-udemy-flutter-advanced-clean-architecture.pdf) |
| 🧮 | **JavaScript Algorithms and Data Structures**<br><sub>~300 hours</sub> | freeCodeCamp | Sep 2023 | [✅ Verify](https://freecodecamp.org/certification/dilshodjon216/javascript-algorithms-and-data-structures) · [📄 PDF](certificates/2023-freecodecamp-js-algorithms-data-structures.pdf) |
| 🟢 | **Android Development** | PDP (Personal Development Process) | Dec 2020 | [📄 PDF](certificates/2020-pdp-android-development.pdf) |

---

## 📚 Currently learning

- 🤖 **ML and deep learning** — from tabular models toward production serving
- 🔌 **STM32** — low-power firmware for the SC-01 collar
- 🇬🇧 **English** — working toward IELTS

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dilshojon216/dilshojon216/output/github-snake-dark.svg?v=3"/>
    <img src="https://raw.githubusercontent.com/dilshojon216/dilshojon216/output/github-snake.svg?v=3" alt="Contribution snake"/>
  </picture>
</p>

---

## 🤝 Get in touch

Open to work and collaboration on **IoT telemetry**, **AgriTech** and **tabular ML**.

<p align="center">
  <a href="mailto:dilshodjon216@gmail.com"><img src="https://img.shields.io/badge/dilshodjon216@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://t.me/dilshodjon216"><img src="https://img.shields.io/badge/@dilshodjon216-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=110&section=footer" alt="footer" width="100%"/>
</p>
