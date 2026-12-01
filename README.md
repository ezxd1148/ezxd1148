<div align="center">

![Header](assets/github-header-banner.png)

# Hi, I'm Afdhal Saufi 👋

**Systems · Infrastructure · Security · Applied ML**

I build software around systems, infrastructure, and security, mostly on Linux, usually in Python, TypeScript, or C,<br>
and in Zig or Nim when I want to get closer to the metal.

[![Portfolio](https://img.shields.io/badge/fdhlsfi.site-Portfolio-111111?style=for-the-badge&logo=googlechrome&logoColor=white)](https://fdhlsfi.site)
[![Blog](https://img.shields.io/badge/fdhlsfi.tech-Writing-111111?style=for-the-badge&logo=rss&logoColor=white)](https://fdhlsfi.tech)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:afdhals12@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/afdhalsaufi)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/fdhlsfi)

</div>

---

## 🧭 Currently

- 🎓 **18**, studying computer science at **Universiti Kebangsaan Malaysia**
- 🛡️ **CTO** of **HackDev Malaysia**
- 🚀 **Technical co-founder** at **TechWira**

## 🔬 What I work on

I like understanding how a system behaves underneath the abstractions I normally use, then building on that understanding. Most of my work falls into these areas:

| | Area | Focus |
|:-:|---|---|
| 🐧 | **Systems & infrastructure** | Custom Linux distributions, network services, deployment on AWS and Cloudflare |
| 🔐 | **Security engineering** | Scanning and triage tooling, tamper-evident forensic logging, live attack simulation |
| 🧠 | **Applied ML** | Retail intelligence and fine-tuned models, mostly in Python |
| 🏁 | **Community & competition** | CTF write-ups, competition submissions, running a student security community |

---

## 🛠️ Featured work

### 🔐 Security

<table>
<tr>
<td width="50%" valign="top">

#### [live-attack-simulation](https://github.com/ezxd1148/live-attack-simulation)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)

Live red-team vs blue-team demo built for AWS Community Day under HackDev Malaysia: a deliberately vulnerable SolidStart app on EC2, exploited while the audience watches whether a custom detection layer and CloudWatch notice.

> **Why it's interesting:** the whole attack → detection → log → webhook → SSE → dashboard path, in a deliberately isolated account. Runtime verification was still pending at the last push — `docs/security-model.md` and `docs/teardown.md` cover the blast radius.

</td>
<td width="50%" valign="top">

#### [Sentinel](https://github.com/ezxd1148/Sentinel)

![Nim](https://img.shields.io/badge/Nim-FFE953?style=flat-square&logo=nim&logoColor=black)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Polkadot](https://img.shields.io/badge/Polkadot-E6007A?style=flat-square&logo=polkadot&logoColor=white)

Security agent that anchors forensic log fingerprints to a smart contract, so evidence survives an attacker who already has root. Built for the Polkadot Solidity Hackathon 2026.

> **Why it's interesting:** real-time capture and encryption in a Nim engine compiled to C, with the resulting hash anchored on-chain and evidence pushed to decentralized storage.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [exakBot](https://github.com/ezxd1148/exakBot)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

Telegram bot that triages suspicious links and returns a risk level, the reasons behind the score, and safe next steps.

> **Why it's interesting:** SSRF-safe redirect resolution under strict timeouts, and scoring that is explainable rather than a black box.

</td>
<td width="50%" valign="top">

#### [Lightning](https://github.com/ezxd1148/Lightning)

![Nim](https://img.shields.io/badge/Nim-FFE953?style=flat-square&logo=nim&logoColor=black)

Multithreaded, high-speed port scanner.

> **Why it's interesting:** concurrency and raw socket work in a systems language — the same ground covered more simply in [Tinjau](https://github.com/ezxd1148/Tinjau).

</td>
</tr>
</table>

### 🐧 Systems

<table>
<tr>
<td colspan="2" valign="top">

#### [EVA-Distro](https://github.com/ezxd1148/EVA-Distro)

![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white)
![Raspberry Pi 5](https://img.shields.io/badge/Raspberry_Pi_5-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

An Arch-based Linux distribution I'm building for the Raspberry Pi 5, assembled with `mkarchiso` and documented as I go.

> **Why it's interesting:** a real image pipeline, bootable ARM system, custom build profile, and the maintenance that follows a custom OS instead of a packaged one.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [memory_allocator](https://github.com/ezxd1148/memory_allocator)

![Zig](https://img.shields.io/badge/Zig-F7A41D?style=flat-square&logo=zig&logoColor=white)

A bump allocator written in Zig to study allocation internals.

> **Why it's interesting:** memory management from scratch, which is the fastest way to find out what a runtime is quietly doing for you.

</td>
<td width="50%" valign="top">

#### [zig-http](https://github.com/ezxd1148/zig-http)

![Zig](https://img.shields.io/badge/Zig-F7A41D?style=flat-square&logo=zig&logoColor=white)

A small HTTP server in Zig.

> **Why it's interesting:** sockets, request parsing, and serving without a framework to hide the details.

</td>
</tr>
</table>

### 🧠 Applied ML

<!-- If DataSentinel is the TechWira product, say so here and link the company. -->
<table>
<tr>
<td width="50%" valign="top">

#### [DataSentinel](https://github.com/ezxd1148/DataSentinel)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

AI-powered retail intelligence for Malaysian e-commerce sellers on Shopify, WooCommerce, Shopee, and Lazada — predictive analysis delivered as plain-English insight.

> **Why it's interesting:** turning messy commerce data into decisions a small business can act on without hiring a data team.

</td>
<td width="50%" valign="top">

#### [zig-model](https://github.com/ezxd1148/zig-model)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![AMD MI300X](https://img.shields.io/badge/AMD_MI300X-ED1C24?style=flat-square&logo=amd&logoColor=white)

A language model fine-tuned specifically for Zig, trained on AMD Instinct MI300X as part of the AMD Developer Hackathon, with iqramdanish.

> **Why it's interesting:** fine-tuning end to end, and a direct test of whether a narrow specialist model beats a general one on a single language.

</td>
</tr>
</table>

### 🏁 Community & competition

<table>
<tr>
<td valign="top">

#### [CTF-writeups](https://github.com/ezxd1148/CTF-writeups)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

Write-ups from the CTFs I've competed in. Competition and paper work lives in [Competitions](https://github.com/ezxd1148/Competitions) and [research_paper](https://github.com/ezxd1148/research_paper).

</td>
</tr>
</table>

---

## 🧰 Tools I reach for

<div align="center">

<a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=py,ts,bash,c,nim,zig,solidity,aws,cloudflare,linux,arch,raspberrypi&perline=12" alt="Tech stack" /></a>

</div>

| Category | Stack |
|---|---|
| **Core** | `Python` · `TypeScript` · `Shell` — what I ship and maintain |
| **Systems & security** | `C` · `Nim` · `Zig` · `Solidity` — scanners, allocators, servers, contracts |
| **Cloud & infrastructure** | `AWS` · `Cloudflare` |
| **Learning now** | `Zig` and `Nim` properly: allocators, HTTP servers, and how memory and compilation actually work |
| **Occasionally** | `Ruby` · `GDScript` (Godot) · `LaTeX` |

## 🏆 Highlights

- 🛡️ **CTO, HackDev Malaysia** — student-led cybersecurity community, **1,800+ members**
- 🚀 **Technical co-founder, TechWira** — retail intelligence and ML
- 🌏 Represented Malaysia at international STEM and computer science competitions
- 🥇 **3 international technology competition wins** before turning 18

---

## 📬 Let's connect

Open to **software engineering internships**, **security engineering roles**, and **collaboration on open-source security tooling**.

- 🌐 [fdhlsfi.site](https://fdhlsfi.site) — portfolio, projects, background, and experience
- ✍️ [fdhlsfi.tech](https://fdhlsfi.tech) — technical writing, notes, experiments, and devlogs
- 📧 [afdhals12@gmail.com](mailto:afdhals12@gmail.com)

## 📊 GitHub activity

<div align="center">

<img height="165" src="https://github-readme-stats.shion.dev/api?username=ezxd1148&theme=dark&hide_border=true&include_all_commits=true&count_private=false" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.shion.dev/api/top-langs/?username=ezxd1148&theme=dark&hide_border=true&include_all_commits=true&count_private=false&layout=compact" alt="Top languages" />

</div>
