<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="HBG — Hack. Break. Gain. · CTF & open-source vuln research" src="assets/banner-light.svg" width="100%">
</picture>

<a href="https://hbgsec.com"><img alt="Portfolio" src="https://img.shields.io/badge/portfolio-hbgsec.com-6b2fd6?style=for-the-badge&logo=cloudflarepages&logoColor=white"></a>
<a href="https://dreamhack.io/users/92742"><img alt="Dreamhack" src="https://img.shields.io/badge/dreamhack-1776_solved-160b2a?style=for-the-badge"></a>
<a href="https://github.com/OctoPrint/OctoPrint/security/advisories/GHSA-rhc2-22vx-4qpg"><img alt="Advisories" src="https://img.shields.io/badge/advisories-4_published-1ec8e6?style=for-the-badge&logo=github&logoColor=white"></a>

</div>

## `$ cat about.txt`

- 🍔 **HBG** — *Hack. Break. Gain.* · originally HamBurGer · CTF player & open-source vulnerability researcher
- 🧩 Rev · Web · Pwn · Crypto — **1776** challenges solved on [Dreamhack](https://dreamhack.io/users/92742) (10 Master-tier · 120 Diamond-tier)
- 🔍 Hunting bugs in open-source projects and reporting them through GitHub private vulnerability reporting
- 🤖 Built my own **AI orchestration harness** for CTF — triage → recon → analysis → exploit → verify, run both as auto-solve runners and interactively

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img alt="HBG stats" src="assets/stats-light.svg" width="100%">
</picture>

## `$ ls contests/`

| When | Contest | Stage | Team | Result | Mode |
|:--|:--|:--|:--|:--|:--|
| 2026.12 | **BackdoorCTF 2026** | Online · team · Open (LLM-assisted) division · all 30 challenges solved | HBG | **#11** / 975<br><sub>11,705 pts · 30/30 solved</sub> | AI runner + interactive |
| 2026.12 | **niteCTF 2026** | Online · team · Open (AI-allowed) division · all 52 regular challenges + 2 KoTH games · flags submitted by a human | HBG | **#8** / 1339<br><sub>3,998 pts · 52/52 solved</sub> | AI runner + interactive |
| 2026.12 | **Human vs Machine 01** | Online · team · Pure Machine (AI-run) division champion (certificate)/33 · 2nd overall · all-solve | HBG | **#2** / 213<br><sub>30,900 pts · 151/151 solved</sub> | AI runner + interactive |

<details>
<summary><code>$ tail -n 8 contests.log</code> — 8 earlier contests</summary>

| When | Contest | Stage | Team | Result | Mode |
|:--|:--|:--|:--|:--|:--|
| 2026.12 | **bi0sCTF 2026** | Online · team · partial participation (~8 of 36 h) · +1 partial | HBG | Entered for practice<br><sub>14/17 solved</sub> | AI runner + interactive |
| 2026.11 | **N0v4CTF 2026** | Online · solo entry in a team event · official 4th place (certificate) · all-solve | HBG (as HamBurGer) | **#4** / 383<br><sub>5,031 pts · 48/48 solved</sub> | AI runner + interactive |
| 2026.11 | **Layer7 CTF 2026** | Individual · General division (standing at contest end) | — | **#5** / 242<br><sub>15779.83 pts · 15/18 solved</sub> | AI runner + interactive |
| 2026.11 | **WHITEHAT 2026** | Quals · Defense track | HBG (as HamBurGer) | **#10** / 69<br><sub>1,510 pts · 16/16 solved</sub> | AI runner + interactive |
| 2026.09 | **DFC 2026 (Digital Forensics Challenge)** | Problem solving · Public sector #10/19 | DIDC | **#51** / 125<br><sub>2657.56 pts</sub> | AI runner (draft) + team review |
| 2026.08 | **CCE 2026** | Quals | HBG (as HamBurGer) | **#31** / 77<br><sub>2,599 pts · 10/21 solved</sub> | AI runner + interactive |
| 2026.04 | **2026 Cryptanalysis Contest (암호분석경진대회)** | Apr–Jul 2026 | — | Participated | AI interactive |
| 2026.03 | **CODEGATE 2026** | Quals · General | HBG (as HamBurGer) | **#130** / ~670<br><sub>1,750 pts · 7 solved</sub> | AI interactive + team |

</details>

## `$ ls -l advisories/`

| Advisory | Project | Summary | Weakness | Severity | Status |
|:--|:--|:--|:--|:--|:--|
| [`GHSA-rhc2-22vx-4qpg`](https://github.com/OctoPrint/OctoPrint/security/advisories/GHSA-rhc2-22vx-4qpg) | [OctoPrint](https://github.com/OctoPrint/OctoPrint) | Classic Webcam snapshot credentials are returned by /api/settings to users without the SETTINGS permission | CWE-200 | Low | ✅ Published |
| [`GHSA-g9hc-mm35-wh9v`](https://github.com/goauthentik/authentik/security/advisories/GHSA-g9hc-mm35-wh9v) | [authentik](https://github.com/goauthentik/authentik) | Recipient override in the SMS authenticator | CWE-640 | High | ✅ Published |
| [`CVE-2026-163906`](https://www.cve.org/CVERecord?id=CVE-2026-163906) | [NocoBase](https://github.com/nocobase/nocobase) | Path traversal in the /static/plugins/ gateway lets unauthenticated users read server files (before 2.2.57) | CWE-22 | High | ✅ Published |
| [`CVE-2026-163905`](https://www.cve.org/CVERecord?id=CVE-2026-163905) | [NocoBase](https://github.com/nocobase/nocobase) | Authorization bypass via targetCollection lets any logged-in user read other data and become admin (before 2.2.59) | CWE-863 | Critical | ✅ Published |

> 🔒 **+70 more** in coordinated disclosure — targets and details stay hidden until each advisory is published.

> 🔧 **+1 fixed** by the maintainers and closed without a public advisory or CVE (reporter credited) — targets and details stay hidden.

## `$ which tools`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Cc%2Ccpp%2Cjs%2Cphp%2Clinux%2Cdocker%2Cbash%2Cgit&theme=dark">
  <img alt="Python, C, C++, JavaScript, PHP, Linux, Docker, Bash, Git" src="https://skillicons.dev/icons?i=py%2Cc%2Ccpp%2Cjs%2Cphp%2Clinux%2Cdocker%2Cbash%2Cgit&theme=light">
</picture>
<br><br>

<img alt="IDA Pro" src="https://img.shields.io/badge/IDA_Pro-3c2a6e?style=flat-square"> <img alt="Ghidra" src="https://img.shields.io/badge/Ghidra-c72e29?style=flat-square"> <img alt="pwntools" src="https://img.shields.io/badge/pwntools-6b2fd6?style=flat-square"> <img alt="GDB" src="https://img.shields.io/badge/GDB-a42e2b?style=flat-square"> <img alt="SageMath" src="https://img.shields.io/badge/SageMath-1f4e79?style=flat-square"> <img alt="Z3" src="https://img.shields.io/badge/Z3-2b4c7e?style=flat-square"> <img alt="Wireshark" src="https://img.shields.io/badge/Wireshark-1679a7?style=flat-square&logo=wireshark&logoColor=white"> <img alt="Kali Linux" src="https://img.shields.io/badge/Kali_Linux-268bee?style=flat-square&logo=kalilinux&logoColor=white">

---

<div align="center"><sub><code>$ exit</code> · 🍔 full record → <a href="https://hbgsec.com">hbgsec.com</a></sub></div>
