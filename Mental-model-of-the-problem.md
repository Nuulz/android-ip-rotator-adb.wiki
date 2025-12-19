# Mental model of the problem

> This page defines the **mental model** required to correctly understand the problem investigated by this project.

---

## Table of contents
- [Purpose](#purpose)
- [Common mistake: binary switch thinking](#common-mistake-binary-switch-thinking)
- [Layered model](#layered-model)
- [Operational definition: “real disconnection”](#operational-definition-real-disconnection)
- [Reconnection ≠ full renegotiation](#reconnection--full-renegotiation)
- [ADB’s role in this model](#adbs-role-in-this-model)
- [Why the manual UI toggle can differ](#why-the-manual-ui-toggle-can-differ)
- [Why CGNAT breaks intuition](#why-cgnat-breaks-intuition)
- [Correct reformulation of the problem](#correct-reformulation-of-the-problem)
- [Relation to the rest of the Wiki](#relation-to-the-rest-of-the-wiki)

---

<a id="purpose"></a>
<details open>
<summary><strong>Purpose</strong></summary>

This page defines the **mental model** needed to correctly understand the problem investigated by this project.

Its purpose is to prevent incorrect interpretations and to establish how concepts such as *disconnection*, *reconnection*, *renegotiation*, and *new public IP* should be defined in the context of Android, mobile networks, and CGNAT.

Without this mental model, it is easy to confuse visible state changes (software/UI) with real changes at the physical layer and/or within the carrier session.

</details>

---

<a id="common-mistake-binary-switch-thinking"></a>
<details open>
<summary><strong>Common mistake: modeling connectivity as a binary switch</strong></summary>

A recurring mistake is to assume mobile connectivity behaves like a binary system:

- connected → disconnected → connected
- old IP → new IP

In real mobile networks, this is rarely valid.

Connectivity is a **layered system**, where each layer can change state independently, and “perceived connectivity” does not always mean a full end-to-end reconnection.

</details>

---

<a id="layered-model"></a>
<details open>
<summary><strong>Layered model</strong></summary>

To analyze the phenomenon, the system is separated into three main layers.

### 1) Logical layer (Android / framework)

This corresponds to software- and framework-level control:

- logical flags and states (airplane mode, mobile data, reported connectivity)
- UI-visible states
- framework services and internal orchestration
- host-accessible interfaces (e.g., ADB commands with limited scope)

A change in this layer does **not** necessarily imply a change in the physical (radio) layer nor a recreation of the carrier session.

### 2) Physical layer (radio / modem / RIL)

This corresponds to the hardware and radio stack:

- cellular modem (LTE/5G)
- real attach/detach procedures
- radio link state (cell anchoring, band/channel selection)
- radio state transitions that may or may not be tied to logical flags

This layer is critical: for a “real disconnection” relevant to IP rotation, an effective loss of attach and/or radio-level context teardown is often required.

### 3) Carrier network layer (core network / session)

This corresponds to the carrier domain:

- session assignment and persistence
- timeout, recycling, and reattach policies
- CGNAT and NAT mappings (public IP shared by multiple subscribers)
- context reuse when reconnection occurs within short windows

Even if the device disconnects/reconnects locally, the carrier may **keep** the same context (and therefore the same public IP) depending on internal policies and timers.

</details>

---

<a id="operational-definition-real-disconnection"></a>
<details open>
<summary><strong>Operational definition: “real disconnection” (for IP rotation)</strong></summary>

In this project, “disconnecting” in the sense relevant to public IP rotation implies, at minimum, a verifiable combination of:

- effective physical detach (loss of attach / radio connectivity teardown)
- invalidation of the carrier session context (or timeout-based expiration)
- release or recycling of the associated CGNAT mapping
- creation of a new (non-reused) session upon reconnection

If any of these conditions do not occur, the public IP **may not change**, even if the system reports “equivalent” states at the logical layer.

</details>

---

<a id="reconnection--full-renegotiation"></a>
<details open>
<summary><strong>Reconnection ≠ full renegotiation</strong></summary>

Another common mistake is to assume every reconnection implies a complete renegotiation “from scratch”.

In practice:

- fast reconnections can reuse carrier context
- the modem may not effectively lose physical attach (or may reattach without a full reset)
- the carrier can preserve the same public IP and only revalidate internal states

This explains why it can look “random” from the outside:

- sometimes the IP changes
- sometimes it doesn’t
- with no obvious UI-level pattern

</details>

---

<a id="adbs-role-in-this-model"></a>
<details open>
<summary><strong>ADB’s role in this model</strong></summary>

ADB operates primarily in the **logical layer**.

ADB can:

- modify logical flags and states
- invoke configuration changes and some services
- automate procedures from the host

ADB cannot guarantee:

- a real physical radio detach
- deep reset/teardown of the radio stack
- invalidation of the carrier session context
- assignment of a new public IP

This is not an accidental limitation: it follows deliberate restrictions in Android’s permission and control model.

</details>

---

<a id="why-the-manual-ui-toggle-can-differ"></a>
<details open>
<summary><strong>Why the manual UI toggle can differ</strong></summary>

The manual UI toggle often triggers a broader orchestration sequence:

- coordination across multiple framework services
- more complete state transitions (depending on OEM/version)
- a higher chance of observable physical detach
- more consistent signaling to the carrier

The ADB toggle may change logical states without traversing the same internal chain of events, so the two methods are not equivalent even if they “look the same” to the user.

</details>

---

<a id="why-cgnat-breaks-intuition"></a>
<details open>
<summary><strong>Why CGNAT breaks intuition</strong></summary>

Under CGNAT:

- the public IP does not uniquely identify the device
- the public IP identifies a shared resource and/or a session-associated mapping
- mapping persistence can be a carrier optimization

Therefore, changing the public IP **does not depend only on the device**.

It also depends on external variables such as carrier timers, allocation policies, load, and resource recycling.

</details>

---

<a id="correct-reformulation-of-the-problem"></a>
<details open>
<summary><strong>Correct reformulation of the problem</strong></summary>

With this mental model, the problem stops being:

> “How do I force a new IP?”

and becomes:

> “What observable and reproducible conditions cause a real invalidation of the carrier network session (and its CGNAT context) such that a reconnection results in a different assignment?”

This reformulation is essential to interpret results without relying only on logical states.

</details>

---

<a id="relation-to-the-rest-of-the-wiki"></a>
<details open>
<summary><strong>Relation to the rest of the Wiki</strong></summary>

This mental model is the basis for understanding:

- why ADB is usually insufficient without privileges
- why radio subsystem logs are critical evidence
- why CGNAT dominates the final outcome
- why there are limits that cannot be overcome without additional control of the radio stack

The next sections dive into each layer with evidence and traces.

</details>

---

_Last updated: base mental model of the project_
