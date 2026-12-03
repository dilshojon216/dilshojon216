<!-- Sarlavha -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Dilshodjon%20Hasanboyev&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Backend%20engineer%20%C2%B7%20IoT%20telemetriya%20va%20ma%CA%BClumot%20tizimlari&descSize=18&descAlignY=58&animation=fadeIn" alt="Dilshodjon Hasanboyev" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/dilshojon216">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=620&lines=Daladagi+sensordan+ishonchli+raqamgacha;NestJS+%C2%B7+Kafka+%C2%B7+TimescaleDB+%C2%B7+MQTT;Real+dala+ishlari+uchun+Flutter+ilovalar;Tabular+ML+%E2%86%92+ONNX+%E2%86%92+production" alt="Tanishtiruv"/>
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
  📍 Toshkent, Oʻzbekiston &nbsp;·&nbsp; 🌐 <a href="README.md">English</a> | <b>Oʻzbekcha</b> &nbsp;·&nbsp;
  <img src="https://komarev.com/ghpvc/?username=dilshojon216&style=flat-square&color=38BDF8&label=koʻrishlar" alt="Profil koʻrishlari" align="center"/>
</p>

---

## 👨‍💻 Nima qilaman

Daladagi qurilmadan kimdir imzo qoʻyadigan raqamgacha boʻlgan yoʻlni quraman.

```text
 sensor ──LoRaWAN/MQTT──▶ broker ──▶ Kafka ──▶ TimescaleDB
                                                  │
                                    xom ──▶ soatlik ──▶ kunlik ──▶ oylik
                                                  │
                                             API ──▶ Flutter ilova · web panel
```

Qiyin joyi protokol emas. Qiyin joyi shu: **bu yoʻlda hech narsa buzilganda xato bermaydi.** Hisoblagich kam sanaydi, qurilma soati 2080-yilga ketadi, kech kelgan oʻlchov agregatga tushmaydi — panel esa baribir toza raqam koʻrsatadi.

> 🔍 Ishimning koʻp qismi shunday **jim nosozliklarni** topish va taxmin turgan joyga oʻlchov qoʻyish.

Oxirgi vaqtda shu odatni **ML** tomoniga olib boryapman: tabular modellar, ONNX bilan Python'siz serving, va prognozni mavjud NestJS backendga ulash.

---

## ⭐ Asosiy loyiha: Toshkent uy narxlari

<table>
<tr>
<td width="60%" valign="top">

**[tashkent-housing-price](https://github.com/dilshojon216/tashkent-housing-price)** Toshkent eʼlonlari boʻyicha kvartira narxini bashorat qiladi.

CatBoost Python'da oʻqitiladi — productionda esa **Python umuman yoʻq**. Deploy artefakti bitta Node image va ikki fayl.

Xavf: preprocessing endi **ikki tilda** yashaydi. Ular uzoqlashsa, production notebookdan jimgina boshqa javob beradi. Shuning uchun moslik avtomatik, toʻrt darajada isbotlanadi 👉

- 🎯 **MAPE 12.38 %** — tuman medianasi bazasidan 34 % yaxshi
- 🧭 Koordinata boʻyicha boʻlinganda **14.09 %** (6 400 qatorda faqat 702 geokodlangan nuqta) — yashirilmagan, yozilgan

<a href="https://huggingface.co/spaces/dilshodjon216/tashkent-housing-price"><img src="https://img.shields.io/badge/▶_Jonli_demo-brauzeringizda_ishlaydi-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Jonli demo"/></a>

</td>
<td width="40%" valign="top">

| Daraja | Solishtiriladi | Maks. farq |
|:--:|---|--:|
| 1 | featurelar (200×22) | `2.2e-12` |
| 2 | ONNX chiqishi | `1.9e-6` |
| 3 | narx, nisbiy | `1.9e-4 %` |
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

## 📦 Ochiq kod

<table>
<tr>
<td width="50%" valign="top">

### 🛰️ [commander](https://github.com/dilshojon216/commander)
Mac, Ubuntu va Windows'dagi Claude Code sessiyalarini bitta markazdan boshqarish. Imzolangan buyruqlar, tasdiqlar, limitlar — web, macOS menu bar, Flutter va Telegram klientlari.

<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white"/> <img src="https://img.shields.io/badge/TimescaleDB-FDB515?style=flat-square&logo=timescale&logoColor=black"/> <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white"/>

</td>
<td width="50%" valign="top">

### 🧱 [flutter_page_generator](https://github.com/dilshojon216/flutter_page_generator)
Flutter Clean Architecture loyiha va sahifalarini yaratuvchi CLI — BLoC, repository va test fayllari bitta buyruq bilan.

<img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white"/> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white"/> <img src="https://img.shields.io/badge/BLoC-1E88E5?style=flat-square"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏦 [bank-churn](https://github.com/dilshojon216/bank-churn)
Bank mijozining ketish ehtimoli.
**ROC AUC 0.9338** CV · **0.93845** public LB.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square"/>

</td>
<td width="50%" valign="top">

### 🩺 [diabetes-classification](https://github.com/dilshojon216/diabetes-classification)
Pima diabet skriningi.
ROC AUC **0.791 → 0.838**, recall **0.50 → 0.75**.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧬 [cirrhosis-outcomes](https://github.com/dilshojon216/cirrhosis-outcomes)
Koʻp sinfli sirroz natijasi bashorati — Mayo Clinic PBC maʼlumotlari, Kaggle S3E26.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white"/>

</td>
<td width="50%" valign="top">

### 🧩 [neetcode-submissions](https://github.com/dilshojon216/neetcode-submissions) · [AoC](https://github.com/dilshojon216/AoC)
Algoritm mashqlari — NeetCode yechimlari va Advent of Code.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Algoritmlar-6E40C9?style=flat-square"/>

</td>
</tr>
</table>

---

## 🏭 Ishdagi tizimlar

**Smart Solutions System (SSS MChJ)** da ishlab chiqilgan. Kod kompaniyaga tegishli, shuning uchun faqat mening qismim yozilgan.

| | Tizim | Mening qismim |
|:--:|---|---|
| 🌊 | **Smart Water** | Daryo va kanallardagi gidropostlar telemetriyasi — suv sathi (H) va tarirovka jadvali orqali suv sarfi (Q), Kafka ingest, TimescaleDB agregatlari, anomaliya aniqlash, hisobot. Oʻn bir jadvalli agregat yoʻli va `pg_cron` sogʻlomlik tekshiruvi — u bitta yiqilishga emas, **jimlikka** ogohlantirish beradi |
| 🚰 | **Smart Channel** | Sugʻorish kanallarida suv boshqaruvi — 7 servisli NestJS monorepo, MQTT orqali qurilma maʼlumotlari, MongoDB, suv hajmi va suv soligʻi hisobi, Modbus integratsiyasi, Flutter ilova |
| 🌱 | **AgroFlow AI** | Aqlli sugʻorish — FAO-56 suv balansi, NDVI va ob-havo integratsiyasi, 12 backend mikroservis |
| 🚪 | **GateIQ** | Kanal darvozalarini masofadan boshqarish: backend ⇄ MQTT ⇄ gateway ⇄ PLC (Modbus). Xorazmda ishlayapti |
| 💧 | **Smart Well** | Kuzatuv quduqlari monitoringi, Suv xoʻjaligi vazirligi TZ si boʻyicha |
| 📟 | **UzWatMet** | LoRaWAN ultratovush suv hisoblagichlarini boshqarish |
| 🛠️ | **Smart Installation** | Hisoblagich oʻrnatish jarayoni — besh rol, yirik qurilma parki |

---

## 🚀 Shaxsiy loyihalar

| | Loyiha | Holat |
|:--:|---|---|
| 🐄 | **HerdOS** | Markaziy Osiyo uchun chorva monitoringi: SC-01 aqlli kollar (STM32L476 + LoRa) + NestJS + Flutter. Apparat Rev.C — PCB qoidalari va korpus yakunlangan, prototip hali yoʻq |
| 🗣️ | **Yodla** | Til oʻrganish platformasi (NestJS + Flutter + Telegram bot), MVP bosqichida |

<sub>Ikkisi ham ish beruvchidan mustaqil.</sub>

---

## 🧰 Texnologiyalar

<table>
<tr><td><b>Backend</b></td><td><img src="https://skillicons.dev/icons?i=nestjs,ts,nodejs,postgres,redis,kafka,mongodb&perline=10" alt="Backend"/></td></tr>
<tr><td><b>Mobil va Web</b></td><td><img src="https://skillicons.dev/icons?i=flutter,dart,nextjs,react,tailwind&perline=10" alt="Mobil va web"/></td></tr>
<tr><td><b>ML</b></td><td><img src="https://skillicons.dev/icons?i=python,sklearn,pytorch&perline=10" alt="ML"/></td></tr>
<tr><td><b>Embedded</b></td><td><img src="https://skillicons.dev/icons?i=arduino&perline=10" alt="Embedded"/> &nbsp;<img src="https://img.shields.io/badge/STM32_HAL-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white" alt="STM32" height="40"/> <img src="https://img.shields.io/badge/LoRaWAN-1F6FEB?style=for-the-badge" alt="LoRaWAN" height="40"/> <img src="https://img.shields.io/badge/Modbus-555555?style=for-the-badge" alt="Modbus" height="40"/></td></tr>
<tr><td><b>Infra</b></td><td><img src="https://skillicons.dev/icons?i=docker,nginx,githubactions,linux,ubuntu,git&perline=10" alt="Infra"/> &nbsp;<img src="https://img.shields.io/badge/MQTT_·_EMQX-660066?style=for-the-badge&logo=mqtt&logoColor=white" alt="MQTT" height="40"/></td></tr>
</table>

---

## 🧠 Masala yechish

<table>
<tr>
<td valign="middle">

**LeetCode'da 872 ta masala yechilgan**

- 🟢 Easy — 293
- 🟡 Medium — 446
- 🔴 Hard — 133

</td>
<td>
<a href="https://leetcode.com/u/dilshodjon216/"><img src="https://leetcard.jacoblin.cool/dilshodjon216?theme=dark&font=Fira%20Code&ext=heatmap" alt="LeetCode statistikasi"/></a>
</td>
</tr>
</table>

---

## 🎓 Sertifikatlar

| | Sertifikat | Kim bergan | Sana | |
|:--:|---|---|---|---|
| 🤖 | **Data Science va Sunʼiy intellekt** — praktikum<br><sub>TensorFlow · PyTorch · Keras · scikit-learn · Pandas · NumPy · fast.ai</sub> | Mohirdev | 2026-sentabr | [📄 PDF](certificates/2026-mohirdev-data-science-ai.pdf) |
| ⚙️ | **Express Backend** | 42.uz | 2026-may | [📄 PDF](certificates/2026-42uz-express-backend.pdf) |
| 📱 | **Flutter Advanced — Clean Architecture & MVVM**<br><sub>22 soat</sub> | Udemy | 2024-oktabr | [✅ Tekshirish](https://ude.my/UC-b5a1c941-c39a-41ee-bf25-9acc4927306c) · [📄 PDF](certificates/2024-udemy-flutter-advanced-clean-architecture.pdf) |
| 🧮 | **JavaScript Algorithms and Data Structures**<br><sub>~300 soat</sub> | freeCodeCamp | 2023-sentabr | [✅ Tekshirish](https://freecodecamp.org/certification/dilshodjon216/javascript-algorithms-and-data-structures) · [📄 PDF](certificates/2023-freecodecamp-js-algorithms-data-structures.pdf) |
| 🟢 | **Android Development** | PDP (Personal Development Process) | 2020-dekabr | [📄 PDF](certificates/2020-pdp-android-development.pdf) |

---

## 📚 Hozir nima oʻrganyapman

- 🤖 **ML va deep learning** — tabular modellardan production serving tomoniga
- 🔌 **STM32** — SC-01 kollari uchun past quvvatli firmware
- 🇬🇧 **Ingliz tili** — IELTS yoʻnalishida

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dilshojon216/dilshojon216/output/github-snake-dark.svg?v=2"/>
    <img src="https://raw.githubusercontent.com/dilshojon216/dilshojon216/output/github-snake.svg?v=2" alt="Contribution snake"/>
  </picture>
</p>

---

## 🤝 Bogʻlanish

**IoT telemetriya**, **AgriTech** va **tabular ML** boʻyicha ish va hamkorlikka ochiqman.

<p align="center">
  <a href="mailto:dilshodjon216@gmail.com"><img src="https://img.shields.io/badge/dilshodjon216@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://t.me/dilshodjon216"><img src="https://img.shields.io/badge/@dilshodjon216-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=110&section=footer" alt="footer" width="100%"/>
</p>
