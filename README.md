# Jarr O)))

**Brutalist WebAudio Sub-Doom Synthesizer, STFT Spectral Surgery Workstation, Real-Time Hardware Amp Stack & Synesthetic Acoustic Laboratory**

> **Live Application:** [https://atesefeyildirim.github.io/Jarr/](https://atesefeyildirim.github.io/Jarr/)

---

## Introduction & Artistic Lineage

**Jarr O)))** is a zero-dependency, single-file WebAudio + HTML5 Canvas audio workstation (`index.html`) built for deep sub-harmonic synthesis, scientific time-frequency surgery, live guitar amplification, and real-time physical/synesthetic visualization.

The architecture, sonic philosophy, and visual austerity of **Jarr O)))** draw direct inspiration from four foundational forces in heavy, mathematical, and electronic music:

| Influence | Conceptual & Sonic Contribution to Jarr O))) |
| :--- | :--- |
| **Sunn O)))** | Monolithic sub-octave drone weight, Model T preamp saturation, `8x10` / `4x12` cabinet air displacement, and self-oscillating acoustic feedback sustain. |
| **Aphex Twin** | Mathematical waveshaping kernels $f(x)$, spectrogram-as-canvas sound synthesis, time-frequency painting, and surgical STFT/ISTFT phase manipulation. |
| **Tool** | Tight harmonic/rhythmic precision, algebraic distortion curves, dynamic transient articulation, and dark resonant midrange authority. |
| **Karlheinz Stockhausen** | *Elektronische Musik* rigor: continuous `20 Hz – 20,000 Hz` frequency sweeps, additive overtone construction, micro-timbral control, and scientific visual notation. |

---

## Visual Showcase (Captured from Jarr O))))

### 3D Spectrum Surface Exports (`REC SURFACE`)

| Harmonic Ridge Surface (`F#2` \| `93.8 Hz` \| `+4.7 dB` \| `84.73s`) | Transient Attack & Decay Mesh (`G#3` \| `210.9 Hz` \| `-12.4 dB` \| `38.64s`) |
| :---: | :---: |
| ![3D Spectrum Surface - Harmonic Ridge](assets/surface-3d-harmonic-ridge.jpg) | ![3D Spectrum Surface - Transient Decay](assets/surface-3d-transient-decay.jpg) |

### High-Resolution Spectrogram Sheets (`REC SPEC`)

| Synesthetic Multi-Stage Sweep (`F#2` \| `149 BPM` \| `85.38s`) | Logarithmic Pitch Glides & Harmonic Guides (`F#5` \| `98 BPM` \| `41.84s`) |
| :---: | :---: |
| ![Spectrogram Sheet - Synesthesia](assets/spectrogram-sheet-synesthesia-01.jpg) | ![Spectrogram Sheet - Harmonic Glides](assets/spectrogram-sheet-harmonic-glides.jpg) |

| Percussive Transients & Decay (`G#3` \| `164 BPM` \| `39.08s`) | Broadband Vertical Strikes (`F#0` \| `111 BPM` \| `104.40s`) |
| :---: | :---: |
| ![Spectrogram Sheet - Transients](assets/spectrogram-sheet-transients.jpg) | ![Spectrogram Sheet - Broadband Strikes](assets/spectrogram-sheet-broadband-strikes.jpg) |

| Rhythmic Metallic FM & Overtone Bursts (`C#3` \| `165 BPM` \| `78.85s`) |
| :---: |
| ![Spectrogram Sheet - FM Bursts](assets/spectrogram-sheet-fm-bursts.jpg) |

---

## System Architecture & Working Logic

### 1. Master Workstation Signal & Tab Isolation Architecture

All three modules (`PANEL`, `EDIT`, `AMP`) feed isolated gain buses into a single shared mastering, metering, and capture pipeline. Switching tabs triggers `hardKillAllTabAudio()` to immediately zero idle buses and flush delay/reverb feedback tails so zero audio bleeds across modules.

```mermaid
flowchart LR
    subgraph SOURCES ["Isolated Workstation Modules"]
        P["[ PANEL ] Sub-Doom Synth<br/>Oscillators + Math Shaper + Pickups + Feedback"]
        E["[ EDIT ] STFT Engine<br/>editPlaybackBuffer (48 kHz ISTFT)"]
        A["[ AMP ] Live Hardware Stack<br/>getUserMedia -> Gate -> Preamp -> Tone -> Cab IR"]
    end

    subgraph BUSES ["Mutually Exclusive Tab Buses"]
        PB["panelOutputBus"]
        EB["editOutputBus"]
        AB["ampOutputBus"]
    end

    subgraph MASTER ["Shared Master & Analysis Chain"]
        MG["masterGainNode"]
        CL["compressorLimiter"]
        OV["outputVolumeNode"]
        AN["analyserNode (FFT 4096)"]
        SP["channelSplitter (L/R)"]
        RD["recordDestNode (MediaStream)"]
        SPK["AudioDestination (Speakers)"]
    end

    subgraph OUTPUTS ["Real-Time Renderers & Exporters"]
        CV["#art-canvas (60 FPS)<br/>Chladni / Portal / Waterfall / CRT / EDIT Spec"]
        OSC["#oscilloscope-canvas<br/>Time-Domain y(t) + Synesthesia Color"]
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

The `EDIT` workstation runs a pure-JavaScript Radix-2 Cooley-Tukey Complex FFT/IFFT engine (`fftSize`: `1024 / 2048 / 4096 / 8192`, `hopSize = fftSize / 4`, periodic Hann window with strict COLA overlap-add normalization).

```mermaid
flowchart TD
    IN{"Source Mode"}
    IN -->|"File Loaded"| PROG["Progressive Chunked STFT<br/>(Left-to-Right Real-Time Canvas Render)"]
    IN -->|"Blank Canvas (1-120s)"| BLANK["Zeroed STFT Matrix<br/>(editMags / editPhases / editDbQuant)"]

    PROG --> LUT["Uint32Array Colormap LUT (23 Palettes)<br/>+ Log Spectral Centroid Tone (100-4500 Hz)"]
    BLANK --> LUT

    LUT --> TOOLS{"Active Tool"}
    TOOLS -->|"INST / NORM / HARM / CLONE / SURGERY"| MUT["Mutate editMags & editPhases<br/>+ Push 15-Level Undo Snapshot"]
    TOOLS -->|"POINTER [9]"| SEEK["Non-Destructive Seek / Inspect / Cue Pins<br/>(Zero Audio Mutation)"]

    MUT --> ISTFT["Windowed Overlap-Add ISTFT (<50 ms)<br/>Splice [minFrame-4 .. maxFrame+4]"]
    ISTFT --> BUF["editPlaybackBuffer -> editOutputBus"]
```

### 3. `AMP` Tab: Real-Time Low-Latency Hardware Guitar DSP Chain

```mermaid
flowchart LR
    MIC["getUserMedia (Raw Audio)<br/>EC=off, NS=off, AGC=off"] --> ROUTER["ChannelSplitter / Merger<br/>CH1 Mono / CH2 Mono / Stereo"]
    ROUTER --> TRIM["In Trim (-12 to +24 dB)"]
    TRIM --> GATE["RMS Envelope Noise Gate<br/>(Threshold & Release)"]
    GATE --> PRE["Pre-Gain + Tube Bias + Bright<br/>Voicing / Math Kernel f(x)"]
    PRE --> TONE["4-Band Tone Stack<br/>Bass / Mid / Treble / Presence"]
    TONE --> SAG["Power Amp Sag Compressor"]
    SAG --> CAB["Convolver Cabinet IR<br/>4x12 / 2x12 / 8x10 / 1x15 / Bypass"]
    CAB --> AXIS["Mic Axis Filter (On/Off)"]
    AXIS --> FX["Stereo Delay & Amp Reverb"]
    FX --> BUS["ampOutputBus -> Visualizers"]
```

---

## Core Logic & Prioritization Tables

### Table 1: Tab Isolation & Audio Lifecycle Logic

| Active Tab | Outgoing Audio State | Incoming Bus Gain | `#art-canvas` Pipeline | `PANEL` Visual Mode on Return |
| :--- | :--- | :--- | :--- | :--- |
| **`PANEL`** | Kills `EDIT` playback & `AMP` `MediaStream` tracks; flushes delays/reverb | `panelOutputBus = 1.0`, `edit/amp = 0.0` | `Chladni` / `Portal` / `Waterfall` / `CRT` | Resets to `[1] Chladni Sand Plate` |
| **`EDIT`** | Silences `droneGainNode`, `pinchGainNode`, `feedbackGainNode`, `AMP` | `editOutputBus = 1.0`, `panel/amp = 0.0` | Interactive STFT Spectrogram + Overlays | N/A |
| **`AMP`** | Silences `PANEL` synth, `UPLOAD` player, `MIC`, and `EDIT` playback | `ampOutputBus = 1.0`, `panel/edit = 0.0` | `Chladni` / `Portal` / `Waterfall` / `CRT` driven by live guitar | N/A |

### Table 2: `PANEL` Input Source Mutual Exclusion Logic

| Input Mode (`inputSourceMode`) | Synth Keyboard / Mouse Y-Glide | DSP Drone / Harmonic / Feedback | Footer Player Bar | Canvas HUD Hz Source |
| :--- | :--- | :--- | :--- | :--- |
| **`synth`** (Default) | Active (`20 Hz – 20 kHz`) | Enabled & Controllable | Hidden | Active oscillator pitch |
| **`upload`** (`UPLOAD`) | Locked (panel controls disabled) | Forced OFF (`drone=false`, `fb=0`) | Visible (Seek, Vol `0–100`, A-B Loop, Speed) | Dominant FFT peak bin |
| **`mic`** (`MIC`) | Locked (panel controls disabled) | Forced OFF (`drone=false`, `fb=0`) | Hidden | Dominant FFT peak bin |

### Table 3: `EDIT` Context & `CLEAR DRAW` Guard Logic

| `editIsBlankMode` | `[1]` Tool Slot Behavior | `editHasDrawing` Condition | `CLEAR DRAW` Button Look | `CLEAR DRAW` Action on Click |
| :--- | :--- | :--- | :--- | :--- |
| **`true`** (Blank Canvas) | `[1] INST` (10 Physics-Calibrated Instruments) | `true` if any bin differs from `0` | Always active visual appearance | Pushes Undo snapshot; clears all drawn bins & audio buffer |
| **`false`** (File Loaded) | `[1] CLONE` (Spectral Timbre Clone) | Ignored for `CLEAR DRAW` (`disabled`) | Always active visual appearance | Locked (never alters or wipes loaded audio spectrogram) |

### Table 4: Engineering & Runtime Prioritization Matrix

| Priority | Subsystem | Mechanism / Invariant | Purpose |
| :--- | :--- | :--- | :--- |
| **P0 (Critical)** | Tab Audio Isolation | `cancelScheduledValues` + `setValueAtTime(0)` + delay node rebuild | Guarantees zero feedback runaway or cross-tab reverb bleed. |
| **P0 (Critical)** | Non-Blocking STFT Analysis | Chunked `requestAnimationFrame` batches (`20–48` frames/tick) | Keeps UI responsive and renders spectrogram live left-to-right. |
| **P1 (High)** | Spectrogram Render Speed | `Uint32Array` precomputed colormap LUT + `editOverlayCacheCanvas` | Eliminates per-frame GC churn; enables 60 FPS cursor & playhead overlay. |
| **P1 (High)** | Fast Brush Resynthesis | Windowed overlap-add ISTFT `[minFrame-4 .. maxFrame+4]` | Updates edited audio in `<50 ms` on `pointerup` without full-track rebuild. |
| **P2 (Medium)** | WebM Seekability Fix | EBML `Duration` / `SeekHead` metadata patching on `REC VID` stop | Ensures exported `.webm` recordings scrub cleanly in editors and players. |
| **P2 (Medium)** | Acoustic Instrument Realism | Formant resonators, HNR air/rosin noise, harmonic decay $\tau_h$, vibrato | Prevents "laser beep" artifacts during blank-canvas spectral painting. |

---

## Complete User Guide: Every Panel & Every Button

### Global Header & Canvas Controls (All Tabs)

| Control | Location | Function |
| :--- | :--- | :--- |
| **`[ PANEL ]`** / **`[ EDIT ]`** / **`[ AMP ]`** | Top of `.panel-frame` | Switches between the Sub-Doom Synth, STFT Spectral Editor, and Live Hardware Amp. |
| **`[ ? INFO ]`** | `.panel-header-strip` | Opens the technical module manual and shortcut legend for the active tab. |
| **Ignite Modal (`CLICK TO IGNITE`)** | Startup overlay | Unlocks WebAudio `AudioContext` on first user gesture. |
| **Right Canvas (`#art-canvas`)** | Right viewport | Displays real-time visualizers (`PANEL`/`AMP`) or interactive spectrogram (`EDIT`). |
| **Bottom Oscilloscope (`#oscilloscope-canvas`)** | Bottom of canvas | Live waveform $y(t)$ with peak-to-peak `Vpp` readout; in `EDIT`, colored by active playhead tone (white when idle). |

---

### Tab 1: `[ PANEL ]` — Sub-Doom Synthesizer & Mathematical Waveshaper

#### 1. Chromatic Keyboard `[A-J]`
- **Octave Buttons (`O0` – `10`):** Selects base octave from `0` to `10`. Unreachable notes outside `20 Hz – 20,000 Hz` are automatically marked unreachable.
- **12 Note Keys (`C` – `B`):** Clickable piano keys mapped to keyboard keys `A, W, S, E, D, F, T, G, Y, H, U, J`.
- **Pitch Banner & Tuning Needle:** Displays exact frequency (`Hz`), MIDI note label, and cents deviation.
- **Canvas Y-Glide & Wheel:** Move mouse vertically on `#art-canvas` (while holding left click or `DRONE: ON`) for continuous `20 Hz – 20 kHz` pitch glide; scroll mouse wheel to sweep Tone LPF (`0–100`) and synesthetic color.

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
- **`+ FX` (`#btn-open-fx-box`):** Opens the live `JarrEffects` code injector modal to register custom runtime knobs and switches (with per-FX `×` removal).

#### 4. Preset Bank
- **Name Field + `SAVE`:** Saves current synth parameters, math equation, and pickup mode to `localStorage`.
- **Dropdown + `×`:** Loads or deletes saved presets.
- **`EXP` / `IMP`:** Exports or imports the preset bank as `.json`.

#### 5. Math Wave-Shaper `f(x)`
- **Equation Input (`#math-equation`):** Evaluates custom algebraic transfer functions (supports `x, sin, cos, tan, tanh, abs, sign, sqrt, pow, pi, e`) with live curve preview.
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
- **Noise Gate & Preamp:** `GATE: ON/OFF`, Voicing (`SUNN MODEL T (DOOM)`, `JCM800 (BRIT CRUNCH)`, `TWIN REVERB (CLEAN)`, `5150 (MODERN GAIN)`, `MATH KERNEL f(x)`), `BRIGHT` switch, and knobs (`In Trim`, `Gate Thr`, `Gate Rel`, `Pre-Gain`, `Tube Bias`, `Amp Mast`, `Bass`, `Mid`).
- **Tone, Cabinet IR & Stereo FX:** `ON-AXIS / OFF-AXIS` mic switch, synthesized physical Cabinet IRs (`4x12 VINTAGE 30`, `2x12 OPEN BACK`, `8x10 SUB MONOLITH`, `1x15 DOOM BASS`, `CAB BYPASS`), knobs (`Treble`, `Presence`, `Pwr Sag`, `Dly ms`, `Dly FB`, `Dly Mix`, `Amp Rev`), and live visualizer switcher (`CHL`, `PRT`, `WTF`, `CRT`).
- **Amp Preset Bank:** 20 factory presets + custom naming (`SAVE`, `DEL`, `EXP`, `IMP` `.json`).

---

## Shared Footer: Metering, Transport & Recorders (All Tabs)

- **VU Meter:** Peak bar (`-40` to `+3 dB`), `LUFS`, and `CREST` factor telemetry.
- **Uploaded / Edit Player Bar:** Track filename, `PLAY/PAUSE`, seek bar, timestamp, `MUTE`, `VOL: 0–100`, `A` / `B` / `CLR` loop markers, and playback speed (`0.5x – 2.0x`).
- **Capture Controls Bar (6 Equal-Sized Buttons):**
  - **`REC SURFACE`:** Records live FFT frames and exports a high-resolution **3D Spectrum Surface** `.jpg`.
  - **`REC SPEC`:** Records live FFT frames and exports a high-resolution **Spectrogram Sheet** `.jpg` with peak `Hz`, peak `dB`, `BPM`, note, and predicted genre classification.
  - **`REC VID`:** Captures `#art-canvas` + `#oscilloscope-canvas` + HUD (`60 FPS`) muxed with master audio, patching WebM duration metadata for reliable seeking.
  - **`REC AUD`:** Records high-quality master audio and exports `.wav` / `.webm` audio.
  - **`UPLOAD` / `RESET`:** Loads local audio into `PANEL` visualizers (`RESET` restores synth mode).
  - **`MIC`:** Routes live microphone input into `PANEL` visualizers with automatic synth/feedback lockout.
