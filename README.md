# Override

`Override` is a full write-up repository for the OverRide wargame (binary exploitation / reverse engineering track).  
It documents a complete progression from `level00` to `level09`, with per-level artifacts and practical walkthroughs.

## Goals

- Build a clear, reproducible learning path across all OverRide levels.
- Keep each level self-contained (`source`, `walkthrough`, `flag`, optional `ressources/`).
- Preserve both reasoning and command history used during analysis.

## Repository Layout

```text
.
├── README.md
├── level00/
│   ├── flag
│   ├── source
│   ├── walkthrough
│   └── ressources/
├── level01/
│   ├── flag
│   ├── source
│   └── walkthrough
├── level02/
│   ├── flag
│   ├── source
│   ├── walkthrough
│   └── ressources/
├── ...
└── level09/
	├── flag
	├── source
	├── walkthrough
	└── ressources/
```

## What Each Level Contains

- `source`: Reconstructed or explained source logic.
- `walkthrough`: Main exploitation narrative and final path.
- `flag`: Result or credential obtained for next level.
- `ressources/` (when present): supporting notes (`commands.md`, `step-by-step.md`, `definitions.md`, diagrams).

## Reverse Engineering Overview

```text
https://ctf101.org/reverse-engineering/overview/
```

## binary exploitation overview

```text
https://ctf101.org/binary-exploitation/overview/
```

## Level Overview (Global)

| Level | Main Focus (High-level) |
|------:|--------------------------|
| `level00` | Basic reverse engineering / hardcoded check |
| `level01` | Stack memory behavior and control-flow abuse |
| `level02` | Format string analysis and memory disclosure |
| `level03` | Logic reversal and arithmetic/xor path control |
| `level04` | `fork`/`ptrace` constraints and ret2libc strategy |
| `level05` | GOT/format-string oriented redirection |
| `level06` | Anti-debug bypass and serial reconstruction |
| `level07` | Out-of-bounds indexed memory write/read abuse |
| `level08` | File operation abuse via symlink in SUID context |
| `level09` | Structured buffer corruption and control-flow hijack |

## How to Use This Repository

1. Start at `level00` and go sequentially.
2. Read `walkthrough` first to understand exploit logic.
3. Use `ressources/commands.md` to reproduce debugger steps.
4. Compare behavior with `source` notes.
5. Validate progression using `flag` for the next level.

## Suggested Workflow Per Level

```text
recon (checksec/strings/functions)
→ disassembly + stack/register mapping
→ vulnerability identification
→ offset/address calculations
→ payload construction and validation
→ privilege transition / next-level credential retrieval
```

## Notes on Documentation Style

- The write-ups keep practical terminal/GDB traces.
- Some files intentionally preserve raw working notes.
- `ressources/` is optional because not every level needed extra material.

## Prerequisites (Typical)

The walkthroughs commonly rely on tools such as:

- `gdb`
- `objdump` / `readelf`
- shell scripting (`bash`/`zsh`)
- lightweight Python one-liners for payload building

Depending on your environment, exact addresses and offsets may differ.

## Scope and Ethics

This repository is for CTF/wargame education and defensive understanding only.  
Use these techniques only in authorized environments.

