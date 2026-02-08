# MEOW.SYS Error Cascade

An interactive, generative terminal art installation exploring themes of digital entropy, system corruption, and the uncanny presence of cats in failing computer systems.

![BIOS Screen](https://img.shields.io/badge/BIOS-FELIX_Systems-green)
![Status](https://img.shields.io/badge/status-corrupting-red)
![Cats](https://img.shields.io/badge/cats-present-purple)

## Overview

MEOW.SYS presents itself as a corrupting computer terminal, complete with authentic BIOS boot sequence, system logs, and progressive degradation. The experience is driven by a wave-based entropy system where corruption and instability ebb and flow through natural decay, user interaction, and periodic relief valve events.

The project subverts expectations of digital interfaces by introducing feline-themed errors and ASCII cat art that appear during system stress events, creating an atmosphere that is simultaneously technical, absurd, and slightly unsettling.

## Live Experience

Visit: **[eatenbykittens.com](http://eatenbykittens.com)**

## Technical Architecture

### Core Systems

#### 1. Wave-Based Entropy Model

The experience is governed by two primary variables that operate on a **decay-accumulation model** rather than monotonic progression:

**Corruption Level** (0-100%)
- Natural decay: -0.3/sec
- Accumulation events:
  - Base system operation: +0.2/sec
  - User idle state: +0.4/sec
  - Fast mouse movement (>500px/s): +1.5/sec
  - Mouse in corner regions: +0.3/sec
  - Click events: +5 per click

**Instability Index** (0-100)
- Natural decay: -0.15/sec
- Accumulation events:
  - Corner interaction: +0.15/sec
  - Idle state: +0.3/sec
  - High corruption (>50%): +(corruption-50) * 0.01/sec
  - Click events: +8 per click

This creates a **breathing system** where without user interaction, the system gradually stabilizes, but interactions push it toward chaos.

#### 2. Relief Valve Architecture

To prevent monotonic escalation, the system implements three tiers of pressure release:

**Buffer Flush Events**
- Trigger: Instability crosses 60% or 80% thresholds
- Effect: Reduces both corruption and instability by 25-30%
- Visual: Green flash, system messages
- Audio: 550Hz beep (200ms)

**Stabilization Protocol**
- Trigger: Corruption exceeds 85%
- Effect: Major reset to 35-50% corruption, 20-35% instability
- Duration: 2-second event sequence
- Includes: ASCII cat spawning, system purge messages

**Full System Crash**
- Trigger: Instability reaches 100
- Effect: Complete reboot with new seed
- Sequence: Garbage text cascade → multiple cats → flash → black screen → BIOS restart

#### 3. Generative Content System

**Log Message Generation**
Uses template-based generation with randomized word banks:
- 5 message templates
- 10 cat-themed system components ("whisker array", "purr engine", "toe bean allocator")
- 9 error types ("yarn overflow", "recursive purr", "zoomies detected")
- 7 file locations ("yarn.c:447", "kernel.purr:22")

**Text Corruption**
Character-level corruption with substitution maps:
```javascript
{ 'a': ['@', '4'], 'e': ['3', '€'], 'o': ['0', 'ø'] }
```
Probability scaled to corruption level (0-80% chance per line).

**ASCII Cat Library**
12-15 pre-defined cat designs ranging from single-line (`=^.^=`) to multi-line structures, with pre-corrupted variants.

### Audio System

#### Dynamic Synthesis (Web Audio API)

All audio is procedurally generated using oscillators and noise buffers:

**1. Ambient Drone**
- Architecture: 3 detuned sawtooth oscillators (55Hz, 55.5Hz, 110Hz)
- Modulation: 0.1Hz LFO affecting pitch
- Filtering: Low-pass at 200Hz
- Behavior: Activates only when instability >40%, corruption >60%, or system idle
- Volume: Dynamic 0.015-0.04 range, modulated by corruption level

**2. Typing Sounds**
- Synthesis: Bandpass-filtered square waves (1000-2000Hz)
- Duration: 30ms bursts
- **Dynamic Volume Distribution (corruption-dependent):**
  - **Low corruption (0-30%)**: 80% consistent volume (0.006-0.008), tight frequency range (±200Hz)
  - **Mid corruption (30-60%)**: Moderate variation, 60/30/10 quiet/medium/loud split
  - **High corruption (60-100%)**: Full dynamic range, 70/20/10 split, wide frequency variation (±800Hz)
- Creates evolution from mechanical consistency to musical unpredictability

**3. Error Beeps**
- Type: Square wave oscillators
- Frequencies: 440Hz (boot), 660Hz (warnings), 880Hz (errors)
- Dynamic range: 60% quiet (0.02-0.04), 30% medium (0.04-0.07), 10% loud (0.07-0.12)

**4. Glitch Bursts**
- Synthesis: White noise → bandpass filter (500-3000Hz, Q=10-20)
- Duration: 50-150ms
- Volume: 70% quiet, 20% medium, 10% loud distribution
- Accumulator system: Triggers melody after 10+ glitches

**5. Corrupt Chiptune Melody**
- Scale: Pentatonic (220, 247, 262, 294, 330 Hz)
- Waveforms: Square/Sawtooth (corruption-dependent)
- Bit-crushing: Dynamic reduction of bit depth based on corruption
- Triggering: Event-based via glitch accumulation, not time-based

### Visual Systems

#### Canvas Effects (Post-Processing)

**Scanlines**
```javascript
intensity = 0.05 + (corruption * 0.1) + (idle ? 0.15 : 0)
frequency = 800 lines/viewport height
animation = sin(y * 0.1 + time * 0.001) * 2
```

**Displacement Glitches**
- Random horizontal segment offsets
- 5-15 segments per glitch
- Trigger: Random (probability ∝ corruption) or fast mouse movement
- Audio coupled: Glitch bursts play 50% of the time

**Film Grain/Noise**
- Per-pixel randomization at 2% base opacity
- Increases to 10% during glitches

**Cursor Effects**
- Custom cursor hidden (CSS: `cursor: none`)
- Phosphor glow (20px radial gradient) follows mouse
- Scanline brightening at cursor Y position

#### BIOS Splash Screen

Authentic Award BIOS aesthetic:
- ASCII Energy Star logo with embedded cat face (`^.^`)
- FELIX F3B-F ACPI BIOS revision information
- 1000Hz POST beep (1 second duration)
- 3-second display → 800ms pause → terminal boot sequence

### Interaction System

All interactions are **non-obvious** and **asynchronous** - users discover effects through experimentation:

**Mouse Position (Continuous)**
- Left third (X <0.33): +20% scanline intensity
- Right third (X >0.66): +30% RGB split
- Top third (Y <0.33): +40% log generation rate
- Bottom third (Y >0.66): +50% cat spawn probability (event-dependent)

**Mouse Velocity**
- >500px/s: Scanline ripples + corruption boost
- >1000px/s: Displacement glitches

**Click Events**
- 2-second cooldown
- Instant effects: RGB spike, displacement, screen flash, 3 corrupted logs
- 50% chance to spawn cat
- Adds instability/corruption

**Idle Detection**
- 20 seconds without movement
- Effects: 1.5× corruption rate, scanline intensification, periodic screen flutter

### Technical Stack

- **Runtime**: Pure vanilla JavaScript (ES6+)
- **Audio**: Web Audio API (OscillatorNode, AudioBufferSourceNode, BiquadFilterNode, GainNode, WaveShaperNode)
- **Graphics**: HTML5 Canvas 2D Context + CSS3 animations
- **Typography**: IBM Plex Mono (Google Fonts CDN)
- **File Structure**: Single self-contained HTML file (~1200 lines)

### Browser Compatibility

**Primary Support:**
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+

**Requirements:**
- Web Audio API support
- Canvas 2D Context
- ES6+ JavaScript
- CSS3 animations

**Fallbacks:**
- Audio: Graceful degradation to silent mode
- Mobile: Reduced frame rate acceptable (30 FPS target)

### Performance Specifications

**Desktop Targets:**
- 60 FPS rendering
- <2 second initial load time
- ~50 DOM elements maximum (terminal line limit)

**Optimization Strategies:**
- Circular buffer for terminal lines (50 line max)
- Canvas-based effects (hardware accelerated)
- Minimal DOM manipulation
- Garbage collection friendly (no objects in hot loops)

## Conceptual Framework

### Influences

**Technical Nostalgia:**
- Award BIOS splash screens (circa 1998-2005)
- DOS/Unix terminal aesthetics
- CRT monitor phosphor decay
- Energy Star branding and EPA compliance aesthetics

**Artistic References:**
- Glitch art (Rosa Menkman, Nick Briz)
- Net.art (JODI, Olia Lialina)
- System aesthetics (Everest Pipkin's "feed the grid")
- Terminal poetry (Nick Montfort)

**Conceptual Themes:**
- Digital entropy and graceful degradation
- Anthropomorphization of system errors
- The uncanny in familiar interfaces
- Internet cat culture as digital folklore

### Design Philosophy

**Cryptic Over Explicit**
The experience provides no instructions, tooltips, or tutorials. Discovery is experiential and observational.

**Asynchronous Causality**
Effects from user actions are delayed, probabilistic, and non-obvious, creating uncertainty about agency.

**Wave Over Escalation**
Rather than linear progression toward failure, the system breathes with cycles of chaos and relief.

**Subtle Over Spectacular**
Most effects are understated (volume dynamics, scanline intensity changes) with occasional dramatic moments (crashes, stabilization events).

## Development Notes

### Random Seed System

Each session generates a unique seed affecting:
- Log message selection order
- Corruption progression curve parameters
- ASCII cat selection distribution
- Base accumulation rates

Seed resets on full crash/reboot.

### Audio Initialization

Due to browser autoplay policies, Web Audio Context initializes on first user interaction. POST beep may not play on initial load without user click.

### Known Limitations

- No localStorage (browser storage not supported in artifact environment)
- Single-session experience (no persistent state)
- Audio requires user interaction to initialize (browser security policy)
- No mobile touch gesture optimizations

## File Structure

```
/
├── index.html             # Complete self-contained application
├── README.md              # This file
└── docs/
  └── meow-sys-spec.md   # Original technical specification
```

## Credits

**Concept & Design**: [Your Name]
**Development**: Claude (Anthropic)
**Domain**: eatenbykittens.com

## License

This project is released into the public domain. Do whatever you want with it. The cats don't care.

---

*"In the digital void, the cats are always watching."*

## Appendix: Technical References

### Web Audio API Documentation
- [MDN Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
- [OscillatorNode](https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode)
- [BiquadFilterNode](https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode)
- [WaveShaperNode (Bit Crushing)](https://developer.mozilla.org/en-US/docs/Web/API/WaveShaperNode)

### Canvas 2D Context
- [MDN Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [Scanline Effect Techniques](https://www.html5rocks.com/en/tutorials/canvas/imagefilters/)

### Glitch Aesthetics
- Rosa Menkman - *The Glitch Moment(um)* (2011)
- JODI - [wwwwwwwww.jodi.org](http://wwwwwwwww.jodi.org/)
- Nick Briz - Glitch Codec Tutorial (2010)

### Generative Systems
- Kate Compton - [Tracery: A Story-Grammar Generation Library](http://tracery.io/)
- Procedural Generation Wiki - [PCG Wiki](http://pcg.wikidot.com/)

### Terminal Aesthetics
- Nick Montfort - *Exploratory Programming for the Arts and Humanities* (2016)
- Cool-Retro-Term - [Terminal Emulator CRT Effects](https://github.com/Swordfish90/cool-retro-term)
