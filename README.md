# dpitools

### Open Internet Engineering · Network Research · Resilient Connectivity

Open-source networking projects by an independent developer: deep packet inspection (DPI) research and traffic analysis, VPN and proxy software, DNS, and internet accessibility.

I build and investigate technologies that help people understand network restrictions, analyze traffic behavior, and experiment with alternative connectivity methods.

My work spans deep packet inspection (DPI) research, VPN technologies, DNS, proxy infrastructure, domain fronting, and network monitoring.

---

## Which project should I start with?

For DPI and packet-analysis research, start with **MedoDPI**. It is an analysis
workbench, not a consumer VPN. For a connectivity client, compare **Warpnest**
and **MedoVPN-Bridge**: Warpnest brings multiple transport engines into one
client, while MedoVPN-Bridge uses a client plus separately deployed
Google Apps Script and Cloudflare Worker relay components. They are different
architectures, not interchangeable implementations.

**MedoFront-VPN** is the standalone Windows client; **MedoVPN-Bridge** is the
multi-component relay architecture. **Sni-Spoofing** is a focused proxy/evasion
engine, while MedoDPI is for traffic analysis and research. These projects have
different maturity and verification levels; read each status section before
relying on a feature.

Public source is not automatically licensed for reuse. Check each repository's
`LICENSE`; only explicitly licensed projects grant the reuse terms stated there.

## Project comparison

| Project | Best fit | Current status | Documentation and releases |
|---|---|---|---|
| [MedoDPI](https://github.com/dpitools/DPI) | Packet analysis and DPI research | 57 methods are catalogued; offline analysis is available, while live browser adapters are experimental and method/platform-specific. | [Method status](https://github.com/dpitools/DPI/blob/main/docs/feature-status.md) · [Platform matrix](https://github.com/dpitools/DPI/blob/main/docs/PLATFORM_CAPABILITY_MATRIX.md) · [Releases](https://github.com/dpitools/DPI/releases) |
| [Warpnest](https://github.com/dpitools/Warpnest) | Trying multiple connectivity engines from one client | Network-free tests cover core behavior; real engine connections depend on providers and networks. No tagged release is published. | [README and setup guide](https://github.com/dpitools/Warpnest#readme) · [Releases](https://github.com/dpitools/Warpnest/releases) |
| [MedoVPN-Bridge](https://github.com/dpitools/MedoVPN-Bridge) | A client connected to separately deployed relay services | v3.3 is published. Availability depends on network conditions and the deployed Google Apps Script and Cloudflare Worker components. | [README and build guide](https://github.com/dpitools/MedoVPN-Bridge#readme) · [Releases](https://github.com/dpitools/MedoVPN-Bridge/releases) |

These are different kinds of projects, not interchangeable products. No
end-to-end video demonstrations are linked from this profile yet; demos and
performance claims should include a dated procedure and reproducible evidence.

## 🚀 Featured Projects

### [MedoDPI](https://github.com/dpitools/DPI)
**Network Analysis & Deep Packet Inspection Research**

A local browser-based network analysis and DPI research platform built with Go, React, and TypeScript.

- **Works today:** passive packet analysis, offline research workflows, and selected Linux browser adapters, as described in dated QA reports.
- **Experimental:** live browser adapters and network-dependent experiments; support varies by method and platform.
- **Planned:** the broader research/VPN product described in the specifications is not complete. No delivery date is published.
- 57 registered research methods.
- Passive packet capture and PCAP/PCAPNG analysis.
- TCP stream and protocol inspection.
- DPI research workbench and experimental workflows.
- Selected Linux browser adapters and live experiments.

*Implementation status and platform support vary by method. See the project's feature-status and QA documentation.*

### [Warpnest](https://github.com/dpitools/Warpnest)
**Multi-Engine Connectivity Toolkit**

A Go-based connectivity toolkit bringing several VPN and transport technologies together.

- **Works today:** network-free Go tests cover protocol, profile, proxy, and SSTP behavior.
- **Experimental:** provider- and network-dependent engine operation; a passing unit test does not establish availability across networks.
- **Planned:** no public roadmap or tagged release is currently published.
- Cloudflare WARP and MASQUE.
- WireGuard and MS-SSTP.
- Psiphon and Lantern integrations.
- Connection validation and network diagnostics.
- Desktop GUI and command-line workflows.

### [MedoVPN-Bridge](https://github.com/dpitools/MedoVPN-Bridge)
**Alternative Connectivity & Relay Research**

An experimental connectivity project exploring domain fronting and multi-stage relay architectures.

- **Works today:** the repository documents a Go client and relay components; its release history includes v3.3.
- **Experimental:** relay reliability depends on network conditions and the separately deployed services.
- **Deployment note:** changing repository source does not update an existing Worker or Apps Script deployment.
- Go-based client.
- Domain-fronting capabilities.
- Google Apps Script and Cloudflare Worker relay components.
- Connectivity diagnostics and network-condition testing.

### [Sni-Spoofing](https://github.com/dpitools/Sni-Spoofing)
**Focused Proxy/Evasion Research**

A separate Go proxy project focused on SNI and traffic-handling strategies. It
is not a packet analyzer like MedoDPI or a multi-engine client like Warpnest.
Its README claims require independent, network-specific validation; it has no
published release at this time.

### [MedoFront-VPN](https://github.com/dpitools/MedoFront-VPN)
**Standalone Windows Client**

An experimental standalone client with a local HTTP/HTTPS proxy and fronting
relay behavior. It is distinct from MedoVPN-Bridge's separately deployed
multi-component relay. See its README for current build and verification limits.

Performance figures in individual repositories are observations only when accompanied by
their test conditions and date. They are not guarantees or general goals; planned work
is identified separately from measured results.

---

## 🔬 Areas of Research

- Deep Packet Inspection and traffic analysis.
- TCP/IP behavior and packet manipulation research.
- VPN and alternative transport technologies.
- DNS tunneling and resolver infrastructure.
- Domain fronting and proxy architectures.
- Network monitoring and connectivity diagnostics.
- Internet accessibility under restrictive network conditions.

## 🛠️ Engineering Principles

- Open-source development and transparent documentation.
- Reproducible testing and technical verification.
- Clear separation of implemented, experimental, simulated, and planned features.
- Responsible security research and authorized testing.
- Honest reporting of limitations and unsuccessful experiments.

## 🌐 Explore More Projects

Other original projects include:

- [MedoVPN-Direct](https://github.com/dpitools/MedoVPN-Direct)
- [Bale-VPN](https://github.com/dpitools/Bale-VPN)
- [Domain-Fronting-app-vpn](https://github.com/dpitools/Domain-Fronting-app-vpn)
- [Mikrotik-Load-Balance-Configs](https://github.com/dpitools/Mikrotik-Load-Balance-Configs)
- [Network-Monitoring-App](https://github.com/dpitools/Network-Monitoring-App)
- [vercel-proxy-last](https://github.com/dpitools/vercel-proxy-last)

Forks are retained for reference only; none is actively maintained by dpitools.
They are listed separately below and are not part of the current project lineup.

<details>
<summary>Upstream forks (reference only; none actively maintained)</summary>

- [3X-ui.3.7.0](https://github.com/dpitools/3X-ui.3.7.0)
- [Aether](https://github.com/dpitools/Aether)
- [ArasClient](https://github.com/dpitools/ArasClient)
- [BaleVPN](https://github.com/dpitools/BaleVPN)
- [CottenDNS](https://github.com/dpitools/CottenDNS)
- [MasterDnsVPN](https://github.com/dpitools/MasterDnsVPN)
- [MITM-DomainFronting](https://github.com/dpitools/MITM-DomainFronting)
- [Nova-Proxy](https://github.com/dpitools/Nova-Proxy)
- [PattNG](https://github.com/dpitools/PattNG)
- [Serverless-for-Iran](https://github.com/dpitools/Serverless-for-Iran)
- [SoftEtherVPN](https://github.com/dpitools/SoftEtherVPN)
- [SpiderPanel](https://github.com/dpitools/SpiderPanel)
- [UAC-SNI-Spoofer-Android](https://github.com/dpitools/UAC-SNI-Spoofer-Android)
- [vless-deploy](https://github.com/dpitools/vless-deploy)
- [vodiwalker_panel](https://github.com/dpitools/vodiwalker_panel)

</details>

[Explore all repositories →](https://github.com/dpitools?tab=repositories)

## 🤝 Collaboration

Contributions, technical feedback, bug reports, and research discussions are welcome.

Before opening an issue, please include the project version, operating system, reproduction steps, and relevant sanitized logs.

For security-sensitive reports, avoid publishing credentials, private keys, or exploit details in public issues.

---

**Maintainer:** [@dpitools](https://github.com/dpitools)

**Mission:** Building open-source technologies for a more accessible, resilient, and open internet.
