# Jarr O)))

**Brutalist WebAudio Sub-Doom Synthesizer, STFT Spectral Surgery Workstation, Real-Time Hardware Amp Stack & Synesthetic Acoustic Laboratory**

> **Live Application:** [https://atesefeyildirim.github.io/Jarr/](https://atesefeyildirim.github.io/Jarr/)

---

## Introduction & Artistic Lineage

**Jarr O)))** is a zero-dependency, single-file WebAudio + HTML5 Canvas audio workstation (`index.html`) built for deep sub-harmonic synthesis, scientific time-frequency surgery, live guitar amplification, and real-time physical/synesthetic visualization.

The architecture, sonic philosophy, and visual austerity of **Jarr O)))** draw direct inspiration from two foundational forces in heavy and electronic music:

| Influence | Conceptual & Sonic Contribution to Jarr O))) |
| :--- | :--- |
| **Sunn O)))** | Monolithic sub-octave drone weight, Model T preamp saturation, `8x10` / `4x12` cabinet air displacement, and self-oscillating acoustic feedback sustain. |
| **Karlheinz Stockhausen** | *Elektronische Musik* rigor: continuous `20 Hz – 20,000 Hz` frequency sweeps, additive overtone construction, micro-timbral control, and scientific visual notation. |

---

## Visual Showcase (Captured from Jarr O))))

### 3D Spectrum Surface Exports (`REC SURFACE`)

| Console Based Static Recording (`F#2` \| `93.8 Hz` \| `+4.7 dB` \| `84.73s`) | Karlheinz Stockhausen - 00'00'' (`G#3` \| `210.9 Hz` \| `-12.4 dB` \| `38.64s`) |
| :---: | :---: |
| ![Console Based Static Recording Surface Sheet](assets/Console%20Based%20Static%20Recording%20%28Surface%20Sheet%29.jpg) | ![Karlheinz Stockhausen 00'00'' Surface Sheet](assets/Karlheinz%20Stockhausen%20-%2000%2700%27%27%20%28Surface%20Sheet%29.jpg) |

### High-Resolution Spectrogram Sheets (`REC SPEC`)

| Console Based Recording (`F#2` \| `149 BPM` \| `85.38s`) | Console Based Static Recording 2 (`F#5` \| `98 BPM` \| `41.84s`) |
| :---: | :---: |
| ![Console Based Recording Spectrogram Sheet](assets/Console%20Based%20Recording%20%28Spectrogram%20Sheet%29.jpg) | ![Console Based Static Recording 2 Spectrogram Sheet](assets/Console%20Based%20Static%20Recording%202%28Spectrogram%20Sheet%29.jpg) |

| Karlheinz Stockhausen - 00'00'' (`G#3` \| `164 BPM` \| `39.08s`) | Mic On Recording (`F#0` \| `111 BPM` \| `104.40s`) |
| :---: | :---: |
| ![Karlheinz Stockhausen 00'00'' Spectrogram Sheet](assets/Karlheinz%20Stockhausen%20-%2000%2700%27%27%20%28Spectrogram%20Sheet%29.jpg) | ![Mic On Recording Spectrogram Sheet](assets/Mic%20On%20Recording%20%28Spectrogram%20Sheet%29.jpg) |

| Tool - Fear Inoculum 00:00–01:18 (`C#3` \| `165 BPM` \| `78.85s`) |
| :---: |
| ![Tool Fear Inoculum Spectrogram Sheet](assets/Tool%20-%20Fear%20Inoculum%20%2800.00-01.18%29%20%28Spectrogram%20Sheet%29.jpg) |

---

## How Sound Synthesis & Oscillators Work

At its core, **Jarr O)))** generates sound digitally in real time inside the browser using the **Web Audio API**:

1. **Multi-Oscillator Drone Cluster (Raw Sound Generation):**
   - **Main Voice (`Sawtooth` at $f$):** Rich in even and odd harmonics, producing a bright, buzzing analog timbre.
   - **Detuned Companion (`Triangle` at $1.0025 \times f$):** Tuned just `0.25%` sharper than the main voice; combining them creates a thick, slowly breathing chorus/beating motion.
   - **Sub-Octave (`Sine` at $0.5 \times f$):** Adds pure, deep low-end weight one octave below.
   - **Upper Harmonic (`Sawtooth` at $2.0 \times f$):** Adds upper overtone presence one octave above (plus an optional high-octave **Pinch Squeal**).
2. **Why Low vs. High Pitch Feels Slower or Faster:**
   - The sound is a **continuous wave**, not separate triggered beeps. However, below `~40 Hz` (e.g., `20 Hz` = 20 cycles/second), the human ear perceives individual wave crests as **discrete rhythmic pulses** rather than a smooth pitch—moving upward fuses those pulses into a continuous tone.
   - Because the detune offset scales proportionally with frequency ($\Delta f = 0.0025 \times f$), the natural **beating/tremolo rate speeds up as pitch rises** (~`0.2 Hz` at `82 Hz`, `2.5 Hz` at `1000 Hz`, `10 Hz` at `4000 Hz`) and slows down as pitch drops.
3. **Sculpting & Feedback:**
   - The raw cluster passes through the algebraic **Wave-Shaper** $f(x)$ (adding saturation/fuzz), **Pickups Matrix** EQ, **Bass/Treble/Tone** filters, **Convolution Reverb**, and a bounded **Acoustic Feedback Loop**.

---

## System Architecture & Working Logic

### 1. Master Workstation Signal & Tab Isolation Architecture

All three modules (`PANEL`, `EDIT`, `AMP`) feed isolated audio buses into a single shared mastering, metering, and recording pipeline. Switching tabs immediately mutes idle modules and flushes delay/reverb tails so zero audio bleeds across workspaces.

```mermaid
flowchart LR
    subgraph SOURCES ["Isolated Workstation Modules"]
        P["[ PANEL ] Sub-Doom Synth<br/>Oscillators + Math Shaper + Pickups + Feedback"]
        E["[ EDIT ] STFT Engine<br/>48 kHz Spectral Resynthesis Playback"]
        A["[ AMP ] Live Hardware Stack<br/>Audio Input -> Gate -> Preamp -> Tone -> Cab IR"]
    end

    subgraph BUSES ["Mutually Exclusive Tab Buses"]
        PB["PANEL Bus"]
        EB["EDIT Bus"]
        AB["AMP Bus"]
    end

    subgraph MASTER ["Shared Master & Analysis Chain"]
        MG["Master Gain"]
        CL["Compressor / Limiter"]
        OV["Output Volume"]
        AN["Spectrum Analyzer (FFT 4096)"]
        SP["Stereo Splitter (L/R)"]
        RD["Recording Stream"]
        SPK["Speakers / Headphones"]
    end

    subgraph OUTPUTS ["Real-Time Renderers & Exporters"]
        CV["Main Display (60 FPS)<br/>Chladni / Portal / Waterfall / CRT / EDIT Spec"]
        OSC["Oscilloscope Bar<br/>Time-Domain y(t) + Synesthesia Color"]
        VU["Analog VU + LUFS / Crest"]
        REC["REC VID / REC AUD / REC SPEC / REC SURFACE"]
    end

    P --> PB --> MG
    E --> EB --> MG
    A --> AB --> MG
    MG --> CL --> OV
    OV --> SPK
    OV --> AN --> CV
    OV --> SP --> OSC
    AN --> VU
    OV --> RD --> REC
```

### 2. `EDIT` Tab: Progressive STFT / ISTFT & Blank-Canvas Synthesis Pipeline

The `EDIT` workstation runs a built-in Complex FFT/IFFT engine (`1024 / 2048 / 4096 / 8192` window sizes with overlap-add resynthesis).

```mermaid
flowchart TD
    IN{"Source Mode"}
    IN -->|"File Loaded"| PROG["Progressive Chunked STFT<br/>(Left-to-Right Real-Time Spectrogram Render)"]
    IN -->|"Blank Canvas (1-120s)"| BLANK["Empty Playable Spectral Matrix"]

    PROG --> LUT["23-Palette Color Mapping<br/>+ Log Spectral Centroid Tone (100-4500 Hz)"]
    BLANK --> LUT

    LUT --> TOOLS{"Active Tool"}
    TOOLS -->|"INST / NORM / HARM / CLONE / SURGERY"| MUT["Modify Time-Frequency Bins<br/>+ Push 15-Level Undo Snapshot"]
    TOOLS -->|"POINTER [9]"| SEEK["Non-Destructive Seek / Inspect / Cue Pins<br/>(Zero Audio Changes)"]

    MUT --> ISTFT["Fast Windowed Resynthesis (<50 ms)<br/>Updates Only Painted Time Range"]
    ISTFT --> BUF["Live Editable Audio Buffer"]
```

### 3. `AMP` Tab: Real-Time Low-Latency Hardware Guitar DSP Chain

```mermaid
flowchart LR
    MIC["Raw Hardware Input<br/>(Browser Speech Processing Disabled)"] --> ROUTER["Channel Router<br/>CH1 Mono / CH2 Mono / Stereo"]
    ROUTER --> TRIM["In Trim (-12 to +24 dB)"]
    TRIM --> GATE["Envelope Noise Gate<br/>(Threshold & Release)"]
    GATE --> PRE["Pre-Gain + Tube Bias + Bright<br/>Voicing / Math Kernel f(x)"]
    PRE --> TONE["4-Band Tone Stack<br/>Bass / Mid / Treble / Presence"]
    TONE --> SAG["Power Amp Sag Compressor"]
    SAG --> CAB["Cabinet IR Simulator<br/>4x12 / 2x12 / 8x10 / 1x15 / Bypass"]
    CAB --> AXIS["Mic Axis Filter (On/Off)"]
    AXIS --> FX["Stereo Delay & Amp Reverb"]
    FX --> BUS["AMP Output -> Visualizers"]
```

---

## Core Logic & Prioritization Tables

### Table 1: Tab Isolation & Audio Lifecycle Logic

| Active Tab | Outgoing Audio State | Active Bus | Main Display | `PANEL` Visual Mode on Return |
| :--- | :--- | :--- | :--- | :--- |
| **`PANEL`** | Stops `EDIT` playback & `AMP` live input; flushes delays/reverb | `PANEL` active (`EDIT`/`AMP` muted) | `Chladni` / `Portal` / `Waterfall` / `CRT` | Resets to `[1] Chladni Sand Plate` |
| **`EDIT`** | Silences `PANEL` synth/drone/feedback & `AMP` input | `EDIT` active (`PANEL`/`AMP` muted) | Interactive STFT Spectrogram + Overlays | N/A |
| **`AMP`** | Silences `PANEL` synth, `UPLOAD`, `MIC`, and `EDIT` playback | `AMP` active (`PANEL`/`EDIT` muted) | `Chladni` / `Portal` / `Waterfall` / `CRT` driven by live guitar | N/A |

### Table 2: `PANEL` Input Source Mutual Exclusion Logic

| Input Mode | Synth Keyboard / Touch & Mouse Y-Glide | DSP Drone / Harmonic / Feedback | Footer Player Bar | Canvas HUD Hz Source |
| :--- | :--- | :--- | :--- | :--- |
| **Synth** (Default) | Active (`20 Hz – 20 kHz`) | Enabled & Controllable | Hidden | Active oscillator pitch |
| **`UPLOAD`** | Locked (panel controls disabled) | Forced OFF | Visible (Seek, Vol `0–100`, A-B Loop, Speed) | Dominant frequency peak |
| **`MIC`** | Locked (panel controls disabled) | Forced OFF | Hidden | Dominant frequency peak |

### Table 3: `EDIT` Context & `CLEAR DRAW` Guard Logic

| Canvas Mode | `[1]` Tool Slot Behavior | Drawing State | `CLEAR DRAW` Visual Look | `CLEAR DRAW` Action on Click |
| :--- | :--- | :--- | :--- | :--- |
| **Blank Canvas** | `[1] INST` (10 Acoustic Instruments) | Active whenever any stroke is drawn | Always normal active appearance | Saves Undo step; clears all drawn strokes & audio |
| **File Loaded** | `[1] CLONE` (Spectral Timbre Clone) | Locked for `CLEAR DRAW` | Always normal active appearance | Inactive (never wipes loaded audio spectrogram) |

### Table 4: System Performance & Reliability Priorities

| Priority | Subsystem | Mechanism | Benefit |
| :--- | :--- | :--- | :--- |
| **P0 (Critical)** | Tab Audio Isolation | Immediate bus mute + delay/reverb tail flush on switch | Prevents feedback runaway or cross-tab audio bleed. |
| **P0 (Critical)** | Non-Blocking STFT Analysis | Progressive chunked spectrogram loading | Keeps UI responsive while drawing spectrogram left-to-right. |
| **P1 (High)** | Spectrogram Render Speed | Precomputed 23-palette color lookup + cached static overlays | Smooth 60 FPS cursor, playhead, and zoom/pan interaction. |
| **P1 (High)** | Fast Brush Resynthesis | Windowed resynthesis around painted region (`<50 ms`) | Instant audio feedback after each stroke without full rebuild. |
| **P2 (Medium)** | WebM Seekability Fix | Duration metadata patching on `REC VID` stop | Exported `.webm` videos scrub cleanly in media players and editors. |
| **P2 (Medium)** | Acoustic Instrument Realism | Formant resonators, breath/rosin noise, harmonic decay, vibrato | Natural instrument timbres instead of pure synthetic beeps. |

---

## Complete User Guide: Every Panel & Every Button

### Global Header & Canvas Controls (All Tabs)

| Control | Location | Function |
| :--- | :--- | :--- |
| **`[ PANEL ]`** / **`[ EDIT ]`** / **`[ AMP ]`** | Top of Control Frame | Switches between the Sub-Doom Synth, STFT Spectral Editor, and Live Hardware Amp. |
| **`[ ? INFO ]`** | Header Strip | Opens the technical module manual and shortcut legend for the active tab. |
| **Ignite Overlay (`IGNITE`)** | Startup Screen | Unlocks audio engine on first user gesture and starts initial drone swell. |
| **Main Display Canvas** | Right (Desktop) / Top (Mobile) | Displays real-time visualizers (`PANEL`/`AMP`) or interactive spectrogram (`EDIT`). |
| **Bottom Oscilloscope Bar** | Bottom of Canvas | Live waveform $y(t)$ with peak-to-peak `Vpp` readout; in `EDIT`, colored by active playhead tone (white when idle). |

---

### Tab 1: `[ PANEL ]` — Sub-Doom Synthesizer & Mathematical Waveshaper

#### 1. Chromatic Keyboard `[A-J]`
- **Octave Buttons (`O0` – `10`):** Selects base octave from `0` to `10`. Unreachable notes outside `20 Hz – 20,000 Hz` are automatically marked unreachable.
- **12 Note Keys (`C` – `B`):** Clickable piano keys mapped to keyboard keys `A, W, S, E, D, F, T, G, Y, H, U, J`.
- **Pitch Banner & Tuning Needle:** Displays exact frequency (`Hz`), MIDI note label, and cents deviation.
- **Canvas Y-Glide & Wheel:** Drag vertically on the canvas (desktop or mobile touch) for continuous `20 Hz – 20 kHz` pitch glide; scroll mouse wheel to sweep Tone LPF (`0–100`) and synesthetic color.

#### 2. Pickups Matrix
- **`BRIDGE` / `NECK` / `BOTH` / `SPLIT`:** Emulates dual-humbucker and split-coil pickup filtering curves with live coil activation LEDs.

#### 3. Analog Matrix & Pluggable FX
- **8 Rotary Knobs (Drag vertically):**
  - `Volume` (`0–100%`): Master output level.
  - `Master` (`0–200%`): Pre-shaper drive gain.
  - `Distort` (`0–200%`): Waveshaper saturation intensity.
  - `Tone` (`0–100`): Low-pass filter cutoff (`200 Hz – 18 kHz`) and synesthetic hue control.
  - `Bass` (`-15` to `+15 dB`): Low-shelf EQ.
  - `Treble` (`-15` to `+15 dB`): High-shelf EQ.
  - `Reverb` (`0–100%`): Convolution hall reverb wet mix.
  - `Feedback` (`0–100%`): Bounded acoustic resonator loop gain.
- **`DRONE: OFF/ON`:** Latches continuous synth sustain without holding mouse/key.
- **`HARMONIC: OFF/ON`:** Engages high-octave pinch harmonic flageolet squeal.
- **`FEEDBACK: ON/OFF`:** Toggles the bandpass-filtered feedback delay resonator.
- **`+ FX`:** Opens the custom FX injector modal to add runtime knobs and switches (with per-FX `×` removal).

#### 4. Preset Bank
- **Name Field + `SAVE`:** Saves current synth parameters, math equation, and pickup mode locally in your browser.
- **Dropdown + `×`:** Loads or deletes saved presets.
- **`EXP` / `IMP`:** Exports or imports the preset bank as `.json`.

#### 5. Math Wave-Shaper `f(x)`
- **Equation Input:** Evaluates custom algebraic transfer functions (supports `x, sin, cos, tan, tanh, abs, sign, sqrt, pow, pi, e`) with live curve preview.
- **Preset Equations:** `Tube Sat`, `Cubic Fuzz`, `Sine Fold`, `Hard Tan`, `Rectified`, `Doom Tanh`.

#### 6. Visual Mode
- **`[1] Chladni Sand Plate`:** Acoustic nodal particle simulation reacting to frequency and RMS energy.
- **`[2] Sand Portal Tunnel`:** Symmetric radial-spiral tunnel with single-color synesthetic depth and scroll-triggered radial color sweep.
- **`[3] Waterfall`:** Scrolling real-time spectrogram (`100 Hz – 4500 Hz` centroid color).
- **`[4] CRT Lissajous` + `GONI: OFF/ON`:** Sharp-corner vector oscilloscope (XY Lissajous or `GONI: ON` stereo goniometer).

---

### Tab 2: `[ EDIT ]` — Interactive STFT Spectral Surgery & Acoustic Synthesis

#### 1. Spectral Source & Transport
- **`LOAD AUDIO FILE`:** Loads any audio file and runs progressive left-to-right STFT analysis.
- **`NEW BLANK` + Duration Box (`1–120 s`):** Creates an empty playable STFT canvas of the typed duration (`Enter` or click `NEW BLANK`).
- **`EXPORT WAV`:** Encodes the current edited/synthesized spectrogram into a 16-bit PCM `.wav` download.
- **`PLAY / PAUSE`** *(or `Spacebar`)*: Starts/pauses `EDIT` buffer playback.
- **`LOOP: OFF/ON`:** Loops playback (or A–B loop points).
- **`BYPASS EDITS`:** Instant A/B comparison against original unedited audio.
- **`CLEAR DRAW`:** Clears all painted strokes on a blank canvas (visually active at all times; functionally active only in Blank Canvas mode when a drawing exists).
- **`UNDO` / `REDO`:** 15-level spectral magnitude history stack.
- **`FULL REBUILD`:** Forces complete full-track overlap-add ISTFT resynthesis.

#### 2. Spectrogram Depth & Visuals
- **`LINEAR` / `LOG (20Hz)`:** Switches vertical frequency axis between linear and logarithmic (`20 Hz – Nyquist`).
- **`1:1 RESET`:** Resets time (`T-ZM`) and frequency (`F-ZM`) zoom to `1.0x`.
- **`T-ZM` (`1x–100x`) & `F-ZM` (`1x–32x`):** Independent horizontal time and vertical frequency magnification sliders.
- **Palette Selector (23 Colormaps):** `Synesthesia (Tone)`, `RX Magma`, `Inferno`, `Plasma`, `Viridis`, `Cividis`, `Turbo Spectrum`, `Cubehelix`, `RX Amber Studio`, `Thermal Gold`, `Sonic Cobalt-Gold`, `Deep Sonar`, `Phosphor Green`, `Amber P3 CRT`, `Mono CRT`, `X-Ray Bone`, `FLIR Ironbow`, `Crimson Lab`, `Ultraviolet`, `Copperplate`, `Acid Neon`, `Cyber Magenta-Cyan`, `Solar Flare`.
- **FFT Selector (`1024 / 2048 / 4096 / 8192`) + `RE-FFT`:** Changes time/frequency resolution and re-analyzes the loaded audio.
- **Display Knobs:** `Floor dB` (`-120` to `-45 dB`), `Ceil dB` (`-45` to `0 dB`), `Gamma` (`0.40–2.20`).
- **Overlay Toggles:** `WAVE: ON/OFF` (top waveform strip), `dB: ON/OFF` (right colorbar), `HARM: OFF/ON` (cursor $2f_0..5f_0$ overtone guides), `GRID: ON/OFF` (frequency/note/time grid).

#### 3. Spectral Surgery & Synthesis Tools
- **`[1] INST` / `[1] CLONE`:**
  - *Blank Canvas:* Physics-calibrated acoustic instrument synthesizer (`01. Concert Flute`, `02. Oboe`, `03. Violin`, `04. Cello`, `05. Acoustic Guitar`, `06. Electric Guitar`, `07. Bass Guitar`, `08. Synthesizer`, `09. Custom Jarr Panel`, `10. Drum Kit`) across full `20 Hz – 20 kHz` with dashed `SAFE MIN / SAFE MAX` register guides.
  - *Loaded File:* Spectral Timbre Clone (`Alt+Click` or `SAMPLE TIMBRE` to extract harmonics + breath/bow noise floor from the audio).
- **`[2] NORM`:** Pure brush painting at cursor frequency/time.
- **`[3] HARM`:** Harmonic brush painting fundamental + overtones (respects `Brush Tone` spectral tilt and `HARM SNAP`).
- **`[4] ERASE`:** Surgically zeroes spectral magnitudes under the brush.
- **`[5] ATTEN`:** Reduces magnitudes by `Atten dB` (`-3` to `-48 dB`).
- **`[6] TINT`:** Shifts spectral tilt/brightness toward `Brush Tone` (`0–100`).
- **`[7] DIRT`:** Corrupts bins using `SCATTER` (phase randomization), `CRUSH` (bin quantization), or `DRIFT` (frequency jitter).
- **`[8] BOX` (Marquee):** Drag a rectangle to apply `SOLO BOX`, `MUTE BOX`, `RE-TINT BOX`, or `DIRTIFY BOX`.
- **`[9] POINT` (Pointer) + `CLR PINS`:** Non-destructive inspection crosshair (`Hz / Note / dB / Time`), left-drag playhead scrubbing, double-click numbered Cue Pins (`P1, P2...`), and right-click pin deletion.
- **`USE INST` / `SAMPLE TIMBRE`:** Switches directly to Instrument Synth or samples timbre from marquee/playhead.
- **Brush Selectors & Knobs:** `TIP` (`SOFT`, `HARD`, `H-BAND`, `V-SLASH`), `FILL` (`TONAL`, `AIR`, `SHIMMER`), `DIRT` (`SCATTER`, `CRUSH`, `DRIFT`), `Radius` (`1–120 px`), `Atten dB`, `Brush Int` (`5–100%`), `Feather` (`0–100%`), `Brush Tone` (`0–100` with live swatch), `PHASE: COHERENT/RANDOM`, `HARM SNAP: OFF/ON`.

#### 4. `EDIT` Canvas Navigation Shortcuts
- **Middle-Mouse Button + Drag:** Paper-grab 2D panning when zoomed in.
- **`Ctrl / Alt + Wheel`:** Cursor-centered Time & Frequency zoom.
- **`Shift + Wheel`:** Resize brush radius (`1–120 px`).
- **`Wheel` (Unmodified):** Scroll zoomed viewport or scrub playhead.
- **`Spacebar`:** Play / Pause.

---

### Tab 3: `[ AMP ]` — Real-Time Hardware Amplifier & Cabinet Stack

> **Low-Latency Hardware Checklist:** Use official **ASIO** drivers (Windows) or **CoreAudio** (macOS) at **48 kHz / 64–128 samples**, disable hardware **Direct Monitor** on your interface to avoid dry/wet phase cancellation, and plug into **Input 1 (Hi-Z / INST ON)**.

- **Live Tuner & Telemetry:** Real-time `Hz`, note pill, cents needle, `INPUT CLIP` LED, and `BASE+OUT ms` round-trip latency readout.
- **Hardware Interface & Routing:** `ENGAGE LIVE AMP`, input device selector + `REF` (refresh), channel routing (`CH 1 (L+R)`, `CH 2 (L+R)`, `STEREO (1+2)`).
- **Noise Gate, Spectral Cut Gate & Preamp:** `GATE: ON/OFF` amplitude gate, interactive **Spectral Cut Gate** box (drag top/bottom white bars to slice out high/low frequencies in both audio and visualizers + `RESET`), 12 Amp Voicings (`SUNN MODEL T (DOOM)`, `MATAMP GT120 (SLUDGE)`, `ORANGE OR120 (FUZZ BRIT)`, `JCM800 (BRIT CRUNCH)`, `1959 PLEXI (CLASSIC LEAD)`, `TWIN REVERB (CLEAN)`, `VOX AC30 (CHIME)`, `DUAL RECTIFIER (WALL)`, `5150 (MODERN GAIN)`, `HM-2 CHAINSAW (SWEDISH)`, `AMPEG SVT (BASS MONOLITH)`, `MATH KERNEL f(x)`), and knobs (`In Trim`, `Gate Thr`, `Gate Rel`, `Pre-Gain`, `Tube Bias`, `Amp Mast`, `Bass`, `Mid`).
- **Tone, Cabinet IR & Stereo FX:** `ON-AXIS / OFF-AXIS` mic switch, 14 built-in physical Cabinet IRs (`4x12` Vintage 30 / Greenback / Recto / Sunn O))), `2x12` Open Back / Jazz Chorus / Alnico Blue, `1x12` Tweed / Studio, `8x10` Sub Monolith, `1x15` Doom Bass, `2x15` Sunn Bassman, `4x10` Tweed Bassman, `Direct DI Box`) + `LOAD IR` (custom `.wav` Impulse Response loader) + `CAB: BYPASS`, knobs (`Treble`, `Presence`, `Pwr Sag`, `Dly ms`, `Dly FB`, `Dly Mix`, `Amp Rev`), and active-highlighted live visualizer switcher (`CHL`, `PRT`, `WTF`, `CRT`).
- **Amp Preset Bank:** 20 factory presets + custom naming (`SAVE`, `DEL`, `EXP`, `IMP` `.json`).

---

## Shared Footer: Metering, Transport & Recorders (All Tabs)

- **VU Meter:** Peak bar (`-40` to `+3 dB`), `LUFS`, and `CREST` factor telemetry.
- **Uploaded / Edit Player Bar:** Track filename, `PLAY/PAUSE`, seek bar, timestamp, `MUTE`, `VOL: 0–100`, `A` / `B` / `CLR` loop markers, and playback speed (`0.5x – 2.0x`).
- **Capture Controls Bar (6 Equal-Sized Buttons):**
  - **`REC SURFACE`:** Records live FFT frames and exports a high-resolution **3D Spectrum Surface** `.jpg`.
  - **`REC SPEC`:** Records live FFT frames and exports a high-resolution **Spectrogram Sheet** `.jpg` with peak `Hz`, peak `dB`, `BPM`, note, and predicted genre classification.
  - **`REC VID`:** Captures the main visualizer + oscilloscope + HUD (`60 FPS`) muxed with master audio, with seekable duration metadata.
  - **`REC AUD`:** Records high-quality master audio and exports `.wav` / `.webm` audio.
  - **`UPLOAD` / `RESET`:** Loads local audio into `PANEL` visualizers (`RESET` restores synth mode).
  - **`MIC`:** Routes live microphone input into `PANEL` visualizers with automatic synth/feedback lockout.
