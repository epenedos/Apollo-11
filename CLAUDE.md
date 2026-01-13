# CLAUDE.md - AI Assistant Guide for Apollo-11 Repository

## Repository Overview

This repository contains the **original Apollo 11 Guidance Computer (AGC) source code** - the software that guided humanity's first moon landing on July 20, 1969. This is a **historical preservation project**, not an active development codebase.

The source code was digitized from original hardcopy documents by the [Virtual AGC](http://www.ibiblio.org/apollo/) project and [MIT Museum](http://web.mit.edu/museum/), with transcription led by Ron Burkey.

**Copyright**: Public domain

## Directory Structure

```
Apollo-11/
├── Comanche055/     # Command Module (CM) AGC software - "Colossus 2A"
│   ├── MAIN.s       # Main include file (build manifest)
│   └── *.s          # 85 assembly source files (~65,600 lines)
├── Luminary099/     # Lunar Module (LM) AGC software
│   ├── MAIN.s       # Main include file (build manifest)
│   └── *.s          # 41 assembly source files (~21,350 lines)
├── README.md        # Project documentation
└── CLAUDE.md        # This file
```

### Key Modules

**Comanche055 (Command Module)** - Organized into sections:
- **COMERASE**: Memory/erasable assignments
- **COMAID**: I/O, interrupts, display interface ("Pinball")
- **COMEKISS**: Navigation, tracking, orbital programs
- **TROUBLE**: Mission programs (P11, P20-P25, P30-P67)
- **TVCDAPS**: Thrust Vector Control, Digital Autopilot
- **CHIEFTAN**: Core systems (interpreter, executive, integration)

**Luminary099 (Lunar Module)** - Key functionality:
- Lunar landing guidance equations
- Descent and ascent programs
- Attitude control and autopilot
- Radar and sensor integration

## File Format and Conventions

### File Extension
- All source files use `.s` extension (for syntax highlighting)
- Originally `.agc` (Apollo Guidance Computer format)
- Build references still use `.agc` in include directives

### File Header Format
Every source file contains a standard header:
```
# Copyright:    Public domain.
# Filename:     ORIGINAL_NAME.agc
# Purpose:      [Description of module]
# Assembler:    yaYUL
# Contact:      Ron Burkey <info@sandroid.org>.
# Website:      www.ibiblio.org/apollo
# Mod history:  [Transcription and correction history]
```

### Code Conventions

**Language**: AGC Assembly (16-bit word machine)

**Memory Banking**:
```
BANK    36              # Select memory bank
SETLOC  P40S            # Set location counter
BANK                    # Reset to current bank
EBANK=  WHICH           # Set erasable bank
```

**Labels**: UPPERCASE with underscores (e.g., `BURN_BABY_BURN`, `LUNAR_LANDING`)

**Comments**: Use `#` prefix with extensive inline documentation

**Page References**: Comments include original page numbers (e.g., `# Page 731`)

**Program Organization**:
- P-programs (P11, P12, P20-P25, etc.) handle specific mission phases
- Subroutines use TC (Transfer Control) for calls
- Bank-switching via BANKCALL, CADR instructions

## Build System

**Assembler**: yaYUL (modern replacement for original YUL/GAP assemblers)

**Build Structure**: Monolithic assembly via file inclusion
- `MAIN.s` includes all other files using `$filename.agc` syntax
- No linker - original builds were literally combined punch-card decks

**To assemble** (requires Virtual AGC toolchain):
```bash
yaYUL Comanche055/MAIN.s
yaYUL Luminary099/MAIN.s
```

## Important Guidelines for AI Assistants

### This is Historical Code - Handle with Care

1. **Do NOT refactor or modernize** - This code documents exactly what flew on Apollo 11
2. **Do NOT add features** - The mission is complete
3. **Do NOT change functionality** - Every byte matters for historical accuracy

### Acceptable Contributions

The ONLY acceptable changes are **corrections to transcription errors**:
- Fixing typos that differ from [original Luminary 099 scans](http://www.ibiblio.org/apollo/ScansForConversion/Luminary099/)
- Fixing typos that differ from [original Comanche 055 scans](http://www.ibiblio.org/apollo/ScansForConversion/Comanche055/)

### When Reviewing Code

If asked to review or explain:
- Reference the original scans for verification
- Note page numbers in comments (e.g., `# Page 731`)
- Explain the historical context and hardware constraints
- The AGC had only 36KB ROM and 2KB RAM

### Responding to Questions

When users ask about this code:
- Explain it's historical AGC assembly language
- Note the 1969 hardware constraints (16-bit, 2KB RAM, 36KB ROM)
- Reference Margaret Hamilton as Colossus Programming Leader
- Mention it was assembled April 1, 1969 (see header dates)

## Notable Files

| File | Purpose |
|------|---------|
| `BURN_BABY_BURN--MASTER_IGNITION_ROUTINE.s` | Engine ignition sequencing |
| `LUNAR_LANDING_GUIDANCE_EQUATIONS.s` | Moon landing calculations |
| `PINBALL_GAME_BUTTONS_AND_LIGHTS.s` | Display/UI interface |
| `INTERPRETER.s` | AGC bytecode interpreter |
| `EXECUTIVE.s` | Task scheduling system |
| `THE_LUNAR_LANDING.s` | Landing sequence control |

## Historical Context

- **Date**: Assembled April 1, 1969
- **Mission**: Apollo 11 (first lunar landing, July 20, 1969)
- **Leadership**: Margaret H. Hamilton, Colossus Programming Leader
- **Organization**: MIT Instrumentation Laboratory for NASA
- **Contract**: NAS 9-4065

## Resources

- **Virtual AGC Project**: http://www.ibiblio.org/apollo/
- **Original Scans**: Links in README.md
- **Contact**: Ron Burkey <info@sandroid.org>

## Quick Reference: AGC Instruction Set

Common instructions you'll see:
- `TC` - Transfer Control (subroutine call)
- `TCF` - Transfer Control to Fixed (unconditional jump)
- `CA` - Clear and Add
- `CS` - Clear and Subtract
- `AD` - Add
- `EXTEND` - Access extended instruction set
- `INDEX` - Indexed addressing
- `DXCH` - Double Exchange
- `LXCH` - L register Exchange
- `MASK` - Logical AND
- `DCA` - Double Clear and Add
- `DCS` - Double Clear and Subtract
