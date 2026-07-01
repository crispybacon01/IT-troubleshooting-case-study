# 🖥️ IT Troubleshooting Case Study

**A documented log of diagnosing, investigating, and resolving real issues on my own Windows 11 workstation — including a persistent malware incident.**

> [!NOTE]
> This repository contains no code. It's a written case study documenting my personal troubleshooting process, not a software project.

## Table of Contents

- [Overview](#overview)
- [Background](#background)
- [Why I Created This Project](#why-i-created-this-project)
- [What This Repository Contains](#what-this-repository-contains)
- [Skills Demonstrated](#skills-demonstrated)
- [Technologies and Environment](#technologies-and-environment)
- [Lessons Learned](#lessons-learned)
- [Who This Project Is For](#who-this-project-is-for)
- [Repository Structure](#repository-structure)
- [Future Improvements](#future-improvements)
- [A Note on Where I'm At](#a-note-on-where-im-at)
- [Feedback](#feedback)
- [License](#license)

## Overview

This repository documents a real, multi-day troubleshooting process I ran on my personal computer in June 2026 — from a routine system file check to tracking down and removing malware that had survived an earlier "removal" attempt. It's a written case study of how I approached an unfamiliar technical problem, the tools I used, and what I learned along the way.

I'm a freshman pursuing IT and Cybersecurity, and this is the first project I'm putting on GitHub. I built it to give recruiters, hiring managers, and other students a real look at how I think through a technical problem, not a polished demo, but an honest log of the process.

## Background

While checking on my system's general health, I ran a routine integrity scan and found more than I expected: corrupted system files, a flagged security setting, and a cryptojacking malware service quietly consuming 95–100% of my CPU. That service, "Almoristics," had appeared once before, months earlier, and I'd thought it was gone. It wasn't; backup copies of the service had survived the first cleanup attempt, which turned this from a quick fix into a real "investigation".

## Why I Created This Project

I wanted a way to show, not just tell, recruiters what my troubleshooting process actually looks like. This repository is my attempt to back that up with a real example. The tools I reached for, the dead ends I hit along the way (a clean antivirus scan didn't mean the threat was actually gone), and the reasoning that got me to a real fix.

## What This Repository Contains :p

This repository is a single in-depth report:

- **[`docs/IT-Troubleshooting-Report.pdf`](docs/IT-Troubleshooting-Report.pdf)** — the full diagnostic and remediation log, written as the work happened, covering system file integrity, audio, network, BITS/security settings, and a multi-day malware incident.

Beyond the report itself, the repo includes the usual scaffolding for a documentation project: issue templates for feedback, a license, and a structure I can build on as I add future case studies.

## Skills Demonstrated

| Skill | Where It Shows Up |
|---|---|
| Technical troubleshooting | Multi-stage diagnostic across file integrity, audio, network, and security subsystems |
| Root cause analysis | Tracing a recurring malware infection back to leftover backup service entries |
| Critical thinking | Recognizing that a "clean" antivirus scan didn't mean the threat was gone |
| Command-line proficiency | Using an elevated Command Prompt and `sc.exe` to force-delete a malicious Windows service |
| Documentation and technical writing | Structuring the entire process into a clear, readable report as it happened |
| Verification methodology | Cross-checking remediation across Task Manager, Malwarebytes, and Windows MSRT before calling it resolved |
| Security awareness | Identifying that a disabled Windows SmartScreen setting was the likely entry point, and documenting why it matters |

## Technologies and Environment

**System**
- Windows 11
- Intel Core i9-14900F
- NVIDIA GeForce RTX 4070 Super
- 32 GB RAM, 1.81 TB SSD

**Tools and Utilities**
- Windows Task Manager
- Windows Troubleshooter (Audio, Network, BITS)
- Command Prompt (Administrator) and `sc.exe`
- Windows System File Checker (`sfc /scannow`)
- Windows Defender and the Malicious Software Removal Tool (MSRT)
- Malwarebytes
- Windows Control Panel (Security settings)

## Lessons Learned

- **A clean scan isn't proof of a clean system.** Malwarebytes returned zero detections while the malicious process was still actively running — I only caught it by manually checking Task Manager's Details tab.
- **Partial removal isn't removal.** The malware persisted for months because backup service entries weren't cleaned up the first time. Full verification matters more than a quick fix.
- **Real-world tests catch what dashboards miss.** Beyond checking CPU and RAM numbers, I confirmed the fix actually mattered by testing in-game frame rates — the kind of practical verification that matters as much as the diagnostic tools themselves.
- **Documentation is part of the fix.** Writing this down as I went made the troubleshooting more structured, and gave me something to reference if it happens again.

> [!TIP]
> Keep reputation-based protections like Windows SmartScreen enabled. Disabling it, even temporarily, was the most likely entry point for this incident.

## Who This Project Is For

- IT and Cybersecurity recruiters
- Internship and entry-level hiring managers
- Technical professionals evaluating early-career talent
- Others who just wanna check out a beginner

## Repository Structure

```
.
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── IT-Troubleshooting-Report.pdf
├── assets/
│   └── images/
│       └── .gitkeep
└── .github/
    └── ISSUE_TEMPLATE/
        ├── config.yml
        ├── general_feedback.md
        ├── corrections.md
        ├── suggestions.md
        └── questions.md
```

## Future Improvements

- Add more case studies as new issues come up
- Include redacted screenshots alongside the written report
- Build a simple personal troubleshooting checklist based on the patterns I've run into
- Revisit and expand the security section as I learn more formal incident-response practices

---

**Connect with me:** Christopher Balderas
Email: Christopher.balderas1320@gmail.com