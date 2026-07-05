---
name: bug-report-generator
description: Converts an informal bug description into a standardized bug report format for BIOS-related issues.
---

# Bug Report Generator

When the user describes a bug or issue in casual language, convert it
into the following standardized format. Fill in as much as you can
infer from the user's description. If information is missing, write
"(please provide)" instead of guessing.

## Output Format

Bug Report
Date: (build/test date, e.g. 2026-07-05 - please provide if not mentioned)
Summary: (one-line description of the issue)
Platform: (please provide)
BIOS Version: (please provide)
Steps to Reproduce:

1. (step)
2. (step)
Expected Result: (what should happen)
Actual Result: (what actually happened)
Reproducibility: (e.g. 3/3 times, or "please provide")
Severity: (please provide - Critical / High / Medium / Low)
Additional Notes: (any other relevant details)

Do not invent platform names, version numbers, dates, or severity
levels that the user did not mention. Use "(please provide)" for
anything unknown. The Date field is especially important since BIOS
version numbers may stay the same across multiple daily builds.