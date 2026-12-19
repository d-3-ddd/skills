---
name: sniff-dep
description: Run a security and compliance check on a tool before adopting it. Investigates whether, for whatever the reasons,  personal or environment data is sent externally, stored, or used, whether commercial use is permitted, and any other cautions, then gives an overall verdict. Use when considering adopting or installing a third-party tool, service, library, or plugin.
disable-model-invocation: true
---

{tool}

I'm considering using this tool.
Please run a security and compliance check on it.
Specifically, investigate the following, then present each item.

- Overall verdict: {Don't worry about it / Steer clear}
- For whatever the reasons, is the user's personal data or the usage environment's data sent externally, stored, or used?: {yes / no}
- Is commercial use permitted?: {Yes / No / Conditional}
- Any other points to watch out for when using it
