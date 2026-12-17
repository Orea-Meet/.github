 <div align="center">

<img src="https://raw.githubusercontent.com/Orea-Meet/orea-meet/main/assets/logo.png" alt="Orea Meet Logo" width="110" />

# Orea Meet

**Private conversations. Open technology.**

An open-source video conferencing platform built around privacy, accessibility, and digital rights.

[Website](https://orea.xps-global.site) · [Source Code](https://github.com/Orea-Meet/orea-meet) · [Organization](https://github.com/Orea-Meet)

<br />

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL--3.0-black.svg)](https://github.com/Orea-Meet/orea-meet/blob/main/LICENSE)
[![Privacy First](https://img.shields.io/badge/Privacy-First-black.svg)](https://orea.xps-global.site)
[![Open Source](https://img.shields.io/badge/Source-Open-black.svg)](https://github.com/Orea-Meet/orea-meet)

</div>

---

## About Orea Meet

Orea Meet is a free, browser-based video conferencing platform designed to make online communication accessible without compromising privacy.

It brings together real-time video, audio, screen sharing, and live chat in one communication experience.

We believe communication infrastructure should be transparent, independently reviewable, and respectful of the people who use it.

**Our principles:**

- **Privacy by design** — No third-party tracking or behavioral telemetry.
- **Transparency** — Open-source code available for inspection and security auditing.
- **Ephemeral communication** — A room architecture designed around temporary meetings rather than persistent meeting spaces.
- **Accessibility** — Browser-based communication without requiring specialized desktop software.
- **Digital rights** — Supporting an open and privacy-respecting internet.

## Architecture at a glance

<table>
<tr>
<td width="50%" valign="top">

### 01. Communication

Real-time communication through browser-native WebRTC capabilities.

- Video conferencing
- Audio communication
- Screen sharing
- Live messaging

</td>
<td width="50%" valign="top">

### 02. Room lifecycle

An ephemeral room architecture designed for temporary communication.

- Room-based sessions
- Temporary participant presence
- Meeting-oriented lifecycle
- No persistent meeting-space model

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03. Privacy

A privacy-first approach to the handling of communication.

- No third-party tracking
- No behavioral telemetry
- Privacy-conscious architecture
- Transparent source code

</td>
<td width="50%" valign="top">

### 04. Infrastructure

Operational infrastructure with an emphasis on protection and resilience.

- Cloudflare Project Galileo protection
- Browser-based delivery
- Security-conscious development
- Open-source auditability

</td>
</tr>
</table>

## Open-source repositories

Our repositories are the foundation of Orea Meet's development and technical transparency.

| Repository | Description | Status |
|---|---|---|
| [orea-meet](https://github.com/Orea-Meet/orea-meet) | Core Orea Meet application and source code | Primary project |

[Explore all organization repositories](https://github.com/orgs/Orea-Meet/repositories)

## Explore Orea Meet

| Resource | Destination |
|---|---|
| Live platform | [orea.xps-global.site](https://orea.xps-global.site) |
| Main repository | [Orea-Meet/orea-meet](https://github.com/Orea-Meet/orea-meet) |
| Source license | [GNU AGPLv3](https://github.com/Orea-Meet/orea-meet/blob/main/LICENSE) |
| Security reporting | [Private Vulnerability Reporting](https://github.com/Orea-Meet/orea-meet/security/advisories/new) |
| Infrastructure protection | [Cloudflare Project Galileo](https://www.cloudflare.com/galileo/) |

## Project documentation

<details>
<summary><strong>Architecture and technical principles</strong></summary>

Orea Meet is built around browser-based real-time communication.

Its conceptual architecture consists of four areas:

**1. Browser communication layer**

The browser provides the user-facing meeting experience, including camera and microphone access, participant interfaces, screen sharing, and live chat.

**2. Real-time communication layer**

WebRTC provides the real-time media communication capabilities. Connection establishment and signaling coordinate the communication between participants.

**3. Room and session layer**

Rooms provide the temporary context in which participants communicate. The architecture prioritizes ephemeral sessions rather than persistent meeting spaces.

**4. Infrastructure and delivery layer**

The platform operates through its web infrastructure, with Cloudflare Project Galileo protection supporting its infrastructure security.

These descriptions represent architectural responsibilities rather than a guarantee of a particular network topology or implementation detail.

For implementation-level information, inspect the [main repository](https://github.com/Orea-Meet/orea-meet).

</details>

<details>
<summary><strong>Security disclosure</strong></summary>

Security is a core responsibility of the Orea Meet project.

We welcome responsible vulnerability research and encourage security researchers to report issues privately.

**Report a vulnerability:**

[Open GitHub Private Vulnerability Reporting](https://github.com/Orea-Meet/orea-meet/security/advisories/new)

Please:

- Provide a clear description of the suspected vulnerability.
- Include the affected component or area.
- Explain the potential security impact.
- Include reproducible evidence where appropriate.
- Allow maintainers reasonable time to investigate and address the issue before public disclosure.

**Please do not publish unpatched security vulnerabilities in public issues or discussions.**

Cloudflare Project Galileo provides infrastructure protection. It does not replace application-level security reviews or responsible vulnerability disclosure.

</details>

<details>
<summary><strong>Governance and project stewardship</strong></summary>

Orea Meet is maintained as an open-source project under the GNU Affero General Public License v3.0.

Our governance principles are:

- **Transparency:** Technical decisions should be understandable and reviewable.
- **Accountability:** Changes should be traceable through repository history and pull requests.
- **Security:** Security-sensitive changes receive appropriate scrutiny.
- **Accessibility:** Contributions should be evaluated on their technical and practical merit.
- **Sustainability:** Long-term maintainability takes priority over unnecessary complexity.

Project maintainers oversee repository maintenance, technical direction, and release stewardship.

Contributors are encouraged to discuss substantial changes before implementation and submit focused pull requests.

The published license governs the rights and obligations associated with the source code.

</details>

## Contributing

We welcome thoughtful contributions that improve the platform's reliability, privacy, accessibility, security, and maintainability.

You can participate by:

- Reporting reproducible bugs.
- Suggesting meaningful improvements.
- Reviewing existing issues.
- Auditing implementation and security practices.
- Submitting focused pull requests.
- Improving technical documentation.

Start with the [main repository](https://github.com/Orea-Meet/orea-meet).

Before contributing, review the repository's license and any contribution guidance published there.

---

<div align="center">

**Communication should be open. Privacy should be fundamental.**

[Website](https://orea.xps-global.site) · [GitHub](https://github.com/Orea-Meet) · [Source Code](https://github.com/Orea-Meet/orea-meet)

<sub>Orea Meet — Open-source communication infrastructure.</sub>

</div>
