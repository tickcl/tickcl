<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:1a1f29&height=180&section=header&text=Reverse%20Engineer%20%7C%20Anti-Cheat%20and%20Defensive%20Security&fontSize=28&fontColor=ffffff&animation=fadeIn&fontAlignY=35" width="100%" alt="header"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=820&lines=Reverse+engineering+kernel+and+user-mode+binaries;Anti-cheat+detection+%26+protection+development;Daily+C%2B%2B%3B+Windows+kernel+internals;Background+in+offensive+research%2C+now+defensive" alt="typing" />

<br/>

![Profile views](https://komarev.com/ghpvc/?username=tickcl&label=Profile+views&color=161b22&style=flat-square)
![Reverse engineering](https://img.shields.io/badge/reverse%20engineering-2%2B%20years-161b22?style=flat-square&labelColor=0d1117)
![Focus](https://img.shields.io/badge/focus-anti--cheat%20%26%20defensive%20security-161b22?style=flat-square&labelColor=0d1117)

</div>

---

## About

I work in anti-cheat development, focused on reverse engineering third-party binaries (both kernel-mode and user-mode) that interfere with the client, and on turning that analysis into detection signatures and protection mechanisms.

I have two years of experience in reverse engineering and work in C++ on a daily basis. My primary tools are IDA Pro, a DMA card for memory dumping, and custom Python tooling built around both.

Before moving into defensive work, I spent time developing a cheat. That gave me hands-on experience with DMA firmware, kernel drivers, and injection techniques such as Pool Party Injection. Detecting a technique is easier when you have built it yourself and know what it leaves behind in memory and in execution flow.

In the past three months I have identified and closed more than 15 threats tied to vulnerable or malicious drivers used by cheats, including non-public drivers and some previously unseen by the anti-cheat systems I work with.

---

## Background

The path from offensive research to defensive security:

<div align="center">
<img src="assets/timeline.svg" alt="Baseline, offensive research, transition, current defensive work" width="880"/>
</div>

The offensive techniques above were built and tested firsthand, which informs the detection work below.

---

## From injection to detection

**Before** An injector I wrote while I was still on the offensive side.

<div align="center">
<img src="assets/kernel-driver-demo.png" alt="My earlier kernel-assisted DLL injector" width="850"/>
</div>

<div align="center"><sub>Past work: kernel driver, manual mapping, return address spoofing, VAD unlinking.</sub></div>

**Now** Detecting that same injector in a test process.

<div align="center">
<img src="assets/detection.png" alt="Detection of the same injector in a test process" width="850"/>
</div>

<div align="center"><sub>The same injector run against a test process, where the detector flags the injector's shellcode and trampoline regions as private RWX memory not backed by a module file.</sub></div>

---

## Areas of work

| Area | Description |
|---|---|
| Reverse engineering | Static and dynamic analysis of kernel-mode and user-mode binaries that tamper with a client process |
| Signature development | Converting analysis results into detections with low false-positive rates |
| Protection mechanisms | Designing and implementing countermeasures against client tampering |
| Kernel driver threats | Identifying vulnerable or malicious drivers abused for cheat injection, including manual mapping, VAD manipulation, and callback abuse |
| Offensive technique research | DMA firmware, kernel driver development, and injection methods such as Pool Party Injection, maintained to stay current with evolving attacker tooling |

---

## Tech stack

<div align="center">

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Windows](https://img.shields.io/badge/Windows%20Internals-0078D6?style=flat-square)
![IDA Pro](https://img.shields.io/badge/IDA%20Pro-2b2b2b?style=flat-square)

</div>

**Tooling:** IDA Pro, DMA-based memory acquisition, custom Python analysis scripts

---

## Current focus

Ongoing research into kernel-mode detection coverage, with attention to hardware-assisted and hypervisor-level techniques as they begin to see use. Planning to take part in CTF competitions going forward.

Most professional work is proprietary and not publicly shareable, which is why this profile does not list repositories.

---

## Contact

<div align="center">

![Discord](https://img.shields.io/badge/Discord-__TP__POOL-5865F2?style=flat-square&logo=discord&logoColor=white)
![Email](https://img.shields.io/badge/Email-somejs%40proton.me-161b22?style=flat-square&logo=protonmail&logoColor=white)

</div>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:1a1f29&height=100&section=footer" width="100%" alt="footer"/>
</div>
