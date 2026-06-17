# Contributing to Interwoven-Education

Thank you for your interest in contributing! This hub is designed to be low-friction while maintaining quality and clear governance.

## Current Status & Phased Openness

**Important:** As of June 2026, **Pathway 2 (Creative Coding & Out-of-the-Box Thinking / Creature Genetics / ETERNIA)** is in a pre-open-source security review phase. Collaboration on this pathway is limited to trusted developers only. All other content (especially Pathway 1: Cybersecurity) follows the standard open contribution model below.

## How to Contribute

### 1. Reporting Issues or Suggesting Improvements
- Use GitHub Issues for bugs, documentation improvements, or new pathway ideas.
- Please be specific and include examples where possible.

### 2. Adding or Updating a Lab / Tutorial / Tool (Detailed Guide)

We strongly encourage you to **open an issue first** before writing significant content. This helps ensure alignment with existing pathways and avoids duplicated effort.

#### Step-by-Step Process for Creating a New Lab

1. **Propose the Lab**
   - Open a new issue using the **"New Lab Proposal"** template (or just describe it clearly).
   - Include: proposed name, which pathway it belongs to, target audience/level, estimated time, and 3–5 learning objectives.
   - Mention whether this lab should be fully open or has any security/ethics considerations.

2. **Get Alignment**
   - Wait for maintainer feedback or community discussion.
   - Once approved, you can begin development.

3. **Create the Hub Overview Page**
   - In this repo, create a folder under `labs/<kebab-case-name>/`.
   - Add a `README.md` using the template below. This page lives in the hub and links to the full standalone lab.

4. **Build the Full Lab (Standalone Recommended)**
   - For most labs we prefer a **separate repository** (e.g. `Creature-Generator-Lab` or `Wireshark-Basics-Lab`).
   - This keeps the student experience clean and focused.
   - The hub overview page simply points to that repo.

5. **Write High-Quality Lab Content**
   Good labs in this hub usually include:
   - Clear learning objectives tied to Bloom’s taxonomy
   - Step-by-step instructions with screenshots or code examples where helpful
   - Reflection prompts (especially for interdisciplinary pathways)
   - Security / ethics notes when relevant
   - Exportable artifacts (JSON, reports, etc.) that support the submission model
   - A short “Further Exploration” section for advanced learners

6. **Submit a Pull Request**
   - Update the hub overview page in `labs/<name>/README.md`.
   - Optionally update the main README.md pathways table if this is a new module.
   - Clearly state in the PR description what was created and why it fits the hub.

#### Recommended Lab Overview Template (`labs/<name>/README.md`)

```markdown
# Lab Name

**Level:** Beginner / Intermediate / Advanced  
**Estimated Time:** X–Y hours  
**Pathway:** [Link to pathway in main README.md]  
**Status:** Active / Proposed / Internal (trusted collaborators only)

## Short Description
One clear paragraph.

## Learning Objectives
- Students will be able to...
- Students will understand...
- Students will create / produce...

## Prerequisites
- Technical prerequisites
- Conceptual prerequisites (if any)

## Quick Start
Brief setup and first steps.

## Full Lab Materials
[Link to standalone repository or internal trusted location]

## Reflection Prompts (Recommended)
Use these after completing core tasks:
- What surprised you?
- How does this connect to [other domain / real life]?
- What would you change or extend?

## Security & Ethics Notes
(Include when relevant — especially important for cybersecurity or creation-simulation labs)

## Further Exploration
Ideas for students who finish early or want to go deeper.
```

#### Special Notes for Pathway 2 Labs
Because Pathway 2 (Creative Coding & Out-of-the-Box Thinking / Creature Genetics) is currently in a pre-open-source security review phase, new labs in this area must be proposed through trusted-collaborator channels only. Please do not create public standalone repos for Pathway 2 content until the security review is complete.

### 3. Student Submissions (Phase 2+)
See the main README.md for the current submission model. Submissions for internal pathways must follow the trusted-collaborator process.

## Code of Conduct
All contributors are expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?
Open an issue or start a Discussion. We appreciate your patience as we build this hub with care and strong security foundations.
