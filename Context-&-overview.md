# Context and overview of the research

> This page establishes the **conceptual and technical framework** of the **Android IP Rotator (ADB)** project. 

---

## Table of contents
- [Purpose](#purpose)
- [General context](#general-context)
- [Central research question](#central-research-question)
- [Initial hypothesis](#initial-hypothesis)
- [Real-world technical test environment](#real-world-technical-test-environment)
- [Methodological approach](#methodological-approach)
- [Key finding](#key-finding)
- [Carrier role and CGNAT](#carrier-role-and-cgnat)
- [Identified limits](#identified-limits)
- [Research scope](#research-scope)
- [Wiki continuity](#wiki-continuity)

---

<a id="purpose"></a>
<details open>
<summary><strong>Purpose</strong></summary>

This page establishes the **conceptual and technical framework** of the **Android IP Rotator (ADB)** project. 

Its goal is for any technical person who lands here to be able to: 
- Understand the real problem being investigated. 
- Know the initial hypotheses. 
- Understand the test environment. 
- Correctly interpret the conclusions. 
- Continue the research without redoing prior work. 

This section does not describe tools or specific commands; it defines **the why** and **the scope** of the project. 

</details>

---

<a id="general-context"></a>
<details open>
<summary><strong>General context</strong></summary>

There is a common belief that when airplane mode is toggled on and off on a mobile phone, the carrier automatically assigns a new public IP address. 

This project was created to challenge that assumption from a technical perspective, using a concrete scenario: 

> An Android phone used as a modem (USB tethering), controlled exclusively from a PC via ADB, with no root access. 

The research does not assume outcomes. 
It documents what **actually happens** at the radio, system, and network levels. 

</details>

---

<a id="central-research-question"></a>
<details open>
<summary><strong>Central research question</strong></summary>

The investigation is organized around a main question: 

> Is it possible to force a public IPv4 IP rotation by fully controlling a mobile data connection on an Android device **only via ADB**, without system privileges? 

From this, other questions follow: [conversation_history:1]
- Can ADB reproduce the behavior of the system’s manual (UI) toggle? 
- What differences exist between a logical change and a physical radio change? 
- What evidence does the system leave when a real renegotiation occurs? 
- Why do some reconnections change the IP while others do not? 

</details>

---

<a id="initial-hypothesis"></a>
<details open>
<summary><strong>Initial hypothesis</strong></summary>

The starting hypothesis was: 

> If the mobile connection is fully torn down and then re-established, the carrier should assign a new public IP. 

The research aims to validate or refute this hypothesis, not confirm it for convenience. 

</details>

---

<a id="real-world-technical-test-environment"></a>
<details open>
<summary><strong>Real-world technical test environment</strong></summary>

All documented tests were performed in a real environment, not a simulation: 

- **Device:** Redmi Note 13 Pro Plus 
- **Operating system:** HyperOS (MIUI-based) 
- **Carrier:** Mobile IPv4 network under CGNAT 
- **Connection mode:** USB tethering 
- **Host machine:** Windows 
- **Root access:** No
- **ADB:** enabled with *USB debugging (security settings)* 

This environment defines the observed technical limits. 
Results may vary across devices or carriers. 

</details>

---

<a id="methodological-approach"></a>
<details open>
<summary><strong>Methodological approach</strong></summary>

The project adopts an **evidence-based observation** approach, not assumptions. 

Priority was given to: 
- Reproducibility of tests. 
- Controlled log capture. 
- Comparison across scenarios. 
- Interpretation of internal system behavior. 

Conclusions are based on: 
- Observable events. 
- System states. 
- Carrier behavior. 

Not on theoretical expectations. 

</details>

---

<a id="key-finding"></a>
<details open>
<summary><strong>Key finding</strong></summary>

The core result of the research is: 

> **Connectivity control via ADB does not reproduce the same internal flow as Android’s manual system toggle.** 

In many cases: 
- The radio does not fully detach. 
- The carrier session remains. 
- The public IP does not change. 

This finding reframes the problem: it is not about “rotating an IP”, but about **understanding what constitutes a real disconnection**. 

</details>

---

<a id="carrier-role-and-cgnat"></a>
<details open>
<summary><strong>Carrier role and CGNAT</strong></summary>

A determining factor identified is the carrier’s use of **CGNAT**. 
This implies: 
- Shared public IP addresses. 
- Persistent sessions. 
- Reuse of network context. 
- Port changes without IP changes. 

Under CGNAT, many reconnections do not invalidate the session, even if the device appears locally disconnected. 

</details>

---

<a id="identified-limits"></a>
<details open>
<summary><strong>Identified limits</strong></summary>

During the research, clear limits were identified: 
- ADB is sandboxed by design. 
- Deep radio control requires system permissions. 
- Internal Telephony APIs are not accessible without privileges. 
- The RIL is proprietary and OEM-dependent. 
- The carrier ultimately controls IP assignment. 

These limits are not project failures; they are **architectural decisions of the Android ecosystem**. 

</details>

---

<a id="research-scope"></a>
<details open>
<summary><strong>Research scope</strong></summary>

This project documents: 
- What can be observed and controlled. 
- What cannot be forced without additional privileges. 
- Why certain approaches fail. 

It does not attempt to: 
- Bypass controls. 
- Exploit vulnerabilities. 
- Provide anonymity solutions. 

</details>

---

<a id="wiki-continuity"></a>
<details open>
<summary><strong>Wiki continuity</strong></summary>

From this point forward, the next sections go deeper into: 
- Technical differences between manual toggle and ADB. 
- Radio log analysis as evidence. 
- Carrier behavior under CGNAT. 
- Architectural limits of the system. 

This document should be read as the **conceptual foundation** for the rest of the Wiki. 

</details>

---

_Last update: Initial research context_ 