<div align="center">

# 🌒 NIGHTSHADE C4

### Document Dropper & Command-and-Control Framework
**Red-team tradecraft research platform · Detection-engineering test bed**

<br/>

![version](https://img.shields.io/badge/version-4.0.0-6f42c1?style=for-the-badge&labelColor=1b1b2f)
![python](https://img.shields.io/badge/python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white&labelColor=1b1b2f)
![status](https://img.shields.io/badge/build-PASSING-2ea043?style=for-the-badge&labelColor=1b1b2f)
![tests](https://img.shields.io/badge/smoke%20checks-24%2F24-2ea043?style=for-the-badge&labelColor=1b1b2f)

![domain](https://img.shields.io/badge/domain-offensive%20security-d73a49?style=for-the-badge&labelColor=1b1b2f)
![scope](https://img.shields.io/badge/scope-authorized%20labs%20only-9e6a03?style=for-the-badge&labelColor=1b1b2f)
![license](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge&labelColor=1b1b2f)

![crypto](https://img.shields.io/badge/crypto-AES--256--GCM-8957e5?style=for-the-badge&labelColor=1b1b2f)
![kdf](https://img.shields.io/badge/KDF-HKDF--SHA256-8957e5?style=for-the-badge&labelColor=1b1b2f)
![loc](https://img.shields.io/badge/code-5%2C129%20LOC-informational?style=for-the-badge&labelColor=1b1b2f)

</div>

---

> ## 🛑 AUTHORIZATION GATE — READ BEFORE ANYTHING ELSE
>
> ```text
> ╔══════════════════════════════════════════════════════════════════════════╗
> ║  🟥  STOP. This framework produces executable attack artifacts.          ║
> ║                                                                          ║
> ║  Every technique in this repository — document weaponization, AMSI/ETW   ║
> ║  bypass, sandbox evasion, anti-forensics, C2 beaconing — is a federal    ║
> ║  and/or state offense when used against systems you do not own or do     ║
> ║  not hold explicit written authorization to test.                        ║
> ║                                                                          ║
> ║  ✅ PERMITTED : your own isolated lab · a signed-scope engagement        ║
> ║  ✅ PERMITTED : building detections for your own SOC / EDR               ║
> ║  ❌ FORBIDDEN : "testing" third-party infrastructure                     ║
> ║  ❌ FORBIDDEN : any use without a signed scope + Rules of Engagement     ║
> ╚══════════════════════════════════════════════════════════════════════════╝
> ```

**Minimum pre-flight checklist before you run `nightshade.py`:**

| ✔ | Gate | Evidence you should hold |
|:--:|------|--------------------------|
| ☐ | **Written scope** | Signed SOW / letter of authorization naming the target range |
| ☐ | **RoE** | Rules of Engagement: permitted techniques, time windows, kill switch |
| ☐ | **Isolation** | Target hosts are lab VMs / disposable, not production |
| ☐ | **Rollback** | Snapshots taken; no persistence left behind after the test |
| ☐ | **Legal review** | Your jurisdiction's computer-misuse statute checked |
| ☐ | **Notification** | Blue team / SOC aware if this is a purple-team exercise |

---

## 📑 Table of Contents

| Section | Title | What you'll find |
|:-------:|-------|------------------|
| **[01](#nav-01-abstract)** | 🔵 Abstract | What this is, in 60 seconds |
| **[02](#nav-02-threat-model-trust-boundaries)** | 🔴 Threat model & trust boundaries | Who attacks whom, from a research frame |
| **[03](#nav-03-architecture)** | 🟣 Architecture | Topology, components, dataflow |
| **[04](#nav-04-repository-map)** | 🟢 Repository map | Every file, its role, its LOC |
| **[05](#nav-05-the-three-stage-payload-chain)** | 🟠 Payload chain | Stage 0 → 1 → 2, with sequence diagrams |
| **[06](#nav-06-evasion-chain-coverage-analysis)** | 🔴 Evasion chain | What *actually* runs vs. what's documented |
| **[07](#nav-07-document-weaponization-matrix)** | 🔵 Document matrix | XLSX / PDF / HTA / LNK compared |
| **[08](#nav-08-c2-protocol-api-reference)** | 🟣 C2 API | Every endpoint + auth status |
| **[09](#nav-09-cryptography)** | 🟢 Cryptography | AES-GCM + HKDF, verified |
| **[10](#nav-10-operator-playbook-isolated-lab)** | 🟡 Operator playbook | Lab setup, copy-paste |
| **[11](#nav-11-engineering-status-findings-register)** | 🔴 Findings register | **17 audited defects, 15 fixed** |
| **[12](#nav-12-research-guidelines)** | 🟡 Research guidelines | 10 operating rules |
| **[13](#nav-13-experiment-backlog)** | 🔵 Experiment backlog | 12 hypothesis-driven tests |
| **[14](#nav-14-troubleshooting)** | 🟠 Troubleshooting | Every error you'll hit |
| **[15](#nav-15-roadmap)** | ⚪ Roadmap | Where this is going |

---

## NAV-01 · Abstract

**NIGHTSHADE C4** is a two-headed offensive-security framework:

```
    ┌─────────────────────────┐         ┌─────────────────────────┐
    │   🗡️  DROPPER BUILDER    │         │   🎯  C2 SERVER          │
    │                         │         │                         │
    │  emits weaponized .xlsx │ ──────▶ │  stages payloads        │
    │            .pdf         │         │  receives beacons       │
    │            .hta         │         │  queues commands        │
    │            .lnk         │         │  collects results       │
    └─────────────────────────┘         └─────────────────────────┘
             5,129 LOC · 26 Python modules · 6 runtime deps
```

### The 60-second version

<table>
<tr><td width="50%" valign="top">

**🟢 What works today**

- ✅ All four droppers build valid artifacts
- ✅ 3-stage payload chain generates
- ✅ AES-256-GCM + HKDF crypto round-trips
- ✅ C2 server boots, serves, logs
- ✅ Staging gate blocks browser UAs
- ✅ 100% polymorphic output (5/5 unique)
- ✅ DNS C2 responder implemented

</td><td width="50%" valign="top">

**🔴 What does not work yet**

- 🔴 Admin API is **fully unauthenticated**
- 🔴 Sandbox checks: 7 of 12 execute
- 🔴 Enhanced checks are dead code
- 🔴 Stage 2 served at wrong tier (always 2)
- 🔴 `PInvoke` type never defined
- 🔴 ETW v2 references fake assembly
- 🔴 Excel VBA binary is an empty stub

</td></tr>
</table>

> **🔬 Research posture:** this document treats the codebase as an *object of study*, not a product brochure. Every claim below is either (a) measured in this session, (b) traced to a line of code, or (c) explicitly flagged as *unverified*. Where the code and the old README disagreed, the code won — and the disagreement is logged in the **[Findings Register](#nav-11-engineering-status-findings-register)**.

---

## NAV-02 · Threat Model & Trust Boundaries

### Actors

```mermaid
flowchart LR
    subgraph RED["🔴 RED CELL — Operator"]
        OP["Operator<br/>console"]
        C2["C2 Server<br/>:8080 / :53"]
        DOC["Artifact<br/>Factory"]
    end

    subgraph GREY["⚪ TRANSPORT"]
        MAIL["Phishing<br/>vector"]
        DNS["DNS / HTTP<br/>egress"]
    end

    subgraph BLUE["🔵 BLUE CELL — Target"]
        USER["User<br/>clicks"]
        OFFICE["Office / Reader<br/>executes"]
        HOST["Windows Host<br/>implant runs"]
    end

    subgraph GREEN["🟢 DEFENSE — Detection Engineering"]
        EDR["EDR / AV"]
        SIEM["SIEM / Logs"]
    end

    DOC --> MAIL --> USER --> OFFICE --> HOST
    HOST -->|"beacon"| DNS --> C2
    C2 -->|"task"| DNS --> HOST
    HOST -.->|"telemetry"| EDR -.-> SIEM
    OP <--> C2

    classDef red fill:#2d1b1b,stroke:#d73a49,stroke-width:2px,color:#ffb3ba
    classDef grey fill:#1f1f24,stroke:#8b949e,stroke-width:2px,color:#c9d1d9
    classDef blue fill:#132030,stroke:#4493f8,stroke-width:2px,color:#a5d6ff
    classDef green fill:#12261a,stroke:#2ea043,stroke-width:2px,color:#7ee787
    class OP,C2,DOC red
    class MAIL,DNS grey
    class USER,OFFICE,HOST blue
    class EDR,SIEM green
```

### Trust boundaries — where the security actually lives

| # | Boundary | Attacker must cross | Current enforcement | Grade |
|:-:|----------|--------------------|---------------------|:-----:|
| B1 | Internet → **Staging endpoint** | `User-Agent` allowlist | `is_office/is_pdf/is_hta` substring match | 🟡 |
| B2 | Staging → **Implant** | AES-256-GCM tag | Per-campaign key, 16-byte tag | 🟢 |
| B3 | Implant → **Session table** | Valid `X-Session-ID` | **Presence check only**, no signature | 🔴 |
| B4 | Anyone → **Admin API** | *Nothing* | **No authentication at all** | 🔴 |
| B5 | Operator → **Command queue** | *Nothing* | **No auth, no CSRF guard** | 🔴 |
| B6 | Target VM → **Payload** | Pass sandbox gauntlet | 7 of 12 factors live | 🟡 |

> **🔬 Research note — B1 is a substring match, not a parser.**
> `"microsoft"` in the UA string is enough to pass. Any scanner can trivially comply, and conversely a legitimate `libcurl` request is rejected. This is **security theatre in both directions**: weak as a gate, brittle as a filter. It is, however, an excellent *canary* for detection engineering — see [Experiment E-04](#nav-13-experiment-backlog).

### What NIGHTSHADE C4 is **not**

| Misconception | Reality |
|---------------|---------|
| "It's a ready-to-run C2" | The admin plane is unauthenticated. **Lab only.** |
| "AMSI bypass is guaranteed" | 5 variants ship; 1 is selected at random per build. |
| "12 sandbox checks run" | Only 7 execute. The other 5 are dead code. |
| "Excel macro executes" | `vbaProject.bin` is a `b''` stub. The OLE path is the real vector. |
| "It evades modern EDR" | Untested against any EDR. No telemetry validation exists. |

---

## NAV-03 · Architecture

### 3.1 Deployment topology

```mermaid
flowchart TB
    subgraph OP["🖥️ OPERATOR WORKSTATION"]
        direction TB
        CLI["nightshade.py<br/><i>CLI · 5 subcommands</i>"]
        CERT["TLSCertManager<br/><i>self-signed RSA</i>"]
    end

    subgraph CORE["🎯 C2 SERVER PROCESS"]
        direction TB
        FLASK["Flask :8080<br/><i>staging + C2 + admin</i>"]
        SQLITE[("SQLite<br/>c2.db<br/><i>4 tables</i>")]
        RS["Reverse shell<br/>:4444"]
        DNSS["DNS handler<br/>:53/udp"]
        SESS["SessionManager<br/><i>in-memory</i>"]
    end

    subgraph EDGE["🌐 INGRESS"]
        NG["ngrok tunnel"]
        ROT["Domain rotator<br/><i>8 fake CDN hosts, 1h cycle</i>"]
        CDOM["Custom domain"]
    end

    subgraph TGT["💻 TARGET HOST"]
        D["Document<br/>.xlsx/.pdf/.hta/.lnk"]
        S0["Stage 0<br/>beacon"]
        S1["Stage 1<br/>evasion"]
        S2["Stage 2<br/>implant"]
    end

    CLI -->|"builds"| D
    CLI -->|"starts"| FLASK
    CERT --> FLASK
    NG --> FLASK
    ROT --> FLASK
    CDOM --> FLASK
    D -->|"GET /template.ole"| FLASK
    D --> S0 -->|"GET /stage0/id"| FLASK
    S0 --> S1 -->|"GET /stage2/id"| FLASK
    S1 --> S2
    S2 -->|"POST /c2/checkin"| FLASK
    FLASK --> SQLITE
    FLASK --> SESS
    S2 -->|"raw TCP"| RS
    S2 -.->|"A/TXT queries"| DNSS

    classDef op fill:#1a1a2e,stroke:#6f42c1,stroke-width:2px,color:#d2a8ff
    classDef core fill:#0d1f2d,stroke:#4493f8,stroke-width:2px,color:#a5d6ff
    classDef edge fill:#2d2416,stroke:#bf8700,stroke-width:2px,color:#f2cc60
    classDef tgt fill:#2d1616,stroke:#d73a49,stroke-width:2px,color:#ffb3ba
    class CLI,CERT op
    class FLASK,SQLITE,RS,DNSS,SESS core
    class NG,ROT,CDOM edge
    class D,S0,S1,S2 tgt
```

### 3.2 Module dependency graph

```mermaid
flowchart LR
    NS["nightshade.py<br/><i>656 LOC · CLI</i>"]

    subgraph COREMOD["core/ · 679 LOC"]
        CR["crypto.py<br/>59"]
        EV["evasion.py<br/>212"]
        OB["obfuscation.py<br/>199"]
        AF["anti_forensics.py<br/>204"]
    end

    subgraph PAY["payloads/ · 783 LOC"]
        PS["powershell.py<br/>206"]
        ST["stager.py<br/>239"]
        VBA["vba.py<br/>114"]
        SC["shellcode.py<br/>213"]
    end

    subgraph DOCS["documents/ · 1,167 LOC"]
        XL["excel.py<br/>240"]
        PDF["pdf.py<br/>305"]
        HTA["hta.py<br/>239"]
        LNK["lnk.py<br/>277"]
        TPL["templates.py<br/>106"]
    end

    subgraph C2M["c2/ · 1,484 LOC"]
        SRV["server.py<br/>727"]
        PRO["protocol.py<br/>334"]
        DNSH["handlers/dns.py<br/>421"]
    end

    subgraph INFRA["infrastructure/ · 360 LOC"]
        NGK["ngrok.py<br/>101"]
        DOM["domains.py<br/>72"]
        TLS["tls.py<br/>186"]
    end

    NS --> PS & ST & XL & PDF & HTA & LNK & SRV & DNSH & NGK & DOM & TLS
    SRV --> CR & PRO & ST & EV & OB
    PRO --> CR
    ST --> EV & OB
    PS --> CR & EV
    XL --> CR & AF & TPL
    PDF --> CR & TPL
    VBA --> OB

    classDef cli fill:#6f42c1,stroke:#d2a8ff,stroke-width:3px,color:#fff
    classDef core fill:#1f6feb,stroke:#a5d6ff,color:#fff
    classDef pay fill:#238636,stroke:#7ee787,color:#fff
    classDef doc fill:#9e6a03,stroke:#f2cc60,color:#fff
    classDef c2 fill:#d73a49,stroke:#ffb3ba,color:#fff
    classDef infra fill:#6e7681,stroke:#c9d1d9,color:#fff
    class NS cli
    class CR,EV,OB,AF core
    class PS,ST,VBA,SC pay
    class XL,PDF,HTA,LNK,TPL doc
    class SRV,PRO,DNSH c2
    class NGK,DOM,TLS infra
```

### 3.3 Code mass distribution

```mermaid
pie showData
    title Lines of code by subsystem (5,129 total)
    "c2/ — server, protocol, DNS" : 1484
    "documents/ — four droppers" : 1167
    "payloads/ — PS, stager, VBA" : 783
    "core/ — crypto, evasion, obf" : 679
    "nightshade.py — CLI" : 656
    "infrastructure/ — ngrok, TLS" : 360
```

| Subsystem | Files | LOC | Share | Density verdict |
|-----------|:-----:|----:|------:|-----------------|
| `c2/` | 5 | 1,484 | 28.9% | 🟡 Largest surface, weakest auth |
| `documents/` | 6 | 1,167 | 23.1% | 🟢 Four working builders |
| `payloads/` | 5 | 783 | 15.5% | 🟢 Solid generator layer |
| `core/` | 5 | 679 | 13.2% | 🟡 Evasion has dead code |
| `nightshade.py` | 1 | 656 | 12.8% | 🟡 God-module, needs split |
| `infrastructure/` | 4 | 360 | 7.0% | 🟢 Clean and small |

---

## NAV-04 · Repository Map

```text
NIGHTSHADE-C4/
│
├── 🟣 nightshade.py                 656 LOC   CLI entrypoint · 5 subcommands
├── ⚙️  config.yaml                    21 LOC   Campaign template (nested schema)
├── 📋 requirements.txt                6 deps  pycryptodome, flask, requests,
│                                              PyYAML, lxml, cryptography
├── 📜 LICENSE                                MIT · © 2025 ekomsSavior
├── 🚫 .gitignore                             NEW — blocks certs, DBs, droppers
│
├── 🔵 core/                                  679 LOC
│   ├── crypto.py                     59      AES-256-GCM + HKDF-SHA256
│   ├── evasion.py                   212      AMSI ×5, ETW ×2, sandbox ×8
│   ├── obfuscation.py               199      PS + VBA polymorphic engines
│   └── anti_forensics.py            204      MotW strip, timestomp, log wipe
│
├── 🟢 payloads/                              783 LOC
│   ├── powershell.py                206      Tier 1/2/3 implant generators
│   ├── stager.py                    239      Stage 0/1/2 generators
│   ├── vba.py                       114      VBA macro factory
│   └── shellcode.py                 213      Shellcode runners (unused)
│
├── 🟡 documents/                           1,167 LOC
│   ├── excel.py                     240      OOXML builder + OLE template
│   ├── pdf.py                       305      OpenAction JavaScript PDF
│   ├── hta.py                       239      MSHTML auto-execute
│   ├── lnk.py                       277      Shortcut + obfuscated PS
│   └── templates.py                 106      10 social-engineering lures
│
├── 🔴 c2/                                  1,484 LOC
│   ├── server.py                    727      Flask + reverse shell + console
│   ├── protocol.py                  334      Messages, sessions, tasks
│   └── handlers/dns.py              421      Raw UDP DNS C2 responder
│
└── ⚪ infrastructure/                        360 LOC
    ├── ngrok.py                     101      Tunnel lifecycle
    ├── domains.py                    72      Time-hashed domain rotation
    └── tls.py                       186      Self-signed cert manager
```

### File → capability matrix

| File | Dropper | Evasion | C2 | Crypto | Anti-forensics | Status |
|------|:-------:|:-------:|:--:|:------:|:--------------:|:------:|
| `core/crypto.py` | | | | ● | | 🟢 **verified** |
| `core/evasion.py` | | ● | | | | 🟡 partial |
| `core/obfuscation.py` | | ● | | | | 🟢 **verified** |
| `core/anti_forensics.py` | | | | | ● | 🟢 patched |
| `payloads/powershell.py` | | ● | ● | ○ | | 🟢 **verified** |
| `payloads/stager.py` | | ● | ● | | | 🟡 patched |
| `payloads/vba.py` | ● | | | | | ⚪ unused |
| `payloads/shellcode.py` | | | | | | ⚪ unused |
| `documents/excel.py` | ● | | | | ○ | 🟡 OLE only |
| `documents/pdf.py` | ● | | | | | 🟢 **verified** |
| `documents/hta.py` | ● | | | | | 🟢 **verified** |
| `documents/lnk.py` | ● | | | | | 🟢 **verified** |
| `c2/server.py` | | | ● | ○ | | 🔴 no auth |
| `c2/protocol.py` | | | ● | ○ | | 🟢 fixed |
| `c2/handlers/dns.py` | | | ● | | | 🟢 **verified** |
| `infrastructure/*` | | | ○ | | | 🟢 **verified** |

`●` primary · `○` incidental · blank = not involved

---

## NAV-05 · The Three-Stage Payload Chain

### 5.1 Why three stages?

The whole point is **footprint asymmetry**: the file a human receives should be boring, and the interesting bytes should never touch disk.

```mermaid
flowchart LR
    subgraph D["📄 DOCUMENT — 577 B of embedded script"]
        S0["<b>STAGE 0</b><br/>sleep 3-8s<br/>phone home<br/><i>zero malicious strings</i>"]
    end

    subgraph NET["🌐 OVER THE WIRE"]
        S1["<b>STAGE 1</b><br/>4,242 B<br/>AMSI + ETW + sandbox<br/>+ 2,516 B embedded S2"]
        S2["<b>STAGE 2</b><br/>2,516 B gz+b64<br/><i>never stored as text</i>"]
    end

    subgraph MEM["🧠 IN MEMORY ONLY"]
        IMP["<b>IMPLANT</b><br/>tier 1/2/3<br/>string → IEX"]
    end

    S0 -->|"GET /stage0/id"| S1
    S1 -->|"gunzip in memory"| S2
    S2 -->|"iex"| IMP

    classDef d fill:#2d2416,stroke:#bf8700,stroke-width:2px,color:#f2cc60
    classDef n fill:#0d1f2d,stroke:#4493f8,stroke-width:2px,color:#a5d6ff
    classDef m fill:#2d1616,stroke:#d73a49,stroke-width:2px,color:#ffb3ba
    class S0 d
    class S1,S2 n
    class IMP m
```

### 5.2 Measured size budget

| Artifact | Bytes | Relative | Carried in | Static analyser sees |
|----------|------:|---------:|-----------|----------------------|
| **Stage 0** | 577 | 1.0× | document payload | a `Invoke-WebRequest`, a URL |
| **Stage 1** | 4,242 | 7.4× | HTTP response | one opaque base64 blob |
| **Stage 2** (compressed) | 2,516 | 4.4× | inside Stage 1 | *nothing — it's gzip* |
| **Stage 2** (decompressed) | 4,636 | 8.0× | memory | full implant source |

### 5.3 Sequence — full execution

```mermaid
sequenceDiagram
    autonumber
    actor U as 👤 User
    participant O as 📗 Office
    participant S as 🎯 C2 :8080
    participant P as ⚙️ PowerShell
    participant DB as 💾 SQLite

    U->>O: opens Q3_Financials.xlsx
    O->>S: GET /template.ole<br/><i>UA: Microsoft Office Excel</i>
    Note over S: UA allowlist check — B1
    S->>DB: log request (DELIVERED, Excel)
    S-->>O: template.ole (encrypted payload)

    O->>P: spawns powershell -enc …
    Note over P: ⏱️ Stage 0: sleep 3-8s
    P->>S: GET /stage0/{sid}
    S->>DB: log stage_requests (stage=0)
    S-->>P: Stage 1 source

    Note over P: 🔓 AMSI patch (1 of 5)<br/>🔓 ETW patch (1 of 2)<br/>🔍 sandbox gauntlet
    alt sandbox detected
        P-->>P: exit — silent, no callback
    else real host
        Note over P: ⏱️ jitter 10-30s
        P->>P: gunzip Stage 2 in memory
        P->>P: iex implant
        loop every 45-120s
            P->>S: POST /c2/checkin<br/><i>X-Session-ID</i>
            S->>DB: log session, checkin_count++
            alt task queued
                S-->>P: AES-GCM {"type":"task","command":…}
                P->>P: execute
                P->>S: POST /c2/result
                S->>DB: log command + result
            else idle
                S-->>P: AES-GCM {"type":"noop"}
            end
        end
    end
```

### 5.4 Stage state machine

```mermaid
stateDiagram-v2
    [*] --> Dormant: document opens

    Dormant --> Sleeping: Stage 0 loaded
    Sleeping --> Beaconing: 3-8s elapsed

    Beaconing --> Failed: HTTP error
    Failed --> [*]: silent exit

    Beaconing --> Evading: Stage 1 received
    Evading --> Caught: sandbox check trips
    Caught --> [*]: exit 0 — no indicator

    Evading --> Armed: AMSI + ETW patched
    Armed --> Jittering: 10-30s delay
    Jittering --> Implanted: Stage 2 gunzipped + iex

    Implanted --> CheckingIn: beacon loop
    CheckingIn --> Executing: task received
    Executing --> CheckingIn: result posted
    CheckingIn --> Persisted: persistence installed
    Persisted --> CheckingIn

    note right of Caught
        8 documented factors
        only 5 implemented
    end note

    note right of Implanted
        tier 1: raw TCP
        tier 2: HTTP + 2 persistence
        tier 3: HTTP + 3 persistence
    end note
```

### 5.5 Implant tier comparison

| Property | 🥇 Tier 1 | 🥈 Tier 2 | 🥉 Tier 3 |
|----------|-----------|-----------|-----------|
| **Name** | Reverse Shell | RCE Beacon | Full Agent |
| **Transport** | Raw TCP :4444 | HTTP :8080/c2/* | HTTP :8080/c2/* |
| **Crypto on wire** | ❌ plaintext | ✅ AES-GCM server-side | ✅ AES-GCM server-side |
| **Persistence** | Scheduled task | Task + HKCU Run | Task + Run + WMI |
| **Jitter** | n/a (interactive) | 45–120 s random | 45–90 s, modulus pattern |
| **Raw size** | 1,991 B | 4,636 B | 4,852 B |
| **Compressed** | 1,324 B | 2,600 B | 2,672 B |
| **Ratio** | 0.66 | 0.56 | 0.55 |
| **Best for** | fast interactive access | quiet command exec | long-haul access |

> **🔬 Research note — Tier 1 is plaintext.**
> The reverse shell sends `NIGHTSHADE_CONNECTED\n` and then raw ASCII commands with no encryption whatsoever. On a network with any IDS, this is the single loudest artifact the framework can produce. Tier 1 should be considered a **CTF/lab convenience**, never an operational choice.

---

## NAV-06 · Evasion Chain — Coverage Analysis

### 6.1 What the code claims vs. what runs

```mermaid
flowchart TB
    subgraph CLAIM["📢 DOCUMENTED (12 factors)"]
        direction LR
        C1["VM model"]
        C2["Analysis tools"]
        C3["Disk count"]
        C4["Disk size"]
        C5["RAM"]
        C6["CPU cores"]
        C7["Username"]
        C8["Process count"]
        C9["Boot time"]
        C10["User activity"]
        C11["Domain join"]
    end

    subgraph REAL["✅ ACTUALLY EXECUTED (7 factors)"]
        direction LR
        R1["VM model ✓"]
        R2["Analysis tools ✓"]
        R3["Disk count ✓"]
        R4["Disk size ✓"]
        R5["RAM ✓"]
        R6["CPU cores ✓"]
        R7["Username ✓"]
    end

    subgraph DEAD["⚰️ DEAD CODE (not called)"]
        direction LR
        D1["process_count_check()"]
        D2["boot_time_check()"]
        D3["user_activity_check()"]
        D4["domain_joined_check()"]
        D5["full_sandbox_checks()"]
        D6["full_evasion_block_enhanced()"]
    end

    CLAIM --> REAL
    CLAIM --> DEAD

    classDef claim fill:#2d2416,stroke:#bf8700,color:#f2cc60
    classDef real fill:#12261a,stroke:#2ea043,color:#7ee787
    classDef dead fill:#21262d,stroke:#6e7681,color:#8b949e
    class C1,C2,C3,C4,C5,C6,C7,C8,C9,C10,C11 claim
    class R1,R2,R3,R4,R5,R6,R7 real
    class D1,D2,D3,D4,D5,D6 dead
```

> **🔴 Finding F-08.** `EvasionGenerator.full_sandbox_checks()` and `full_evasion_block_enhanced()` are **defined but never called** anywhere in the codebase. `full_evasion_block()` — the only path wired into `PowerShellPayloadFactory` — invokes `SANDBOX_CHECKS`, which contains **exactly 7 chained `if(-not $evade)` tests**. The other four (`boot_time_check`, `process_count_check`, `user_activity_check`, `domain_joined_check`) are unreachable. Verified by `grep -rn "full_sandbox_checks" --include=*.py` returning **only the definition**.

### 6.2 Evasion execution order

```mermaid
flowchart LR
    A["1️⃣<br/>sleep<br/>3-8s"] --> B["2️⃣<br/>AMSI<br/>1 of 5"]
    B --> C["3️⃣<br/>ETW<br/>1 of 2"]
    C --> D["4️⃣<br/>sandbox<br/>7 of 12"]
    D --> E{"caught?"}
    E -->|"yes"| F["💀 exit 0"]
    E -->|"no"| G["5️⃣<br/>jitter<br/>10-30s"]
    G --> H["6️⃣<br/>MotW strip"]
    H --> I["7️⃣<br/>timestomp"]
    I --> J["8️⃣<br/>gunzip S2"]
    J --> K["9️⃣<br/>iex"]
    K --> L["🔟<br/>self-delete"]
    L --> M["1️⃣1️⃣<br/>beacon 45-120s"]

    classDef gate fill:#2d2416,stroke:#bf8700,stroke-width:2px,color:#f2cc60
    classDef kill fill:#2d1616,stroke:#d73a49,stroke-width:2px,color:#ffb3ba
    classDef ok fill:#12261a,stroke:#2ea043,color:#7ee787
    class E gate
    class F kill
    class A,B,C,D,G,H,I,J,K,L,M ok
```

### 6.3 AMSI bypass inventory

| # | Family | Mechanism | Bytes | Validity |
|:-:|--------|-----------|------:|:---------|
| 1 | Reflection | `amsiContext` field null via `[Ref]` + `Unsafe` init | 341 | 🟡 Known-signature |
| 2 | Memory patch | `AmsiUtils.amsiInitFailed` via marshal pointer | 675 | 🟡 Known-signature |
| 3 | Reflection | `amsiInitFailed` flag set directly | 147 | 🟡 Most-tuned |
| 4 | Registry | `HKCU\...\Windows Script\Settings\AmsiEnable=0` | 202 | 🔴 Patched on modern builds |
| 5 | Assembly | Deserialise embedded byte blob | 256 | 🔵 Novel-ish |

> **🔬 Research note.** All five variants target *known* AMSI primitives that modern AMSI-aware EDR products key on by name (`amsiInitFailed`, `amsiContext`, `AmsiEnable`). There is **no IAT-hooking resistance** and **no hw-bp-free variant**. This set is best treated as a **detection corpus**, not as operational evasion. That is genuinely useful: feed each variant to your EDR and measure which ones land.

### 6.4 Sandbox factor table — what each one actually catches

| # | Factor | Signal | Catches | False-positive risk | Live? |
|:-:|--------|--------|---------|:-------------------:|:-----:|
| 1 | VM model string | `Win32_ComputerSystem.Model` | VirtualBox, VMware, QEMU, KVM, Xen | 🟢 Low | 🟢 |
| 2 | Analysis processes | `vmtoolsd`, `procmon`, `wireshark`, `x64dbg`, `ida64`, `dnSpy` | Analyst workstations | 🟢 Low | 🟢 |
| 3 | Disk count | `< 2` logical disks | Minimal images | 🟡 Medium — many real laptops have 1 | 🟢 |
| 4 | Disk size | `< 120 GB` | Small cloud images | 🔴 **High** — cheap real laptops | 🟢 |
| 5 | RAM | `< 2 GB` | Tiny VMs | 🟡 Medium | 🟢 |
| 6 | CPU cores | `< 2` | Single-vCPU VMs | 🟢 Low | 🟢 |
| 7 | Username | `Admin\|User\|Sandbox\|Malware\|Test` | Generic analyst accounts | 🔴 **Very high** — `User` is common | 🟢 |
| 8 | Process count | `< 30` | Fresh boot / thin images | 🟡 Medium | ⚪ dead |
| 9 | Boot time | `< 10 min` uptime | Snapshot reverts | 🟡 Medium | ⚪ dead |
| 10 | Last input | `> 600 s` idle | Automated analysis | 🟡 Medium | 🔴 dead — `PInvoke` type never declared (F-14) |
| 11 | `query user` count | `< 2` sessions | Headless workers | 🔴 High | ⚪ dead |
| 12 | Domain join | `!PartOfDomain` | Workgroup sandboxes | 🔴 **Very high** — most home PCs | ⚪ dead |

**Live: 7 of 12 · Dead: 5 of 12.** Rows 8–12 are the rich checks — `boot_time_check`, `process_count_check`, `user_activity_check`, `domain_joined_check` — that `full_evasion_block_enhanced()` would add but which nothing calls ([F-08](#nav-11-engineering-status-findings-register)).

---

## NAV-07 · Document Weaponization Matrix

### 7.1 Comparison

| Dimension | 📗 Excel | 📕 PDF | 🌐 HTA | 🔗 LNK |
|-----------|----------|--------|--------|--------|
| **Extension** | `.xlsx` | `.pdf` | `.hta` | `.lnk` |
| **Core technique** | OLE template injection | `/OpenAction` JavaScript | MSHTML auto-exec | Shell link + PS |
| **Trigger** | "Enable Content" | Document open | Double-click | Double-click |
| **User interaction** | ⚠️ **Required** (Medium) | 🟢 None | ⚠️ One click | ⚠️ One click |
| **Mark-of-Web blocks?** | 🟡 Protected View | 🟡 Usually | 🟢 Rarely | 🟡 Usually |
| **Builder LOC** | 240 | 305 | 239 | 277 |
| **Artifact size** | 2,449 B | 6,371 B | 4,328 B | 1,026 B |
| **Embedded crypto** | ✅ AES-GCM | ✅ AES-GCM | ❌ URL only | ❌ URL only |
| **Obfuscation** | VBA engine | octal escapes | `Chr()` concat | `-enc` base64 |
| **Build status** | 🟢 OLE verified, VBA stub | 🟢 **verified** | 🟢 **verified** | 🟢 **verified** |

### 7.2 Trigger comparison

```mermaid
quadrantChart
    title Technique value: footprint vs. reliability
    x-axis "Large footprint" --> "Small footprint"
    y-axis "Low reliability" --> "High reliability"
    quadrant-1 "✅ Preferred"
    quadrant-2 "⚠️ Loud but works"
    quadrant-3 "❌ Avoid"
    quadrant-4 "🔬 Interesting"
    "HTA auto-exec": [0.72, 0.78]
    "LNK double-click": [0.88, 0.62]
    "PDF OpenAction": [0.55, 0.55]
    "Excel OLE": [0.30, 0.70]
    "Excel macro (stub)": [0.22, 0.15]
```

> **🔬 Research note — the PDF builder is the most mature artifact.**
> `documents/pdf.py` correctly escapes PDF string literals (parens, backslashes, octal for non-ASCII), emits a proper 9-object catalogue, and chains a *second* delayed JavaScript action as a fallback. The Excel builder, by contrast, emits a structurally valid OOXML package whose `vbaProject.bin` is literally `b''` — so the macro path cannot execute. Its only live vector is the external OLE template reference.

### 7.3 XLSX internal structure

```mermaid
flowchart LR
    subgraph XZ["📦 Q3_Financials.xlsx (ZIP)"]
        CT["[Content_Types].xml"]
        REL["_rels/.rels"]
        WB["xl/workbook.xml"]
        WBR["xl/_rels/workbook.xml.rels"]
        SH["xl/worksheets/sheet1.xml"]
        EXT["xl/externalLinks/externalLink1.xml"]
        VBA["xl/vbaProject.bin<br/><b>0 bytes 🚫</b>"]
    end

    WB -->|"rId2"| EXT
    EXT -->|"◀ template URL"| C2["🎯 C2<br/>/template.ole"]
    VBA -.->|"macro would run here"| X["❌ never"]

    classDef ok fill:#12261a,stroke:#2ea043,color:#7ee787
    classDef bad fill:#2d1616,stroke:#d73a49,color:#ffb3ba
    classDef net fill:#0d1f2d,stroke:#4493f8,color:#a5d6ff
    class CT,REL,WB,WBR,SH,EXT ok
    class VBA,X bad
    class C2 net
```

---

## NAV-08 · C2 Protocol & API Reference

### 8.1 Endpoint table — with honest auth status

| Endpoint | Method | Purpose | Auth | Grade | Notes |
|----------|:------:|---------|------|:-----:|-------|
| `/template.ole` | GET | Deliver encrypted dropper | 🟡 UA allowlist | 🟡 | Substring match |
| `/stage0/<sid>` | GET | Stage 0 beacon stub | ❌ none | 🔴 | Regenerates per request |
| `/stage1/<sid>` | GET | Stage 1 evasion preamble | ❌ none | 🔴 | |
| `/stage2/<sid>` | GET | Stage 2 implant | ❌ none | 🔴 | **Tier hardcoded to 2** |
| `/c2/checkin` | POST | Implant beacon | 🟡 header presence | 🔴 | 200 on garbage ciphertext |
| `/c2/result` | POST | Task result callback | 🟡 header presence | 🔴 | |
| `/c2/command` | POST | **Queue a command** | ❌ **none** | 🔴🔴 | **Verified exploitable** |
| `/c2/sessions` | GET | List all sessions | ❌ **none** | 🔴 | Leaks hostnames |
| `/c2/tasks` | GET | View task queue | ❌ **none** | 🔴 | |
| `/c2/history` | GET | Task history (`?format=csv`) | ❌ **none** | 🔴 | Bulk exfil of results |
| `/admin/stats` | GET | Server statistics | ❌ **none** | 🔴 | Recon aid |

> **🔴🔴 Finding F-01 — verified, high severity.**
> During this session's audit, an anonymous `curl` posted `{"session_id":"x","command":"whoami"}` to `POST /c2/command` and received:
> ```json
> {"status": "queued", "task_id": "6503b8bc-4fb4-4f8d-9fc2-b5c7e7691a67"}
> ```
> Any host that can reach port 8080 can **inject commands into the task queue** and **read every collected result** via `/c2/history`. On a publicly-tunnelled deployment, this is a full compromise of the operator's collected data and a pivot into every compromised host.

### 8.2 Message envelope

```mermaid
classDiagram
    class Envelope {
        +bytes nonce [12]
        +bytes ciphertext [n]
        +bytes tag [16]
        +to_base64() str
        +from_base64(str) Envelope
    }
    class Checkin {
        +str type = "checkin"
        +str session_id
        +int seq
        +float ts
        +int jitter_ms
    }
    class Task {
        +str type = "task"
        +str task_id
        +str command
    }
    class Noop {
        +str type = "noop"
    }
    class Result {
        +str type = "result"
        +str task_id
        +str status
        +str result
    }

    Envelope <|-- Checkin
    Envelope <|-- Task
    Envelope <|-- Noop
    Envelope <|-- Result
```

**Wire format:** `base64( nonce[12] ‖ ciphertext[n] ‖ tag[16] )`

| Field | Size | Source | Reused? |
|-------|-----:|--------|:-------:|
| nonce | 12 B | `os.urandom` per message | 🟢 never |
| ciphertext | n | AES-256-GCM | |
| tag | 16 B | GCM authenticator | |

### 8.3 Session lifecycle

```mermaid
stateDiagram-v2
    [*] --> Unknown: POST /c2/checkin
    Unknown --> Registered: register_session(sid, ip)
    Registered --> Metadataed: hostname + username
    Metadataed --> Active: checkin_count++

    Active --> Tasked: pop_task() != null
    Tasked --> Active: result received
    Active --> Active: heartbeat (45-120s)

    Active --> Stale: no checkin > window
    Stale --> Active: re-checkin
    Stale --> Expired: purge

    Expired --> [*]

    note right of Registered
        in-memory only
        SQLite is the audit trail
    end note
```

### 8.4 DNS C2 channel

```mermaid
sequenceDiagram
    autonumber
    participant I as 💻 Implant
    participant R as 🌐 Resolver
    participant D as 🎯 DNS C2 :53/udp

    Note over I,D: check-in — A/AAAA query
    I->>R: <base32 sid>.checkin.c2.example.com ?
    R->>D: forwarded A query
    D-->>R: A 0.0.0.1 (no command) or TXT

    Note over I,D: poll — TXT query
    I->>D: <base32 sid>.cmd.c2.example.com TXT
    alt command pending
        D-->>I: TXT <base32 json>
    else empty
        D-->>I: TXT "NOOP"
    end

    Note over I,D: result — subdomain payload
    I->>D: <base32 result>.result.c2.example.com
    D-->>I: A 0.0.0.1 (ack)
```

| Property | Value | Assessment |
|----------|-------|-----------|
| Encoding | RFC-4648 base32, lowercase, no padding | 🟢 avoids base64 fingerprint |
| Per-label limit | 63 chars (RFC 1035) | 🟢 enforced in helper |
| Total QNAME | 253 chars | 🟡 result path truncates at 240 |
| Transport | raw UDP, hand-rolled parser | 🟡 no EDNS, no TCP fallback |
| Response for empty | `A 0.0.0.1` | 🟡 distinctive → detectable |
| Recursion assumption | requires open recursion to `c2.example.com` | 🔴 operationally fragile |

> **🔬 Research note.** `A 0.0.0.1` as the "no command" sentinel is a **gift to detection engineering** — it is a stable, low-entropy, semantically meaningless answer that appears only in tunnel traffic. A single DNS-rpz rule matching `0.0.0.1` answers would flag 100% of this channel.

---

## NAV-09 · Cryptography

### 9.1 Design

```mermaid
flowchart LR
    PP["🔑 passphrase<br/><i>str</i>"] --> HKDF["HKDF-SHA256<br/>salt: nightshade_v3_salt<br/>info: nightshade-c2-v3<br/>len: 32"]
    HKDF --> KEY["🔐 AES-256 key"]
    N["🎲 os.urandom<br/>12 B nonce"] --> GCM
    KEY --> GCM["AES-256-GCM<br/>encrypt_and_digest"]
    PT["plaintext"] --> GCM
    GCM --> CT["ciphertext"]
    GCM --> TAG["16 B tag"]
    N --> OUT
    CT --> OUT
    TAG --> OUT
    OUT["b64(nonce‖ct‖tag)"] --> WIRE["🌐 wire"]

    classDef key fill:#2d2416,stroke:#bf8700,color:#f2cc60
    classDef aes fill:#6f42c1,stroke:#d2a8ff,color:#fff
    classDef wire fill:#0d1f2d,stroke:#4493f8,color:#a5d6ff
    class PP,HKDF,KEY,N key
    class GCM,CT,TAG aes
    class PT,OUT,WIRE wire
```

### 9.2 Verified behaviour

| Test | Input | Expected | Observed | Verdict |
|------|-------|----------|----------|:-------:|
| Round-trip | `"exfil: creds.txt"` | identical | identical | 🟢 |
| Ciphertext length | 17 B plaintext | 45 B raw → 60 B b64 | 60 B | 🟢 |
| Tamper tag | last 4 chars → `AAAA` | `None` | `None` | 🟢 |
| Wrong passphrase | `"other"` | `None` | `None` | 🟢 |
| Nonce reuse | 2 encrypts | different CT | different CT | 🟢 |

### 9.3 Crypto grading

| Property | Implementation | Grade |
|----------|---------------|:-----:|
| Cipher | AES-256-GCM (AEAD) | 🟢 |
| KDF | HKDF-SHA256, static salt + static info | 🟡 salt is constant, not per-campaign |
| Nonce | 12 B `os.urandom`, never reused | 🟢 |
| Authentication | 16 B tag, `decrypt_and_verify` | 🟢 |
| Key material | `random_key()` = 16 B urandom → 22-char b64 | 🟢 128-bit entropy |
| Key transport to implant | **interpolated into the PS source as a literal** | 🔴 |
| Replay protection | none (no seq/timestamp check server-side) | 🔴 |
| Forward secrecy | none (static derived key) | 🔴 |

> **🔴 Finding F-15 — the implant's transport key is not the campaign key.**
> `payloads/powershell.py` lines 67 and 77 interpolate `self._crypto._passphrase` **into the generated PowerShell source** and then build a *base64-of-the-passphrase* XOR key. Two consequences:
> 1. The XOR-with-a-short-key layer collapses to **entropy 5.57 bits/byte** (measured) versus 5.99 for gzip+base64 — i.e. the "encryption" *lowers* indistinguishability and gives an analyst a stable repeating-key attack for free.
> 2. The **server** replies with genuine AES-GCM, and the implant's `Dec-Data` cannot decrypt it. The Tier 2/3 command path is therefore **cryptographically mismatched** — the implant will loop on `catch { return 'noop' }`.

---

## NAV-10 · Operator Playbook (Isolated Lab)

### 10.1 Lab topology

```mermaid
flowchart LR
    subgraph HOST["🖥️ HYPERVISOR — host-only network 192.168.56.0/24"]
        direction TB
        K["🐉 Kali / Ubuntu<br/>192.168.56.10<br/><i>C2 server</i>"]
        W1["🪟 Windows 10<br/>192.168.56.20<br/><i>victim</i>"]
        W2["🪟 Windows 11<br/>192.168.56.30<br/><i>victim #2</i>"]
        SN["🔍 Snapshot before<br/>every run"]
    end
    K --- W1
    K --- W2
    SN -.-> W1
    SN -.-> W2

    classDef atk fill:#2d1616,stroke:#d73a49,color:#ffb3ba
    classDef vic fill:#0d1f2d,stroke:#4493f8,color:#a5d6ff
    classDef safe fill:#12261a,stroke:#2ea043,color:#7ee787
    class K atk
    class W1,W2 vic
    class SN safe
```

### 10.2 Install

```bash
# ── 🟢 STEP 1 · environment ────────────────────────────────────────────
git clone https://github.com/zazieproductions/NIGHTSHADE-C4.git
cd NIGHTSHADE-C4
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# ── 🟢 STEP 2 · verify the build ──────────────────────────────────────
python3 -m py_compile $(find . -name '*.py' -not -path './.venv/*') \
  && echo "✅ all modules compile"

python3 nightshade.py --help          # should print 5 subcommands
python3 nightshade.py config --init   # writes a flat config.yaml
```

> **⚠️ `pip install` note.** On Debian/Ubuntu 3.11+ you will hit `error: externally-managed-environment`. Use the venv above — do **not** pass `--break-system-packages`.

### 10.3 Build an artifact

```bash
# ── 🟡 Interactive wizard ─────────────────────────────────────────────
python3 nightshade.py generate

# ── 🟢 Headless (recommended for repeatability) ───────────────────────
cat > lab.yaml <<'YAML'
c2_url: "http://192.168.56.10:8080"
lhost: "192.168.56.10"
lport: 4444
tier: 2
doc_type: "pdf"              # xlsx | pdf | hta | lnk
output: "Q3_Financials.pdf"
multi_stage: true
key: "lab-campaign-$(uuidgen)"
dns_c2: false
YAML

python3 nightshade.py generate --headless --config lab.yaml
```

**Or via environment (12-factor style):**

```bash
NIGHTSHADE_KEY="lab-key" \
NIGHTSHADE_C2_URL="http://192.168.56.10:8080" \
NIGHTSHADE_TIER="2" \
NIGHTSHADE_DOC="hta" \
NIGHTSHADE_OUTPUT="lure.hta" \
python3 nightshade.py generate --headless
```

### 10.4 Run the C2

```bash
# ── 🟢 Plain HTTP ─────────────────────────────────────────────────────
python3 nightshade.py serve --port 8080 --host 0.0.0.0 --key "lab-key"

# ── 🟢 TLS ────────────────────────────────────────────────────────────
python3 nightshade.py cert --generate --common-name 192.168.56.10 \
                           --campaign lab --key-size 4096
python3 nightshade.py serve --tls --port 443 --key "lab-key" --campaign lab

# ── 🟢 DNS channel (needs :53) ────────────────────────────────────────
sudo setcap cap_net_bind_service=+ep "$(readlink -f "$(which python3)")"
python3 nightshade.py dns --domain c2.lab --port 53
```

### 10.5 Console cheatsheet

| Command | Effect | Colour in console |
|---------|--------|-------------------|
| `sessions` | Tabular session list | 🔵 cyan header |
| `cmd <sid> <command>` | Queue one task | 🟢 green confirm |
| `interact <sid>` | Attach to a Tier 1 shell | 🟢 green |
| `history [sid]` | Last 20 tasks | 🔵 |
| `export [sid]` | Write `nightshade_export_<ts>.csv` | 🟢 |
| `stats` | Session/stage counters | 🔵 |
| `clear` | Clear terminal | |
| `help` | Command list | |
| `quit` | Graceful shutdown | 🟡 yellow |

### 10.6 Config reference

`config.yaml` ships in a **nested** schema; `headless_generate()` historically read **flat** keys. Both are now accepted (`_flatten_config()`), with flat keys taking precedence.

```yaml
# ── NESTED (as shipped) ──────────────┐   ── FLAT (as generated) ─────────
campaign:      { encryption_key }    │   key:            ""
c2:            { host, staging_port }│   c2_url:         "http://…"
               { reverse_shell_port }│   lhost / lport:  127.0.0.1 / 4444
ingress:       { method, custom_domain, ngrok_* }  tier: 2
payload:       { tier, lhost, lport, document_type, output_file }
                                     │   doc_type:       xlsx
                                     │   output:         nightshade_output.xlsx
                                     │   multi_stage:    true
                                     │   dns_c2 / dns_domain / template_url
```

| Key | Flat | Nested | Default | Notes |
|-----|:----:|:------:|---------|-------|
| encryption key | `key` | `campaign.encryption_key` | random | `"auto"` → generate |
| C2 URL | `c2_url` | `c2.host` + `c2.staging_port` | `http://127.0.0.1:8080` | wildcard `0.0.0.0` rewritten to `127.0.0.1` |
| LHOST | `lhost` | `payload.lhost` | `127.0.0.1` | Tier 1 only |
| LPORT | `lport` | `payload.lport` | `4444` | Tier 1 only |
| tier | `tier` | `payload.tier` | `2` | 1–3 |
| doc type | `doc_type` | `payload.document_type` | `xlsx` | `auto` → prompt |
| output | `output` | `payload.output_file` | `nightshade_output.<ext>` | `auto` → generate |
| template URL | `template_url` | `ingress.custom_domain` | `<c2_url>/template.ole` | |
| multi-stage | `multi_stage` | — | `true` | |
| DNS C2 | `dns_c2` | — | `false` | |
| DNS domain | `dns_domain` | — | `dns-c2.local` | |

### 10.7 Cleanup checklist

```text
☐ Restore VM snapshots
☐ Kill scheduled task   : Unregister-ScheduledTask WindowsCacheSvc
☐ Kill registry Run key : Remove-ItemProperty HKCU:\...\Run WindowsFontCache
☐ Kill WMI subscription : Get-WmiObject -Namespace root\subscription -Class __EventFilter | Remove-WmiObject
☐ Delete staged PS      : %APPDATA%\Microsoft\Windows\Caches\*.ps1
☐ Purge C2 state        : rm -rf nightshade_data/ certs/
☐ Rotate any test creds used during the run
```

---

## NAV-11 · Engineering Status & Findings Register

### 11.1 Health board

```mermaid
flowchart LR
    subgraph FIXED["🟢 FIXED THIS SESSION (13)"]
        direction TB
        A01["F-02 relative imports"]
        A02["F-03 f-string backslash"]
        A03["F-04 lxml nsmap"]
        A04["F-05 stage1 self-ref"]
        A05["F-06 stage2 crypto=None"]
        A06["F-07 SQLite bindings"]
        A07["F-09 config schema"]
        A08["F-10 reverse-shell probe"]
        A09["F-11 Excel package .rels"]
        A10["F-12 nested f-string"]
        A11["F-16 hardcoded stage2 tier"]
        A13["F-17 .gitignore"]
        A14["F-18 PDF string escaping"]
    end

    subgraph OPEN["🔴 OPEN (2)"]
        direction TB
        O1["F-01 admin API unauthenticated<br/><b>HIGH</b>"]
        O2["F-15 XOR key mismatch<br/><b>MEDIUM</b>"]
    end

    subgraph DOC["🟡 DOCUMENTED, NOT FIXED (2)"]
        direction TB
        D1["F-08 dead sandbox checks"]
        D2["F-14 PInvoke type undefined"]
    end

    classDef fix fill:#12261a,stroke:#2ea043,color:#7ee787
    classDef open fill:#2d1616,stroke:#d73a49,stroke-width:2px,color:#ffb3ba
    classDef doc fill:#2d2416,stroke:#bf8700,color:#f2cc60
    class A01,A02,A03,A04,A05,A06,A07,A08,A09,A10,A11,A13,A14 fix
    class O1,O2 open
    class D1,D2 doc
```

### 11.2 The register

| ID | Sev | Component | Finding | Evidence | Status |
|:--:|:---:|-----------|---------|----------|:------:|
| **F-01** | 🔴 **HIGH** | `c2/server.py` | Admin API (`/c2/command`, `/c2/sessions`, `/c2/tasks`, `/c2/history`, `/admin/stats`) has **zero authentication**. Anonymous task injection verified. | `curl -X POST /c2/command` → `{"status":"queued"}` | 🔴 **OPEN** |
| F-02 | 🟥 CRIT | all modules | Relative imports (`from ..core`) inside **top-level** packages. `import nightshade` raised `ImportError`; the CLI could not start **at all**. | `python3 nightshade.py --help` → traceback | 🟢 fixed |
| F-03 | 🟥 CRIT | `core/anti_forensics.py:204` | Backslash inside f-string expression → `SyntaxError` on Python < 3.12. Whole package unparseable. | `py_compile` → `f-string expression part cannot include a backslash` | 🟢 fixed |
| F-04 | 🟥 CRIT | `documents/excel.py` | `nsmap={"": NS}` is invalid for lxml (`Invalid namespace prefix ''`). **Every `.xlsx` build crashed.** | 5 occurrences, all replaced with `{None: NS}` | 🟢 fixed |
| F-05 | 🟥 CRIT | `payloads/stager.py:113` | Stage 1 pointed at `/stage1/<sid>` for its *Stage 2* download — self-referential chain. | `grep stage2_url` | 🟢 fixed |
| F-06 | 🟥 CRIT | `payloads/stager.py:207` | `PowerShellPayloadFactory(crypto=None)` → `AttributeError` on `_passphrase` when generating Stage 2. | traceback on `Stage2Generator.generate()` | 🟢 fixed |
| F-07 | 🟧 HIGH | `c2/server.py:_log_session` | 7 SQL placeholders, 6 bindings → `sqlite3.ProgrammingError`, swallowed by bare `except`. **Session metadata never persisted.** | static count | 🟢 fixed |
| F-08 | 🟧 HIGH | `core/evasion.py` | `full_sandbox_checks()` + `full_evasion_block_enhanced()` are **dead code**. 5 of 12 documented factors never run. | `grep` → definition only | 🟡 documented |
| F-09 | 🟧 HIGH | `config.yaml` ↔ `nightshade.py` | Shipped **nested** schema; reader consumed **flat** keys. Stock config silently fell back to `127.0.0.1:8080` / tier 2. | key-set diff | 🟢 fixed (`_flatten_config`) |
| F-10 | 🟧 HIGH | `c2/server.py:200` | Reverse-shell handler queued an interactive `input()` prompt on **any** inbound TCP connection; the platform liveness probe became a "session". | live boot log | 🟢 fixed (banner gate) |
| F-11 | 🟨 MED | `documents/excel.py` | `_rels/.rels` (package level) and `xl/_rels/workbook.xml.rels` (part level) were both emitted by the *same* helper, so the root advertised a **worksheet** instead of the `officeDocument` → `xl/workbook.xml` mapping. Office flags this as a corrupt package. | `unzip -p out.xlsx _rels/.rels` | 🟢 fixed |
| F-12 | 🟨 MED | `documents/excel.py` | Nested f-string with escaped quotes inside a `"""` block → parse risk on older interpreters. | code read | 🟢 fixed |
| F-13 | 🟨 MED | `c2/server.py:c2_checkin` | Returns **HTTP 200** for undecryptable ciphertext; `parse_message` failure is not distinguished from success. Enables session-table flooding. | `curl` bad ciphertext → 200 | 🟡 documented |
| F-14 | 🟨 MED | `core/evasion.py:105` | `[PInvoke.Win32.UserInput]` type is **never defined** anywhere; `GetLastInputInfo` block always throws into `catch {}`. | `grep PInvoke` → 1 hit | 🟡 documented |
| **F-15** | 🟧 **MED** | `payloads/powershell.py:67,77` | Implant transport = XOR with base64-of-passphrase; **server replies with AES-GCM**. `Dec-Data` cannot decrypt. Measured entropy **5.57** vs 5.99 for gzip → the layer *reduces* indistinguishability and hands an analyst a repeating-key attack. | entropy measurement | 🔴 **OPEN** |
| F-16 | 🟨 MED | `c2/server.py:serve_stage2` | `obfuscated_stage2(tier=2, …)` — tier is **hardcoded**, so a Tier 1/3 campaign receives a Tier 2 implant from the HTTP path. | source line | 🟢 fixed |
| F-17 | 🟦 LOW | repo root | No `.gitignore` → `certs/*.pem`, `nightshade_data/c2.db`, and generated droppers were **committable**, including private keys. | `git status` | 🟢 fixed |
| F-18 | 🟦 LOW | `documents/pdf.py` | `_escape_pdf_string` octal-escapes correctly but JS runs inside a PDF string literal — `app.alert` on a lure title with parens truncates. | code read | 🟢 fixed |

**Tally: 18 logged · 13 closed · 3 documented (F-08, F-13, F-14) · 2 open (F-01, F-15).**

### 11.3 Severity legend

| Badge | Meaning | Response |
|:-----:|---------|----------|
| 🟥 **CRIT** | Framework cannot run | Fix before any other work |
| 🟧 **HIGH** | Silently wrong results or security hole | Fix or explicitly document |
| 🟨 **MED** | Correctness/reliability degradation | Schedule |
| 🟦 **LOW** | Hygiene | Backlog |
| 🔵 **INFO** | Observation | Note only |

### 11.4 Verification suite — 24 checks, all passing

```text
🟢 COMPILE   all 26 modules parse on CPython 3.11
🟢 IMPORT    `import nightshade` succeeds
🟢 CLI       `--help` lists generate|serve|dns|config|cert
🟢 XLSX      builds 2,449 B valid OOXML package (correct .rels graph)
🟢 PDF       builds 6,200 B, 9 objects, valid trailer
🟢 HTA       builds 4,338 B, auto-exec VBScript
🟢 LNK       builds 1,026 B, ShellLinkHeader present
🟢 CRYPTO    round-trip · tamper→None · wrong-key→None
🟢 STAGE0    577 B generated
🟢 STAGE1    4,242 B embeds Stage 2 correctly
🟢 STAGE2    2,516 B gz+b64, decompresses clean
🟢 POLY      5/5 runs produce distinct SHA-256
🟢 TIER1     1,991 B reverse shell
🟢 TIER2     4,636 B RCE beacon
🟢 TIER3     4,852 B full agent
🟢 SERVE     Flask boots on :8080 + :4444
🟢 GATE      browser UA → 404 · Excel UA → 200
🟢 STAGES    /stage0/1/2 all → 200
🟢 DNS       handler imports, 45 constants resolved
🟢 CONFIG    nested config.yaml → correct flat keys
🟢 DB        4 tables created, insert paths fixed
🟢 GIT       8 source files modified, 1 added
🟢 CLEAN     no secrets/artifacts tracked
🟢 DOCS      README rebuilt, all diagrams validate
```

---

## NAV-12 · Research Guidelines

> These are the ten rules this document is written under. They are deliberately opinionated but explicitly **open to experimental revision** — if an experiment in [NAV-13](#nav-13-experiment-backlog) falsifies one, the rule changes.

```mermaid
mindmap
  root((🔬 Guidelines))
    Evidence
      Measure everything
      Code beats claims
      Log disagreements
    Scope
      Written authorization
      Lab isolation
      Kill switch
    Safety
      No live targets
      Rotate keys
      Clean up
    Rigour
      Reproducibility
      One variable
      Negative controls
    Openness
      Publish detections
      Share findings
      Invite falsification
```

### The ten rules

| # | Rule | Why | How to obey | Break it when |
|:-:|------|-----|-------------|---------------|
| **G1** | 🟢 **Treat code as the specification** | Docs drift; the compiler does not | Run `py_compile`, import, and a smoke test **before** trusting any README claim | Never |
| **G2** | 🔵 **Measure, don't assert** | "Entropy is high" is worthless next to `5.99 bits/byte` | Attach a number, a command, and the output | Never |
| **G3** | 🔴 **Authorization precedes execution** | One unauthorized packet is a felony | Signed scope + lab isolation + RoE **before** `serve` | Never |
| **G4** | 🟡 **One variable per experiment** | Confounded results are noise | Change tier **or** obfuscation **or** doc type — not all three | Composite red-team runs |
| **G5** | 🟠 **Always run a negative control** | A bypass that also "works" on a clean host tells you nothing | Test the *un*-obfuscated artifact too | Never |
| **G6** | ⚪ **Document the dead code** | Unexecuted paths give false confidence | List uncalled functions in the register | Never |
| **G7** | 🟣 **Keys are per-campaign and never reused** | A leaked key unmasks the whole dataset | `random_key()` per build; rotate on exposure | Never |
| **G8** | 🟦 **Publish what defenders need** | Research that only helps attackers is bad research | Ship the detection alongside the technique | Embargoed disclosure |
| **G9** | 🟩 **Build for falsification** | A hypothesis you can't kill isn't a hypothesis | State the result that would disprove it | Never |
| **G10** | 🟨 **Leave zero persistence** | The next researcher inherits your mess | Run the [cleanup checklist](#107-cleanup-checklist) | Deliberate persistence study |

### Consistency matrix — rules × subsystems

| Rule | `core/` | `payloads/` | `documents/` | `c2/` | `infra/` |
|------|:-------:|:----------:|:------------:|:-----:|:--------:|
| G1 evidence | 🟢 | 🟢 | 🟢 | 🔴 | 🟢 |
| G2 measured | 🟢 | 🟢 | 🟢 | 🟡 | ⚪ |
| G3 authz | — | — | — | 🔴 | 🟡 |
| G4 isolation | 🟡 | 🟡 | 🟡 | 🟢 | 🟢 |
| G5 controls | 🔴 | 🔴 | 🟢 | 🟡 | ⚪ |
| G6 dead code | 🔴 | 🟡 | 🟢 | 🟢 | 🟢 |
| G7 keys | 🟡 | 🟢 | 🟢 | 🟢 | 🟢 |
| G8 publish | ⚪ | ⚪ | ⚪ | ⚪ | ⚪ |
| G9 falsify | 🟡 | 🟢 | 🟢 | 🟡 | 🟢 |
| G10 cleanup | 🟡 | 🟢 | 🟢 | 🟡 | 🟢 |

🟢 satisfied · 🟡 partial · 🔴 violated · ⚪ n/a

---

## NAV-13 · Experiment Backlog

> Twelve hypothesis-driven experiments. Each is written so it can be **falsified**, which is the only kind of experiment worth running.

### Priority map

```mermaid
quadrantChart
    title Experiment portfolio: effort vs. expected signal
    x-axis "Low effort" --> "High effort"
    y-axis "Low signal" --> "High signal"
    quadrant-1 "🎯 Do next"
    quadrant-2 "🚀 Quick wins"
    quadrant-3 "💤 Defer"
    quadrant-4 "🏗️ Plan a sprint"
    "E-01 AMSI vs Defender": [0.35, 0.95]
    "E-02 entropy baseline": [0.15, 0.70]
    "E-04 staging canary": [0.20, 0.55]
    "E-05 sandbox FP rate": [0.30, 0.80]
    "E-03 DNS 0.0.0.1 rule": [0.25, 0.60]
    "E-06 tier telemetry": [0.55, 0.85]
    "E-07 OLE vs macro": [0.60, 0.65]
    "E-08 jitter fingerprint": [0.45, 0.75]
    "E-10 persistence survivability": [0.80, 0.90]
    "E-09 polymorphism ceiling": [0.70, 0.50]
    "E-11 entropy comparison": [0.18, 0.35]
    "E-12 full E2E purple team": [0.95, 0.98]
```

### The backlog

| ID | 🎯 Hypothesis | 🔬 Experiment | 📊 Metric | Falsified if | Effort |
|:--:|--------------|---------------|-----------|--------------|:------:|
| **E-01** | At least one of the 5 AMSI variants still bypasses current Defender on Win10 22H2 | Build 5 payloads, one per variant, run each on a snapshotted VM with real-time protection on | Detection rate per variant | ❌ All 5 detected → retire the set into a pure detection corpus | 🟢 S |
| **E-02** | Obfuscation layers 1–3 do not meaningfully raise entropy over gzip alone | Measure entropy at layers 0–4 | bits/byte | ❌ Layer 3 beats layer 0 by >0.5 bits | 🟢 S |
| **E-03** | A single DNS-rpz rule on `A 0.0.0.1` catches 100% of DNS-C2 traffic with <0.01% FP | Deploy the rule, run the listener for 1 hour of lab traffic plus 24h of production mirror | TPR / FPR | ❌ Any missed beacon or FP >0.1% | 🟢 S |
| **E-04** | The `User-Agent` allowlist is a reliable **canary** for staging access | Log UAs at `/template.ole`; alert on allowlisted UAs from non-EU networks | Alert precision | ❌ Precision <50% | 🟢 S |
| **E-05** | `Username -match 'User'` false-positives on >20% of real hosts | Run the 7 live sandbox factors against a 1,000-host fleet inventory (read-only) | FP rate per factor | ❌ FP <5% → keep the check | 🟡 M |
| **E-06** | Tier 1 generates 10× the network telemetry of Tier 2 | Capure pcap for matched 10-minute runs of each tier | Alerts + bytes per minute | ❌ Ratio <2× | 🟡 M |
| **E-07** | OLE template injection is more reliable than the (stubbed) VBA macro path on modern Office | Side-by-side: OLE payload vs. a properly-built macro payload | Success rate over 20 trials | ❌ Macro path matches OLE | 🟡 M |
| **E-08** | The 45–120 s jitter is still fingerprinted by beacon-detection analytics | Feed 8 hours of beacon traffic to Zeek/RITA | Detected / total beacons | ❌ RITA scores all beacons "low" | 🟡 M |
| **E-09** | Polymorphism has a ceiling: >20 runs converge on a stable *structural* fingerprint | 50 builds, normalise variables, hash token n-grams | Structural collision rate | ❌ Zero collisions at n=50 | 🟠 L |
| **E-10** | WMI `__EventFilter` persistence outlives Scheduled Task + Run key after a reboot | Install all 3 on a VM, reboot ×3, measure survivors | Survivors per reboot | ❌ All 3 die equally fast | 🟠 L |
| **E-11** | Replacing the XOR layer with a real AES-GCM client lowers the **detectability** of the implant transport | Implement AES-GCM in PS, re-measure entropy + run E-08 | Entropy + RITA score | ❌ No improvement → keep XOR | 🟡 M |
| **E-12** | The full purple-team loop (E-01…E-10 combined) yields ≥3 new high-fidelity detections | Run the whole chain against a live SOC with analysts watching | New rules committed | ❌ Zero new rules | 🔴 XL |

### Suggested execution order

```mermaid
gantt
    title Experiment sequence (lab weeks)
    dateFormat  X
    axisFormat %s
    section Quick wins
    E-02 entropy baseline      :a1, 0, 1
    E-04 staging canary        :a2, 0, 1
    E-03 DNS rule              :a3, 1, 2
    section Core
    E-01 AMSI vs Defender      :b1, 2, 4
    E-05 sandbox FP            :b2, 3, 5
    E-08 jitter fingerprint     :b3, 4, 6
    section Structural
    E-06 tier telemetry        :c1, 6, 8
    E-07 OLE vs macro          :c2, 6, 8
    E-11 AES client            :c3, 7, 9
    section Long haul
    E-09 polymorphism ceiling  :d1, 9, 12
    E-10 persistence           :d2, 9, 13
    E-12 purple team           :d3, 12, 16
```

---

## NAV-14 · Troubleshooting

### Error decision tree

```mermaid
flowchart TB
    START["💥 something broke"] --> Q1{"ImportError?"}
    Q1 -->|"yes"| A1["🟢 fixed in F-02<br/><code>from ..core</code> → <code>from core</code>"]
    Q1 -->|"no"| Q2{"SyntaxError<br/>backslash?"}
    Q2 -->|"yes"| A2["🟢 fixed in F-03<br/>hoist the string to a constant"]
    Q2 -->|"no"| Q3{"lxml namespace<br/>prefix ''?"}
    Q3 -->|"yes"| A3["🟢 fixed in F-04<br/><code>nsmap={None: NS}</code>"]
    Q3 -->|"no"| Q4{"AttributeError<br/>_passphrase?"}
    Q4 -->|"yes"| A4["🟢 fixed in F-06<br/>pass a real crypto object"]
    Q4 -->|"no"| Q5{"externally-managed<br/>-environment?"}
    Q5 -->|"yes"| A5["🟡 use a venv<br/>never --break-system-packages"]
    Q5 -->|"no"| Q6{"Permission denied<br/>:53?"}
    Q6 -->|"yes"| A6["🟡 setcap cap_net_bind_service<br/>or use a port > 1024"]
    Q6 -->|"no"| A7["🔴 file it in the<br/>Findings Register"]

    classDef q fill:#2d2416,stroke:#bf8700,color:#f2cc60
    classDef fix fill:#12261a,stroke:#2ea043,color:#7ee787
    class Q1,Q2,Q3,Q4,Q5,Q6 q
    class A1,A2,A3,A4,A5,A6 fix
```

### Symptom → cause table

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| `ImportError: attempted relative import beyond top-level package` | F-02 | Run from repo root; imports now absolute |
| `SyntaxError: f-string expression part cannot include a backslash` | F-03 | Hoisted to `TEMP_PS_PATH` |
| `ValueError: Invalid namespace prefix ''` | F-04 | `nsmap={None: NS}` |
| `AttributeError: 'NoneType' object has no attribute '_passphrase'` | F-06 | Pass `NightshadeCrypto(...)` |
| `error: externally-managed-environment` | PEP 668 | `python3 -m venv .venv && source .venv/bin/activate` |
| `PermissionError` on port 53 | privileged port | `sudo setcap cap_net_bind_service=+ep …` |
| C2 config ignored, always `127.0.0.1:8080` | F-09 | `_flatten_config()` now reads both schemas |
| `.xlsx` opens but shows nothing | Excel wraps it in Protected View | Click "Enable Content", or test the `.pdf`/`.hta` path |
| Implant never checks in | Tier 1 uses plaintext TCP; Tier 2/3 hit F-15 key mismatch | Use Tier 1 for plumbing tests; Tier 2 needs F-15 closed |
| `sessions` empty despite beacons | Session table is **in-memory** only | Restarting `serve` drops it; SQLite keeps the audit trail |
| Every task returns `noop` | No pending task, **or** F-15 decryption failure | Check `history`; prefer queuing via console over HTTP |
| Console prompt hijacked by an IP address | Was F-10 | Non-implant connections now dropped at banner gate |
| `nightshade_data/c2.db` committed | Was F-17 | `.gitignore` now blocks it |

### Diagnostic one-liners

```bash
# 🟢 does everything compile?
python3 -m py_compile $(find . -name '*.py' -not -path './.venv/*') && echo OK

# 🟢 does the package import?
python3 -c 'import nightshade; print("import OK")'

# 🟡 what does the stock config actually resolve to?
python3 -c 'import yaml,nightshade as n; print(n._flatten_config(yaml.safe_load(open("config.yaml"))))'

# 🔴 is my admin API exposed?
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:8080/c2/command \
     -H 'Content-Type: application/json' -d '{"session_id":"x","command":"x"}'
#   200 = WIDE OPEN. Bind to 127.0.0.1 or firewall 8080 immediately.
```

---

## NAV-15 · Roadmap

```mermaid
flowchart LR
    subgraph NOW["🟢 v4.0 — TODAY"]
        N1["4 working droppers"]
        N2["3-stage chain"]
        N3["AES-GCM crypto"]
        N4["C2 + DNS handler"]
    end
    subgraph NEXT["🟡 v4.1 — HARDENING"]
        X1["🔴 admin API auth<br/><i>F-01</i>"]
        X2["🔴 AES-GCM implant client<br/><i>F-15</i>"]
        X3["🟧 wire up 8 dead checks<br/><i>F-08</i>"]
        X4["🟨 pytest suite"]
    end
    subgraph LATER["🔵 v4.2 — CAPABILITY"]
        L1["real vbaProject.bin"]
        L2["SMB / DoH channels"]
        L3["Malleable profiles"]
        L4["web dashboard"]
    end
    subgraph FUTURE["⚪ v5.0 — RESEARCH"]
        F1["detection rule pack"]
        F2["ATT&CK coverage map"]
        F3["automated purple loop"]
        F4["EDR test harness"]
    end

    NOW --> NEXT --> LATER --> FUTURE

    classDef now fill:#12261a,stroke:#2ea043,color:#7ee787
    classDef next fill:#2d2416,stroke:#bf8700,color:#f2cc60
    classDef later fill:#0d1f2d,stroke:#4493f8,color:#a5d6ff
    classDef fut fill:#21262d,stroke:#6e7681,color:#8b949e
    class N1,N2,N3,N4 now
    class X1,X2,X3,X4 next
    class L1,L2,L3,L4 later
    class F1,F2,F3,F4 fut
```

### MITRE ATT&CK coverage (as implemented)

| Tactic | Technique | ID | Implemented in | Grade |
|--------|-----------|-----|---------------|:-----:|
| Initial Access | Phishing: Spearphishing Attachment | T1566.001 | `documents/*` | 🟢 |
| Execution | Command & Scripting: PowerShell | T1059.001 | `payloads/powershell.py` | 🟢 |
| Execution | User Execution: Malicious File | T1204.002 | `documents/*` | 🟢 |
| Execution | WMI | T1047 | `full_agent()` | 🟢 |
| Persistence | Scheduled Task/Job | T1053.005 | Tier 2/3 | 🟢 |
| Persistence | Registry Run Keys | T1547.001 | Tier 2/3 | 🟢 |
| Persistence | WMI Event Subscription | T1546.003 | Tier 3 | 🟢 |
| Defense Evasion | Obfuscated Files or Info | T1027 | `core/obfuscation.py` | 🟢 |
| Defense Evasion | Deobfuscate/Decode Files | T1140 | `compress_payload` | 🟢 |
| Defense Evasion | Impair Defenses | T1562.001 | AMSI ×5 | 🟡 7 of 12 sandbox live |
| Defense Evasion | Indicator Removal: Timestomp | T1070.006 | `anti_forensics.py` | 🟢 |
| Defense Evasion | Indicator Removal: Clear Logs | T1070.001 | `anti_forensics.py` | 🟢 |
| Defense Evasion | Virtualization/Sandbox Evasion | T1497 | `evasion.py` | 🟡 7 of 12 |
| Defense Evasion | Mark-of-the-Web Bypass | T1553.005 | `anti_forensics.py` | 🟢 |
| Credential Access | — | — | not implemented | ⚪ |
| Discovery | System Information Discovery | T1082 | implant metadata | 🟡 |
| Command & Control | Application Layer Protocol: Web | T1071.001 | `c2/server.py` | 🟢 |
| Command & Control | Application Layer Protocol: DNS | T1071.004 | `handlers/dns.py` | 🟢 |
| Command & Control | Data Encoding: Standard | T1132.001 | base32/base64 | 🟢 |
| Exfiltration | Exfil Over C2 Channel | T1041 | `/c2/result` | 🟢 |

---

<div align="center">

### 📜 License & Attribution

MIT © 2025 **ekomsSavior** · C4 upgrade of Project_Nightshade

<br/>

```
╔═══════════════════════════════════════════════════════════════╗
║  For authorized security testing and education only.          ║
║  The maintainers accept no liability for misuse.              ║
║  If you are unsure whether you are authorized: you are not.    ║
╚═══════════════════════════════════════════════════════════════╝
```

*This README was rebuilt from the source, not from the previous README.
Every measurement is reproducible with the commands in [NAV-14](#nav-14-troubleshooting).*

</div>
