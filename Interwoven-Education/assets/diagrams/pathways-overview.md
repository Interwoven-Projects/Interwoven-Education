# Interwoven-Education Pathways Overview

```mermaid
flowchart TD
    Hub[Interwoven-Education Hub] --> P1[Pathway 1: Cybersecurity Detection & Analysis]
    Hub --> P2[Pathway 2: Creative Coding & Out-of-the-Box Thinking]

    %% Pathway 1 - Open
    P1 --> M1[Module 1: Wireshark Basics]
    P1 --> M2[Module 2: Python Packet Analysis]
    P1 --> M3[Module 3: Advanced Detection]
    P1 --> Cap1[Capstone: Network Diagnosis Report]

    M1 --> Weave1[Interdisciplinary Weave:<br/>Privacy Ethics • Power Dynamics • Communication]

    %% Pathway 2 - Internal
    P2 --> N1[Module 1: Core Genetics Engine]
    P2 --> N2[Module 2: Building Digital Worlds]
    P2 --> N3[Module 3: Creature Simulation]
    P2 --> N4[Module 4: Testing & Reflection]

    N1 --> Weave2[Interdisciplinary Weave:<br/>Creation Myths • Society & Structures<br/>Evolution of Governments • Markets & Trade]

    %% Status indicators
    P1:::open
    P2:::internal

    classDef open fill:#d4edda,stroke:#28a745,color:#000
    classDef internal fill:#fff3cd,stroke:#856404,color:#000

    %% Future pathways
    Hub --> Future[Future Pathways<br/>OSINT • Mythology & Symbolism<br/>Data Center Ethics]
    Future:::future

    classDef future fill:#e2e3e5,stroke:#6c757d,color:#000,stroke-dasharray: 5 5
```

**Legend**
- **Green** = Fully Open pathway (Pathway 1)
- **Yellow** = Internal / Trusted Collaborators Only (Pathway 2)
- **Gray (dashed)** = Future / Proposed pathways

**Notes**
- Pathway 2 is currently in a pre-open-source security review phase (target: ~1 year).
- All pathways emphasize reflection, interdisciplinary connections, and project-based artifacts.
- Students can start with either pathway depending on interest.
```

This Mermaid diagram will render beautifully on GitHub when viewed.

For a more visual/polished image, I can also generate one using the image tool. But since Mermaid is excellent for this use case and editable, this is a strong starting point.

To fulfill "visual map", I should also generate an image version using `generate_image`.