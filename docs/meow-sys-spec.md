# MEOW.SYS Error Cascade - Technical Specification

**Project**: Interactive Terminal Art Installation for eatenbykittens.com  
**Version**: 1.0  
**Date**: February 8, 2026

---

## 1. Project Overview

### 1.1 Concept
An interactive, generative terminal-aesthetic web experience that simulates a corrupting computer system with feline-themed errors. The page presents as a hacker/terminal interface that gradually degrades with cat-related glitches, ASCII cat art, and cryptic error messages. User interactions subtly influence the corruption without explicit feedback mechanisms.

### 1.2 Design Philosophy
- **Cryptic**: Never explains itself or provides instructions
- **Generative**: Each session is unique based on random seed
- **Interactive**: Mouse position, movement, clicks, and idle states affect the experience
- **Subtle**: Feedback exists but is ambiguous—users should wonder if they're causing effects
- **Immersive**: Full-screen, terminal aesthetic with CRT shader effects
- **Dark/Weird**: Obscure digital hacker vibes, slightly unsettling

---

## 2. Visual Design

### 2.1 Color Palette
- **Background**: Pure black `#000000`
- **Primary Text**: Phosphor green `#33FF33` (or slightly dimmer `#2ECC71`)
- **Error Text**: Red `#FF3333` (used sparingly for critical errors)
- **Cursor**: Bright green `#00FF00` with glow effect
- **Scanlines**: Semi-transparent white/green `rgba(51, 255, 51, 0.03)`

### 2.2 Typography
- **Font**: Monospace font from this priority list:
  1. IBM Plex Mono
  2. Courier New
  3. Courier
  4. monospace (fallback)
- **Font Size**: 14px (adjust for viewport, but maintain readability)
- **Line Height**: 1.4em
- **Character Spacing**: Monospace default

### 2.3 Layout
- **Full viewport**: No scrollbars, content scrolls automatically within terminal
- **Terminal window**: Edge-to-edge, no borders or chrome
- **Text area**: ~80-120 characters wide, vertically scrolling
- **Cursor**: Blinking block cursor (500ms blink rate baseline, randomizes during glitches)

---

## 3. Content Generation System

### 3.1 Session Seed
Each page load generates a random seed that determines:
- Log message order and selection
- Corruption progression curve parameters
- ASCII cat selection and timing
- Audio motif sequence
- Glitch pattern variations

The seed ensures consistency within a session but uniqueness across sessions.

### 3.2 Log Message Templates

**Template Structure:**
```
[{timestamp}] {severity}: {message_content}
{system_action} {cat_system}... {status}
{process_name} encountered {cat_problem}
WARNING: {metric} exceeded threshold ({value}/{limit})
FATAL: {error_type} at {location}
```

**Word Banks:**

*Timestamps:*
- Format: `HH:MM:SS` 
- Increments semi-realistically (1-5 second jumps)
- Occasionally glitches (repeats, jumps backward)

*Severities:*
- `DEBUG`
- `INFO`
- `WARN`
- `ERROR`
- `FATAL`
- `PANIC`
- `CRITICAL`

*Cat Systems:*
- `whisker array`
- `paw drivers`
- `purr engine`
- `tail servo`
- `MEOW.SYS`
- `catnip buffer`
- `belly partition`
- `claw interface`
- `toe bean allocator`
- `loaf compiler`

*Cat Problems:*
- `furball in stack`
- `yarn overflow`
- `excessive loafing`
- `zoomies detected`
- `toe bean corruption`
- `recursive purr`
- `segmentation fault (mice eaten)`
- `unknown claw syscall`
- `curiosity limit exceeded`

*System Actions:*
- `Initializing`
- `Loading`
- `Mounting`
- `Checking`
- `Verifying`
- `Scanning`
- `Calibrating`

*Statuses:*
- `OK`
- `FAILED`
- `WARN`
- `TIMEOUT`
- `CORRUPTED`

*Locations:*
- `yarn.c:447`
- `meow.sys:line 999`
- `/dev/catnip`
- `kernel.purr:22`
- `tail_wag.h:88`
- `paw.c:404`
- `whisker.ko:1337`

*Process Names:*
- `kittend`
- `meow_scheduler`
- `purr_daemon`
- `whisker_mgr`
- `catnip_srv`

**Example Generated Messages:**
```
[14:23:07] INFO: Initializing whisker array... OK
[14:23:19] WARN: Unexpected furball in packet buffer
[14:23:34] ERROR: CURIOSITY_LIMIT_EXCEEDED at yarn.c:447
[14:23:51] FATAL: Segmentation fault (mice eaten)
[14:24:03] PANIC: Recursive purr detected in kernel.purr:22
```

### 3.3 ASCII Cat Library

**Small Cats (1-2 lines):**
```
=^.^=
^._.^
>^.^<
(=^・^=)
~(=^‥^)ノ
```

**Medium Cats (3-4 lines):**
```
 /\_/\
( o.o )
 > ^ <

  |\__/|
  (• . •)
  />  <\

 /\_/\
/( o.o )\
 > ^ <
```

**Large Cats (5+ lines):**
```
    /\_/\
   ( o.o )
  /|  ^  |\
 ( |  ~  | )
  \|_____|/

   /\___/\
  (  o o  )
  (  =^=  )
   |  ~  |
  (|     |)
   |  |  |
```

**Corrupted Variants:**
Pre-generate corrupted versions with:
- Missing characters: `/\_/\n(   o )\n > ^ <`
- Doubled characters: `//\\_//\\\n(( oo..oo ))`
- Offset/misaligned parts
- Unicode corruption: `█▓▒░` mixed in

**Total**: 12-15 unique cats with 2-3 corrupted variants each

### 3.4 Boot Sequence

**Duration**: 3-5 seconds

**Content** (appears line-by-line with 100-300ms delays):
```
BIOS v4.2.7-FELINE
Initializing whisker array... OK
Loading MEOW.SYS... OK
Mounting /dev/belly... OK
Checking paw integrity... OK
Starting purr engine... OK
Calibrating tail servo... OK
```

**First Glitch** (at end of boot):
- One line stutters/repeats: `Checking paw integrity... paw paw paw paw`
- Or: `Loading MEOW.SYS... MEOW MEOW MEOW`
- Brief screen flash
- Transition to main state

---

## 4. Corruption System

### 4.1 Corruption Level
**Range**: 0-100 (percentage)

**Baseline Progression**:
- Starts at 0 after boot sequence
- Increases by 0.5-1.0 per second (varies by seed)
- Reaches 80-100 over 60-90 seconds
- Can be accelerated by user interactions (see Section 6)

**Effects by Level**:
- **0-20%**: Mostly clean logs, rare character glitches, fragments like `^.^`
- **20-40%**: Occasional corrupted words, ASCII cat fragments appear
- **40-60%**: Frequent cat-word insertions, partial ASCII cats, error messages more frequent
- **60-80%**: Heavy corruption, full ASCII cats, multiple overlapping glitches
- **80-100%**: System crisis, rapid errors, multiple cats, heavy visual glitches

### 4.2 Corruption Types

**1. Character Substitution**
- Replace characters mid-word with corruption map:
  - `a` → `@`, `4`
  - `e` → `3`
  - `o` → `0`, `ø`
  - `i` → `1`, `!`
  - Random → `█`, `▓`, `▒`, `░`, `�`

**2. Cat-Word Insertion**
- Inject cat-related words mid-line:
  - `System stable... purr ...resuming`
  - `TCP socket b█und to meow:9999`
  - `[14:23:07] INFO: whiskers detected in buffer`

**3. ASCII Cat Injection**
- Small cats appear inline: `Processing... =^.^= ...complete`
- Large cats interrupt log flow (appear between lines)
- Cats linger 2-4 seconds then either:
  - Dissolve into garbage: `=^.^=` → `═╬╗╔═` → gone
  - Get overwritten by new log lines
  - Fade out with corruption artifacts

**4. Line Corruption**
- Entire lines become garbled
- Repeating characters: `MEOW MEOW MEOW MEOW MEOW...`
- Mixed languages/unicode: `П��╚♫@#$%`

**5. Error Cascade**
- Multiple error messages appear rapidly (5-10 in 2 seconds)
- All cat-themed error messages
- Different severity levels
- Creates sense of system failure

### 4.3 Timing and Randomness

**Log Generation Rate**:
- Base: 1 new line every 0.5-3 seconds (random within range)
- Faster during high corruption or user activity
- Occasional bursts (5-6 lines rapidly)
- Occasional pauses (3-5 seconds of silence)

**Corruption Insertion Probability**:
- Tied to corruption level
- At 0%: 5% chance per log line
- At 50%: 40% chance per log line
- At 100%: 80% chance per log line

**ASCII Cat Spawn Probability**:
- Base: corruption_level / 200 (at 50% corruption = 25% chance per 5 seconds)
- Modified by mouse position (see Section 6.2)
- Limited: maximum 3 cats visible simultaneously

---

## 5. WebGL Shader System

### 5.1 Rendering Pipeline

**Architecture**:
1. Render terminal text to offscreen canvas/texture
2. Apply post-processing shaders to texture
3. Present final result to screen

**Tech Stack Options**:
- Three.js (recommended for easier setup)
- Raw WebGL (more control, more complex)
- PixiJS (alternative)

### 5.2 Shader Effects

**Effect 1: Scanlines**
- Horizontal lines across entire screen
- Subtle (opacity ~3-8%, increases with corruption)
- Slight movement/flicker (sin wave pattern)
- Frequency: ~800 lines across viewport height

**Fragment Shader Pseudocode**:
```glsl
float scanline = sin(uv.y * 800.0 + time * 0.5) * scanlineIntensity;
color.rgb -= vec3(scanline);
```

**Effect 2: CRT Curvature**
- Very subtle barrel distortion on edges
- Static (doesn't animate)
- Strength: ~2% maximum distortion at corners

**Vertex Shader Pseudocode**:
```glsl
vec2 curve(vec2 uv) {
    uv = uv * 2.0 - 1.0;
    vec2 offset = abs(uv.yx) / vec2(6.0, 4.0);
    uv = uv + uv * offset * offset;
    uv = uv * 0.5 + 0.5;
    return uv;
}
```

**Effect 3: Phosphor Glow**
- Bloom effect around bright green text
- Creates authentic CRT phosphor look
- Intensity: increases slightly with corruption

**Implementation**:
- Gaussian blur on bright areas
- Add blurred result back to original (30% opacity)

**Effect 4: RGB Separation (Chromatic Aberration)**
- Red, green, blue channels slightly offset
- Baseline: 0.5-1 pixel offset
- During glitches: 2-5 pixel offset
- Direction: horizontal (left/right)

**Fragment Shader Pseudocode**:
```glsl
float offset = rgbSplitAmount * glitchIntensity;
float r = texture2D(tex, uv + vec2(offset, 0.0)).r;
float g = texture2D(tex, uv).g;
float b = texture2D(tex, uv - vec2(offset, 0.0)).b;
color = vec3(r, g, b);
```

**Effect 5: Displacement Glitches**
- Horizontal "tearing" effect
- Random vertical sections offset left/right
- Duration: 50-200ms bursts
- Frequency: increases with corruption

**Fragment Shader Pseudocode**:
```glsl
float displacement = 0.0;
if (rand(floor(uv.y * 100.0) + time) < glitchProbability) {
    displacement = (rand(floor(uv.y * 100.0)) - 0.5) * displacementAmount;
}
vec2 displaced_uv = vec2(uv.x + displacement, uv.y);
color = texture2D(tex, displaced_uv);
```

**Effect 6: Noise/Static**
- Film grain overlay
- Subtle at baseline (~2% opacity)
- Increases during glitches (~10% opacity)
- Animated (changes every frame)

**Fragment Shader Pseudocode**:
```glsl
float noise = rand(uv + time) * noiseAmount;
color.rgb += vec3(noise);
```

### 5.3 Shader Uniforms (Controlled by JavaScript)

```javascript
uniforms = {
    time: { value: 0.0 },                    // Elapsed time in seconds
    glitchIntensity: { value: 0.0 },        // 0.0-1.0, tied to corruption
    rgbSplitAmount: { value: 1.0 },         // Pixels, 0-5
    displacementAmount: { value: 0.0 },     // 0.0-0.1
    displacementProbability: { value: 0.0 }, // 0.0-1.0
    scanlineIntensity: { value: 0.05 },     // 0.0-0.15
    noiseAmount: { value: 0.02 },           // 0.0-0.1
    curveStrength: { value: 0.02 }          // 0.0-0.05 (static)
}
```

**Update Logic** (in animation loop):
```javascript
uniforms.glitchIntensity.value = corruptionLevel / 100;
uniforms.rgbSplitAmount.value = 1.0 + (corruptionLevel / 100) * 2.0;
uniforms.displacementAmount.value = isGlitching ? 0.05 : 0.0;
uniforms.scanlineIntensity.value = baseIntensity + (instabilityIndex / 200);
```

---

## 6. Interaction System

### 6.1 Core Principle
**Interactions affect the experience subtly without explicit UI feedback.** Users should notice changes but remain uncertain if they caused them. No tooltips, instructions, or obvious indicators.

### 6.2 Mouse Position (Continuous)

**Tracking**:
- Update mouse X/Y coordinates every frame
- Normalize to 0.0-1.0 range (viewport percentage)

**Effects by Region**:

| Region | X/Y Range | Effect | Magnitude |
|--------|-----------|--------|-----------|
| Left Side | X < 0.33 | Increase scanline intensity, vertical distortion | +20% |
| Right Side | X > 0.66 | Increase RGB split, horizontal tearing | +30% |
| Top | Y < 0.33 | Faster log generation rate | +40% |
| Bottom | Y > 0.66 | Increased ASCII cat spawn probability | +50% |
| Center | 0.33-0.66 X/Y | Baseline/neutral | ±0% |

**Visual Feedback**:
- **Cursor glow**: 2-4px phosphor green glow follows cursor
- **Scanline brightening**: Single scanline at cursor Y position brightens slightly
- Effect is subtle—barely noticeable unless looking for it

### 6.3 Mouse Movement Speed

**Tracking**:
- Calculate velocity: `velocity = distance / deltaTime`
- Categorize: `slow` (< 100px/s), `medium` (100-500px/s), `fast` (> 500px/s)

**Effects**:
- **Fast movement**: Temporary corruption boost (+2 to corruption level per second of fast movement)
- **Very fast** (>1000px/s): Brief displacement glitch triggers

**Visual Feedback**:
- **Scanline ripple**: Brief wave emanates from cursor path (lasts 200ms)
- Ripple is a brightness pulse in scanlines
- Blink-and-you-miss-it effect

### 6.4 Mouse Click

**Trigger**: Any click (left, right, middle)

**Effects**:
- Immediate glitch burst:
  - RGB split spikes to max (5px) for 200ms
  - Displacement glitch triggers
  - Screen flash (white, 1 frame = ~16ms)
  - Error beep plays
  - 2-3 corrupted log lines generated immediately
  - 50% chance to spawn ASCII cat
  - +5 to Instability Index

**Cooldown**: 2 seconds (clicks during cooldown have no effect)

**Visual Feedback**:
- **Screen flash**: Entire screen goes white for 1 frame, then returns
- Very brief, primal feedback
- No other explicit indication

### 6.5 Idle Detection

**Trigger**: No mouse movement for 20 seconds

**Effects**:
- Corruption rate increases by 1.5x
- Scanlines intensify gradually (20% → 35% over idle period)
- Occasional full-screen "flutter" (displacement wobble every 5-10 seconds)
- One guaranteed full ASCII cat appears during idle state
- +0.5 to Instability Index per second while idle

**Reset**: Any mouse movement resets idle timer and returns to baseline

**Visual Feedback**:
- **Scanline intensification**: Gradual, noticeable over 10+ seconds
- **Screen flutter**: Brief wobble effect (300ms duration)
- No explicit "idle" indicator

### 6.6 Instability Index (Hidden Metric)

**Purpose**: Tracks cumulative user interaction intensity. Never displayed, purely internal.

**Range**: 0-100

**Accumulation**:
- Mouse in corner regions: +0.1 per second
- Fast mouse movement: +2 per burst
- Click: +5 per click
- Idle state: +0.5 per second
- Natural decay: -0.3 per second (when no interaction)

**Threshold Effects** (triggers occur once per threshold crossing):

| Threshold | Visual Feedback | Audio Feedback | System Effect |
|-----------|----------------|----------------|---------------|
| 25 | Screen flash (green tint, 50ms) | None | Corruption +5 |
| 50 | Brief scanline burst (intensity doubles for 300ms) | Audio pitch shift down | Log burst (5 lines rapidly) |
| 75 | Screen flash (red tint, 50ms) | Harsh glitch sound | ASCII cat guaranteed spawn |
| 100 | Full system "crash" sequence | Audio becomes harsh/loud | Reboot triggers |

**Crash Sequence** (at 100):
1. Rapid scrolling of garbage text (2 seconds)
2. Multiple ASCII cats appear simultaneously
3. Text turns red
4. All glitch effects at maximum
5. Screen goes black (500ms)
6. Reboot sequence begins (same as initial boot)
7. System resets with new seed

### 6.7 Implementation Notes

**State Object**:
```javascript
interactionState = {
    mouseX: 0,
    mouseY: 0,
    mouseVelocity: 0,
    lastMoveTime: 0,
    lastClickTime: 0,
    isIdle: false,
    idleStartTime: 0,
    instabilityIndex: 0,
    thresholdsPassed: [false, false, false, false] // [25, 50, 75, 100]
}
```

**Update Function** (called every frame):
```javascript
function updateInteractions(deltaTime) {
    // Check idle
    if (currentTime - lastMoveTime > 20000) {
        isIdle = true;
        instabilityIndex += 0.5 * deltaTime;
        scanlineIntensity = lerp(scanlineIntensity, 0.35, 0.01);
    }
    
    // Natural decay
    instabilityIndex -= 0.3 * deltaTime;
    instabilityIndex = clamp(instabilityIndex, 0, 100);
    
    // Check thresholds
    checkThresholds();
    
    // Update shader uniforms based on state
    updateShaderUniforms();
}
```

---

## 7. Audio System

### 7.1 Overview
Audio is optional but highly recommended. It enhances the immersive, unsettling atmosphere.

### 7.2 Chiptune Music

**Characteristics**:
- Dark, minor key (A minor, D minor, or E minor)
- Slow tempo: 80-100 BPM
- Droning bassline (square wave or sawtooth)
- Arpeggiated melody with dissonance
- 8-bit aesthetic (NES/Commodore 64 vibes)

**Structure**:
- 5-7 distinct motifs (8-16 bar loops)
- Each session randomly selects 2-3 motifs
- Motifs crossfade (2-4 second transition)
- Not constant—periods of silence (30-60 seconds between motifs)

**Dynamic Behavior**:
- Volume increases with corruption level (20% → 60%)
- Pitch bends down during high instability
- Bit-crushing effect intensifies with glitches
- Occasionally distorts heavily during crash sequence

**Implementation Options**:
- Pre-composed loops (recommended): Export from chiptune tracker (e.g., FamiTracker)
- Real-time synthesis: Use Web Audio API with oscillators
- Library: Tone.js for easier synthesis

### 7.3 System Sounds

**Typing Sounds**:
- Mechanical keyboard clicks
- Irregular rhythm (mimics human typing)
- Plays continuously at low volume
- Rate varies with log generation speed
- Pitch variation: 5-10 different samples

**Error Beeps**:
- Different pitches for different error severities:
  - `INFO`: 440 Hz, 50ms
  - `WARN`: 660 Hz, 100ms
  - `ERROR`: 880 Hz, 150ms, with slight decay
  - `FATAL`: 220 Hz, 300ms, harsh square wave
- Trigger when corresponding error message appears

**Glitch Sounds**:
- Bit-crushed noise bursts (50-200ms)
- Pitch-shifted clicks
- Reversed/stuttered samples
- Trigger on visual glitches (clicks, displacement effects)

**Purr Sound** (subliminal):
- Very low volume (barely audible, ~5-10% volume)
- Heavily processed (reverb, low-pass filter, pitch shift down)
- Looping, continuous
- Creates unsettling undertone
- Only present during high corruption (60%+)

### 7.4 Audio Mixing

**Volume Levels**:
- Chiptune music: 40-60% max
- Typing sounds: 15-25% max
- Error beeps: 30-50% max
- Glitch sounds: 40-60% max
- Purr: 5-10% max

**Spatial Audio** (optional enhancement):
- Pan error beeps based on message position on screen
- Mouse position affects audio filter (left = low-pass, right = high-pass)

### 7.5 User Control
**Mute Option**: Provide subtle mute button (bottom corner, small icon, same terminal aesthetic)
- Toggling mute does not affect visual experience
- State persists in localStorage

---

## 8. Performance Requirements

### 8.1 Target Specs
- **Frame Rate**: 60 FPS minimum on modern hardware (2020+ laptop/desktop)
- **Mobile**: 30 FPS minimum on mid-range devices (acceptable degradation)
- **Load Time**: < 2 seconds to boot sequence start

### 8.2 Optimization Strategies

**Text Rendering**:
- Use DOM for text (easier than canvas, good performance for terminal)
- Limit visible lines (e.g., 50 lines max, older lines removed from DOM)
- Use CSS transforms for cursor (hardware accelerated)

**WebGL**:
- Single post-processing pass if possible (combine effects)
- Minimize texture uploads
- Use lower resolution render target on mobile (scale up with smooth interpolation)

**Audio**:
- Load compressed audio files (MP3 or OGG)
- Use audio sprites for system sounds (single file, play regions)
- Limit concurrent sounds (max 8-10)

**Memory**:
- Clear old log messages from memory (not just DOM)
- Limit ASCII cat instances in memory
- Garbage collection friendly (avoid creating objects in hot loops)

### 8.3 Fallbacks
- Detect WebGL support: if unavailable, use CSS filters (less authentic but functional)
- Detect Web Audio API: if unavailable, provide silent experience with note

---

## 9. Technical Implementation Details

### 9.1 Tech Stack Recommendation

**Core**:
- HTML5
- CSS3 (for base styling, fallbacks)
- JavaScript (ES6+)
- WebGL (via Three.js recommended)
- Web Audio API

**Libraries**:
- **Three.js**: For WebGL rendering pipeline
- **Tone.js** (optional): For audio synthesis and easier audio management
- No framework necessary (vanilla JS is fine)
- Consider a bundler (Vite or Webpack) for asset management

### 9.2 File Structure

```
/eatenbykittens.com
├── index.html
├── styles/
│   └── main.css
├── scripts/
│   ├── main.js
│   ├── terminal.js           # Terminal rendering, text generation
│   ├── corruption.js         # Corruption system logic
│   ├── interactions.js       # Mouse/idle interaction handling
│   ├── shaders.js           # WebGL shader setup and uniforms
│   └── audio.js             # Audio system
├── shaders/
│   ├── vertex.glsl
│   └── fragment.glsl
├── assets/
│   ├── audio/
│   │   ├── chiptune1.mp3
│   │   ├── chiptune2.mp3
│   │   ├── typing_sounds.mp3 (sprite)
│   │   ├── error_beeps.mp3 (sprite)
│   │   └── glitch_sounds.mp3 (sprite)
│   └── fonts/
│       └── IBMPlexMono.woff2
└── data/
    ├── log_templates.json    # Log message templates and word banks
    └── ascii_cats.json       # ASCII cat library
```

### 9.3 Initialization Flow

1. **Page Load**:
   - Load assets (fonts, audio files)
   - Generate session seed
   - Initialize WebGL context and shaders
   - Initialize Web Audio context (on first user interaction, due to browser autoplay policies)

2. **Boot Sequence**:
   - Display BIOS messages line-by-line
   - First glitch at end
   - Transition to main state

3. **Main Loop**:
   - Update corruption level
   - Generate new log messages
   - Handle interaction state
   - Update shader uniforms
   - Render frame
   - Update audio

4. **Crash/Reboot**:
   - Triggered at instability index 100
   - Play crash sequence
   - Reset state with new seed
   - Return to boot sequence

### 9.4 Data Structures

**Log Message Object**:
```javascript
{
    timestamp: "14:23:07",
    severity: "ERROR",
    content: "CURIOSITY_LIMIT_EXCEEDED at yarn.c:447",
    isCorrupted: true,
    corruptionType: "character_substitution"
}
```

**ASCII Cat Object**:
```javascript
{
    id: "cat_5",
    size: "medium",
    art: " /\\_/\\\n( o.o )\n > ^ <",
    isCorrupted: false,
    position: { line: 45 },
    spawnTime: 12345,
    duration: 3000
}
```

**Shader Uniform State**:
```javascript
{
    time: 0.0,
    glitchIntensity: 0.0,
    rgbSplitAmount: 1.0,
    displacementAmount: 0.0,
    displacementProbability: 0.0,
    scanlineIntensity: 0.05,
    noiseAmount: 0.02,
    curveStrength: 0.02
}
```

### 9.5 Key Algorithms

**Corruption Level Update** (called each frame):
```javascript
function updateCorruption(deltaTime) {
    // Base progression
    corruptionLevel += (0.5 + (seed % 0.5)) * deltaTime;
    
    // Interaction modifiers
    if (interactionState.isIdle) {
        corruptionLevel += 0.5 * deltaTime; // 1.5x total
    }
    if (interactionState.mouseVelocity > 500) {
        corruptionLevel += 2.0 * deltaTime;
    }
    
    // Clamp
    corruptionLevel = Math.min(corruptionLevel, 100);
}
```

**Log Generation**:
```javascript
function generateLogMessage(corruptionLevel) {
    // Select random template
    const template = selectRandom(logTemplates);
    
    // Fill template with random words
    let message = fillTemplate(template, wordBanks);
    
    // Apply corruption based on corruption level
    if (Math.random() < (corruptionLevel / 100) * 0.8) {
        message = applyCorruption(message, corruptionLevel);
    }
    
    return message;
}
```

**Glitch Burst** (on click):
```javascript
function triggerGlitchBurst() {
    // Set uniforms to max
    uniforms.rgbSplitAmount.value = 5.0;
    uniforms.displacementAmount.value = 0.1;
    
    // Flash screen (add white overlay for 1 frame)
    flashScreen();
    
    // Play error beep
    playSound('error_beep');
    
    // Force corrupted logs
    for (let i = 0; i < 3; i++) {
        addLogMessage(generateLogMessage(100));
    }
    
    // Maybe spawn cat
    if (Math.random() < 0.5) {
        spawnASCIICat();
    }
    
    // Increment instability
    interactionState.instabilityIndex += 5;
    
    // Return to normal over time
    setTimeout(() => {
        uniforms.rgbSplitAmount.value = 1.0 + (corruptionLevel / 50);
        uniforms.displacementAmount.value = 0.0;
    }, 200);
}
```

---

## 10. Testing & QA

### 10.1 Browser Compatibility
- **Primary**: Chrome/Edge (latest), Firefox (latest), Safari (latest)
- **Mobile**: iOS Safari, Chrome Android
- **Fallbacks**: Detect WebGL, provide degraded CSS-only experience if unsupported

### 10.2 Performance Testing
- Test on various hardware (low-end laptop, high-end desktop, mobile)
- Monitor FPS (display FPS counter during development, remove for production)
- Profile with browser dev tools (check for memory leaks, excessive repaints)

### 10.3 Interaction Testing
- Verify each interaction triggers expected effects
- Test threshold crossings (ensure each fires only once per crossing)
- Test edge cases (rapid clicking, extreme mouse movements, prolonged idle)

### 10.4 Audio Testing
- Test with audio enabled/disabled
- Verify mute button functionality
- Check for audio artifacts or clipping
- Verify autoplay policies are handled (audio starts on first user interaction)

### 10.5 Accessibility Considerations
- Provide prefers-reduced-motion CSS media query support:
  - Disable animations/glitches if user prefers reduced motion
  - Static terminal with minimal effects
- Provide option to disable flashing (photosensitive users)
- Mute button clearly accessible

---

## 11. Deployment

### 11.1 Hosting
- Static site (no backend required)
- Host on: Netlify, Vercel, GitHub Pages, or standard web host
- Domain: eatenbykittens.com

### 11.2 Asset Optimization
- Minify HTML/CSS/JS
- Compress images (none in this project)
- Use compressed audio formats (MP3 at 128kbps or OGG Vorbis)
- Serve with gzip/brotli compression
- Consider CDN for audio assets

### 11.3 Analytics (Optional)
- Basic page views (Google Analytics, Plausible, etc.)
- Track average session duration
- Track interaction events (clicks, idle time)
- No personal data collection (respect privacy)

---

## 12. Future Enhancements (Out of Scope for V1)

These are ideas for future iterations, not required for initial launch:

- **Mobile touch interactions**: Tap/swipe gestures affect corruption differently
- **Konami code**: Secret easter egg (triggers specific ASCII cat or message)
- **Seasonal variations**: Different themes for holidays (Halloween = spookier cats)
- **Social sharing**: "Share your glitch" button that captures current state as image
- **Persistent stats**: Track total visits, total cats spawned (stored in localStorage)
- **Multiple language support**: Errors in different languages (Japanese, Russian, etc.)
- **Webcam integration**: User's face occasionally appears as ASCII art (opt-in)
- **MIDI support**: External MIDI controller can trigger effects

---

## 13. Open Questions / Designer Decisions Needed

These require clarification before development:

1. **Audio asset sourcing**: Should developer compose chiptune music, or will assets be provided?
2. **Font licensing**: Confirm IBM Plex Mono is acceptable (it's open source, should be fine)
3. **Exact chiptune aesthetic**: Reference examples? (e.g., "like Mega Man 2" vs "like Undertale")
4. **Mobile experience priority**: Should mobile be fully featured or simplified?
5. **Mute button design**: Specific icon/placement preference?
6. **Analytics tracking**: Yes/no? Which platform?

---

## 14. Acceptance Criteria

The project is complete when:

- [ ] Boot sequence displays correctly with timing variations
- [ ] Log messages generate continuously with proper corruption
- [ ] ASCII cats appear with appropriate frequency and variations
- [ ] All WebGL shader effects render correctly (scanlines, CRT, glitches, etc.)
- [ ] Mouse position affects experience as specified
- [ ] Mouse movement speed affects corruption
- [ ] Clicks trigger glitch bursts
- [ ] Idle state increases corruption and changes visuals
- [ ] Instability Index thresholds trigger correct effects
- [ ] Crash/reboot sequence works at instability 100
- [ ] Audio plays correctly (chiptune, typing, beeps, glitches)
- [ ] Mute button functions
- [ ] Performance meets targets (60 FPS on desktop, 30 FPS on mobile)
- [ ] Works in all target browsers
- [ ] Responsive to different viewport sizes
- [ ] No console errors
- [ ] Clean code with comments
- [ ] Deployed to eatenbykittens.com

---

## 15. Contact & Questions

For questions or clarifications during development, contact:
[Your contact information here]

---

**End of Specification Document**
