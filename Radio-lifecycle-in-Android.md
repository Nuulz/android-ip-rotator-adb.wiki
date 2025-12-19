
# Radio lifecycle in Android

> This page explains **how the cellular radio lifecycle actually works in Android**, from the operating system perspective.

---

## Table of contents
- [Purpose](#purpose)
- [Involved components](#involved-components)
- [What “attach” means](#what-attach-means)
- [What “detach” means](#what-detach-means)
- [Logical vs physical attach](#logical-vs-physical-attach)
- [The role of the RIL](#the-role-of-the-ril)
- [ServiceState: what Android thinks is happening](#servicestate-what-android-thinks-is-happening)
- [Events that matter](#events-that-matter)
- [Useful log signals (guidance)](#useful-log-signals-guidance)
- [Events that do NOT imply a real reconnection](#events-that-do-not-imply-a-real-reconnection)
- [Carrier context persistence](#carrier-context-persistence)
- [Implications for this project](#implications-for-this-project)
- [Relation to next sections](#relation-to-next-sections)

---

<a id="purpose"></a>
<details open>
<summary><strong>Purpose</strong></summary>

This page describes **how the cellular radio lifecycle works in Android**, from the operating system perspective.

The goal is to understand:

- When a device is *really* connected or disconnected
- What attach and detach mean
- What role the RIL plays
- How to interpret observable state changes
- Which events **do not** imply a real reconnection

This section provides the technical foundation required to correctly interpret the radio logs analyzed later.

</details>

---

<a id="involved-components"></a>
<details open>
<summary><strong>Involved components</strong></summary>

The radio lifecycle involves multiple layers and components:

- **Telephony Framework**  
  The Android framework subsystem that coordinates mobile connectivity.

- **RIL (Radio Interface Layer)**  
  The intermediate layer between Android and the device modem.

- **Baseband / modem**  
  Proprietary firmware managing real communication with the mobile network.

- **Carrier network**  
  External infrastructure that ultimately decides attach, session behavior, and IP assignment.

None of these components operate in isolation.

</details>

---

<a id="what-attach-means"></a>
<details open>
<summary><strong>What “attach” means</strong></summary>

**Attach** is the process in which the device:

- registers with the carrier network
- negotiates capabilities (LTE/5G, bands, services)
- establishes network context
- becomes authorized to transmit data

A successful attach means the device is **visible and active to the carrier**.

</details>

---

<a id="what-detach-means"></a>
<details open>
<summary><strong>What “detach” means</strong></summary>

**Detach** is the inverse process:

- the device deregisters from the network
- the carrier invalidates the active context
- resources associated with the session are released

A **real** detach is a significant event.
Without it, the carrier can reuse the existing session/context.

</details>

---

<a id="logical-vs-physical-attach"></a>
<details open>
<summary><strong>Logical vs physical attach</strong></summary>

Android can show a “disconnected” state at UI/framework level even when a real, physical detach did not occur.

This introduces two distinct concepts:

- **Logical attach**  
  The connectivity/registration state reported by the operating system and framework.

- **Physical attach**  
  The real modem-level state relative to the carrier network.

These states are **not always aligned**.

</details>

---

<a id="the-role-of-the-ril"></a>
<details open>
<summary><strong>The role of the RIL</strong></summary>

The **Radio Interface Layer (RIL)** is the critical intermediary between:

- the Android framework
- the modem’s proprietary firmware (baseband)

The RIL typically:

- translates framework commands into modem instructions
- reports modem events back to the framework
- participates in attach/detach and service-state reporting

RIL behavior:

- is OEM-specific
- is not fully documented publicly
- is not directly accessible without system-level privileges

<strong>Variability warning</strong>  
RIL behavior and traces are highly dependent on OEM and baseband firmware.
A clear trace on one device may look different (or be more opaque) on another.
Evidence should always be contextualized with: device model, OS version, baseband version, and carrier.

</details>

---

<a id="servicestate-what-android-thinks-is-happening"></a>
<details open>
<summary><strong>ServiceState: what Android thinks is happening</strong></summary>

Android exposes mobile connectivity state through **ServiceState**.

Common states include:

- `IN_SERVICE`
- `OUT_OF_SERVICE`
- `POWER_OFF`
- `EMERGENCY_ONLY`

These states are **framework-level interpretations** based on information provided by the RIL.
They may reflect logical/system changes even when no definitive physical detach occurred.

Therefore, a change in `ServiceState` should be validated with RIL/baseband-level events before it is treated as evidence of a real renegotiation with the carrier.

</details>

---

<a id="events-that-matter"></a>
<details open>
<summary><strong>Events that matter</strong></summary>

When analyzing the radio lifecycle, the most relevant events are typically:

- explicit modem detach
- full attach to a new cell
- real band/channel changes
- radio stack restart/reset
- prolonged signal loss followed by attach

These events often leave clearer traces in radio logs.

</details>

---

<a id="useful-log-signals-guidance"></a>
<details open>
<summary><strong>Useful log signals (guidance)</strong></summary>

When reviewing `adb logcat -b radio` and RIL traces, some signal types often correlate with real attach/detach events or radio stack resets. These are guidelines; exact tags/messages vary by OEM:

- **Radio power state changes**  
  (e.g., power-state transitions, “radio power” events)

- **Registration / attach / detach related messages**  
  (registration state transitions, re-attach behavior)

- **Radio stack / RIL restarts**  
  (modem resets, RIL reinitialization)

- **Band / channel / cell-id changes**  
  indicating a new physical context relative to the tower

> Note: concrete examples and patterns extracted from real tests should be documented in the **Radio log analysis** section.

</details>

---

<a id="events-that-do-not-imply-a-real-reconnection"></a>
<details open>
<summary><strong>Events that do NOT imply a real reconnection</strong></summary>

Many events may look significant but are not:

- airplane-mode flag changes
- rapid mobile-data toggles
- framework service restarts
- immediate “reconnections”
- `ServiceState` changes without prior physical detach

These events can create the illusion of reconnection while the carrier context remains intact.

</details>

---

<a id="carrier-context-persistence"></a>
<details open>
<summary><strong>Carrier context persistence</strong></summary>

Even if the device shows visible changes locally:

- the carrier can keep the session
- the CGNAT context can be reused
- the public IP can remain the same

From the carrier’s perspective, a brief reconnection may not justify creating a brand-new session.

</details>

---

<a id="implications-for-this-project"></a>
<details open>
<summary><strong>Implications for this project</strong></summary>

This behavior explains why:

- ADB does not guarantee IP rotation
- logical toggles are insufficient
- evidence must be sought in radio logs
- public IP alone is not a reliable indicator

Understanding the radio lifecycle is fundamental to correctly interpreting the project’s results.

</details>

---

<a id="relation-to-next-sections"></a>
<details open>
<summary><strong>Relation to next sections</strong></summary>

The next pages dive deeper into:

- concrete differences between manual UI toggle and ADB
- detailed radio log analysis
- carrier behavior under CGNAT

This section should be read as the **technical foundation** for all subsequent evidence.

</details>

---

_Last updated: Android radio lifecycle description_