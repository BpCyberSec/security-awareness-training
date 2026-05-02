# Lab 16: Security Awareness Training Module

A fully interactive, self-contained HTML security awareness training module covering phishing recognition, password hygiene, and AI-specific risks for non-technical employees. Includes a 10-question quiz with instant feedback, scoring, and a certificate of completion for scores of 70% or higher.

## Problem This Solves

GRC and compliance roles own security awareness programs. Building training content demonstrates you can create and deliver the programs, not just enforce the policies. This module is a complete, deployable training asset -- ready to share with a hiring manager or drop directly into an employee training portal without any backend infrastructure.

## Features

- 3 training modules: Phishing Recognition, Password Hygiene, AI-Specific Risks
- Interactive progress bar showing completion percentage
- Module navigation with completion tracking
- Module 1 (Phishing): Red flags, side-by-side phishing vs legitimate email examples, AI-generated phishing section
- Module 2 (Passwords): Password strength comparison table (cracking time estimates), MFA methods ranked by security, NIST SP 800-63B guidance
- Module 3 (AI Risks): What data is safe for AI tools, deepfake voice attacks, how attackers use AI against employees
- 10-question quiz with: instant right/wrong feedback, explanation for each answer, score display
- Certificate of completion generated on-screen for passing scores (70%+)
- Zero dependencies -- single HTML file, works offline

## Screenshot of Actual Output

![Security Awareness Training Module](screenshots/1.png)

## Usage

```bash
open security_awareness_training.html
```

No installation, no server, no dependencies. Open directly in any browser.

## Training Content Summary

| Module | Topics Covered |
|---|---|
| 1: Phishing Recognition | 7 red flags, real vs fake email examples, AI-generated phishing, the verification rule |
| 2: Password Hygiene | Passphrase strength, password manager, MFA types ranked, MFA fatigue attacks |
| 3: AI-Specific Risks | Data safe for AI tools, deepfake voice/video attacks, AI-powered phishing |
| Quiz | 10 questions, instant feedback, 70% pass threshold, certificate of completion |

## Compliance Alignment

This training module supports compliance with:
- NIST CSF PR.AT-1 (Awareness and Training)
- SOC 2 CC1.4 (Security Awareness)
- ISO 27001 6.3 (Awareness)
- HIPAA 164.308(a)(5) (Security Awareness Training)
