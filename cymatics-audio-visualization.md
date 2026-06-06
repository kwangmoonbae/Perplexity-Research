# Audio Visualization & Cymatics: Science, Art, and Building Your Own

## Executive Summary

Cymatics is the science of making sound visible — transforming invisible pressure waves into geometric, often breathtaking physical patterns. From the sand figures of Ernst Chladni in 1787 to real-time 3D digital simulations driven by FFT algorithms, the field spans physics, mathematics, art installation, and game development. This report covers the full arc: the physics underpinning cymatics, every major visualization technique from analog to digital, the mathematical language of standing waves, the history and key figures, existing tools and open-source code, and a practical, staged roadmap for building your own cymatic system — from a £20 DIY rig to a real-time interactive Godot/Python visualizer.

---

## 1. What Cymatics Actually Is

Cymatics is the study of visible sound and vibration — a subset of modal vibrational phenomena. The word derives from the ancient Greek *kyma* (κῦμα), meaning wave, and was formally named and defined as a scientific field by Swiss physician and natural scientist **Hans Jenny (1904–1972)**. The core observation is this: when a medium (sand, powder, water, cornstarch) sits on a vibrating surface and that surface is driven at certain resonant frequencies, the medium does not scatter randomly — it forms ordered, geometrically precise patterns.

These patterns are **not the visual shape of the frequency itself**. Rather, they are the *resonant modes* of the medium being excited by that frequency. Change the size of the plate, the type of material on it, the shape of the dish, or the viscosity of the fluid, and you get different patterns at the same frequency. The pattern reflects a collaboration between the driving frequency and the physical properties of the medium.

> *"This is not an unregulated chaos; it is a dynamic but ordered pattern."* — Hans Jenny

---

## 2. Historical Foundations

### Robert Hooke and Ernst Chladni

The origin predates Jenny by nearly two centuries. On **8 July 1680**, English polymath Robert Hooke ran a violin bow along the edge of a flour-dusted glass plate and observed the flour organizing into nodal patterns. A century later, German physicist and musician **Ernst Chladni (1756–1827)** systematized the phenomenon using sand-strewn brass plates and a violin bow, producing the first catalog of standing wave patterns now known as *Chladni figures* or *Chladni patterns*. His seminal work *Die Akustik* was published in 1802.

Chladni figures occur because the plate vibrates at one of its natural resonance frequencies, creating **standing waves** with fixed nodal lines (regions of zero displacement). Sand migrates away from antinodes (maximum vibration) and collects at nodal lines (minimum vibration), rendering the wave geometry visible.

### Hans Jenny's Tonoscope

Jenny elevated cymatics from a lecture-hall trick to a serious scientific discipline. He invented the **tonoscope** — a device using laboratory-grown piezoelectric crystals hooked to amplifiers and frequency generators to drive steel plates with far greater precision and repeatability than a violin bow. Jenny spread lycopodium spores across a 60 cm black drum membrane; by singing through a cardboard tube, he caused the membrane to form complex Chladni patterns — low tones producing simple shapes, higher tones producing intricate, mandala-like geometries. He documented everything in two volumes of *Cymatics: A Study of Wave Phenomena* in 1967 and 1972.

### The CymaScope and Modern Research

The contemporary development of cymatics research is anchored in the **CymaScope**, a precision instrument developed by acoustics researcher John Stuart Reid that uses the surface tension of water (rather than powder) as its imaging medium. Water surface tension reveals finer geometric detail than powders, and captures some 3D information in the wave geometry. German researcher and photographer **Alexander Lauterwasser** has used similar techniques to capture extraordinary images of water surfaces responding to music by Beethoven, Stockhausen, and overtone singing, published in *Wasser Klang Bilder* (2002).

---

## 3. The Physics: How Sound Becomes Geometry

### Sound as Spherical Propagation

Sound in air is not a simple longitudinal wave — it is a spherical pressure emanation expanding from its source, its surface in radial oscillation. Every atom and molecule in its path carries the full informational content of the original sound (frequency, amplitude, phase), making sound quasi-holographic in nature. When this energy encounters a physical membrane or plate, it converts into a **transverse wave** (the surface moves perpendicular to the incoming energy direction).

### Standing Waves and Resonant Modes

A rigid plate has a set of natural resonance frequencies, analogous to the harmonics of a string. When driven at one of these frequencies, incident and reflected waves constructively interfere to create **standing waves** — patterns frozen in space with fixed nodal lines and antinodal regions.

**For a rectangular membrane**, the eigenmodes take the form:

```
u_mn(x, y, t) = sin(mπx/Lx) · sin(nπy/Ly) · cos(ω_mn · t)
```

where m and n are the mode numbers and ω_mn is the resonant angular frequency for that mode.

**For a circular membrane** (like a drum head), the math requires cylindrical coordinates and the solutions involve **Bessel functions** J_m:

```
u_mn(r, θ, t) = (A·cos(c·λ_mn·t) + B·sin(c·λ_mn·t)) · J_m(λ_mn·r) · (C·cos(mθ) + D·sin(mθ))
```

where λ_mn are the zeros of the Bessel function J_m. The integer m controls angular symmetry (number of nodal diameters) and n controls radial complexity (number of nodal circles). This is exactly why cymatic patterns display radial and bilateral symmetry.

The Chladni figure for any given frequency applied to a square plate can also be approximated by:

```
f(x, y) = a·sin(πnx)·sin(πmy) + b·sin(πmx)·sin(πny)
```

### Frequency and Pattern Complexity

A universal observation: **higher frequencies produce more complex, intricate patterns**. This is because higher frequencies excite higher-order eigenmodes with more nodal lines dividing the surface. A low frequency (50–100 Hz) on a standard Chladni plate might create a simple cross or star shape; 500–1000 Hz will produce an elaborate, lace-like grid.

---

## 4. Cymatic Media and Their Properties

| Medium | Gathers at | Visual Quality | Frequency Range | Notes |
|---|---|---|---|---|
| Fine sand / salt | Nodal lines | Sharp, geometric | 50–2000 Hz | Best for entry-level; easy cleanup |
| Lycopodium powder | Nodal lines | Very sharp, lighter | 50–3000 Hz | Used by Jenny; bounces more than sand |
| Water surface | Antinodes (crests) | Fluid, rippling | 30–500 Hz | Requires waterproof setup; beautiful at low frequencies |
| Cornstarch (oobleck) | Reacts structurally | Dramatic spikes/tendrils | 30–150 Hz | Non-Newtonian; active 3D structures form |
| Ferrofluid | Magnetic nodes | Spiky metallic sculptures | N/A (magnetic driver) | Combines magnets and speaker coils |
| Latex membrane | Nodal lines | Fine-grained | Wide range | Used in CymaScope research |

Water is now the preferred research medium because its surface tension preserves fine geometric detail and reveals subtle 3D information not visible in powder. Ferrofluid is a magnetic liquid that forms dramatic spiky geometries when a magnetic field tied to audio amplitude is introduced.

---

## 5. Digital Audio Visualization: The Analytical Counterpart

Digital visualization transforms the mathematical information of audio signals into visual representations in real time. Physical cymatics shows resonant modes; digital visualization shows spectral content, dynamics, and temporal structure.

### Core Signal Processing Concepts

**Fast Fourier Transform (FFT)** is the foundational algorithm. It converts a time-domain audio signal (amplitude over time) into a frequency-domain representation (amplitude per frequency bin). A standard FFT with 2048 samples at 44,100 Hz gives 1024 frequency bins.

**Energy-based beat detection** improves on raw FFT by tracking the history of signal energy and detecting beats as moments when instantaneous energy E significantly exceeds the rolling average E_avg:

```
E / E_avg - C > 0
```

where C is a sensitivity threshold, optionally replaced by a dynamically computed variance. This enables visualizers to "feel" rhythmic impacts the way a human listener does.

**Spectrograms** plot time on the x-axis, frequency on the y-axis, and energy as colour intensity. Variants include:
- Linear-frequency spectrogram: frequency axis in Hz
- Log-frequency spectrogram: logarithmic frequency axis (matches human pitch perception)
- Mel spectrogram: frequency mapped to the mel perceptual scale (used in ML audio classification)
- Constant-Q transform (CQT): logarithmically spaced bins aligned to musical pitches

**Chromagram** plots the energy of each of the 12 pitch classes (C, C#, D, … B) over time, capturing harmonic and melodic content.

**Tempogram** represents the distribution of musical tempo (in BPM) over time, useful for beat-synchronised visuals.

### Visualization Techniques Overview

| Technique | What It Shows | Best Used For | Tools |
|---|---|---|---|
| Waveform (oscilloscope) | Amplitude vs time | Transient detection, rhythm | Web Audio API, p5.js |
| FFT bar spectrum | Energy per frequency | Real-time EQ / club visuals | Web Audio API, librosa |
| Spectrogram | Frequency energy over time | Detailed sound analysis, ML input | Sonic Visualiser, librosa |
| Chromagram | Harmonic pitch classes | Music theory, chord detection | librosa |
| Tempogram | Rhythmic tempo distribution | BPM analysis | librosa |
| 3D cymatic simulation | Standing wave geometry | Generative art, game visuals | Cymagix, Baryon, p5.js |

---

## 6. Existing Tools and Open-Source Resources

### Physical Cymatics Software

- **[Cymagix](https://github.com/f-asa/Cymagix)** (Python/GitHub): Open-source cymatics wave simulator using Pygame, CuPy, and Matplotlib. Renders real-time 3D surface plots and top-down views. Can save cymatic patterns as images.
- **CymaSense**: Real-time 3D cymatics-based sound visualisation application from Edinburgh Napier University, simulating physical impressions of music in mediums such as water.
- **[Baryon](https://www.reddit.com/r/threejs/comments/1e4jmt1/i_finally_launched_my_3d_cymatic_music_visualizer/)**: Web-based 3D cymatic music visualiser that generates 3D cymatic geometry from live audio input.
- **[Pettaboy Chladni Simulator](https://pettaboy.github.io/cymaticssimulator_chladni)**: Interactive browser tool simulating Chladni plate patterns.
- **[Cymavis](https://cymavis.com/chladni)**: Browser-based interactive simulator with Chladni plate patterns and 3D water surface visualization.

### Audio Analysis and Visualization Libraries

- **[Sonic Visualiser](https://www.sonicvisualiser.org)** (free, open-source, desktop): Professional-grade audio analysis for waveform, spectrogram, chromagram, beat detection, and annotation.
- **librosa** (Python): Standard library for music and audio analysis; handles spectrograms, CQT, chromagrams, tempograms, onset detection.
- **p5.js + p5.sound**: Processing-style JavaScript framework; `p5.FFT` provides `waveform()` and `analyze()` methods for real-time browser visualisation.
- **Hydra + Meyda**: Browser-based live-codeable video synth + audio feature extraction.
- **Web Audio API** (native browser): `AnalyserNode` outputs FFT frequency data and time-domain waveform data in real time.
- **Three.js + WebGL**: For 3D browser-based visualisers combined with the Web Audio API.

### Godot-Specific Tools

Godot 4 has native support via `AudioEffectSpectrumAnalyzer`, which attaches to an audio bus and performs FFT analysis at runtime without affecting audio output. The community library **[godot-fft](https://github.com/tavurth/godot-fft)** provides a GDScript FFT singleton. A complete Godot 4 spectrum analyser shader example is available on [GodotShaders](https://godotshaders.com/shader/spectrum-analyzer/).

---

## 7. Building Your Own Cymatic System

### Stage 1: Minimal Physical Rig (£20–60)

**Components needed:**
- A portable Bluetooth speaker OR any speaker (8 ohm, >5W) with a small amplifier module
- Plastic or glass bowl / petri dish (slightly smaller than speaker diameter)
- Cling film or latex stretched over bowl mouth, secured with rubber bands
- 2–3 teaspoons of fine salt (table salt works; icing sugar, poppy seeds also work)
- Tone generator app (onlinetonegenerator.com, NCH Tone Generator, or any DAW/synth)
- Phone/camera to capture from above

**Build process:**
1. Place the bowl face-up on the speaker cone; silicone-seal the underside of the dish to the speaker cone and allow to dry
2. Stretch cling film tightly over the bowl opening; secure with rubber bands so the surface is taut and flat
3. Spray bowl interior matte black if possible — black background dramatically improves photography
4. Start the amp volume at zero; play a pure sine wave tone at 60–80 Hz and slowly increase volume until patterns form
5. Sweep upward through frequencies (80 Hz → 100 → 120 → 200 → 440 Hz) watching patterns transform at each resonant mode

**Tips:**
- Salt works better than sand for clean nodal lines
- Use as little material as possible — too much powder damps higher modes
- Speaker must be perfectly level and not moving relative to the bench
- Ear defenders advisable at high volumes

**Non-Newtonian fluid variation:** Mix cornstarch and water in a roughly 1:1 ratio by mass to create *oobleck*. At 40–80 Hz, this creates extraordinary 3D finger-like structures that extend and retract in sync with sound.

### Stage 2: Laser Cymatics (£15–40)

Attach a small mirror to a speaker cone, shine a laser pointer at it, and project the reflection onto a wall or ceiling in a darkened room. As the speaker vibrates, the mirror angle changes with the cone movement, tracing Lissajous-like geometric curves in real time. Multiple laser colours layered on different frequency stems of a track, mirrored and composited in post, can generate extraordinary geometric art videos.

### Stage 3: Digital Simulation in Python (free)

For simulating Chladni patterns computationally, Python is the fastest path:

```python
import numpy as np
import matplotlib.pyplot as plt

def chladni(n, m, a=1, b=1, size=512):
    x = np.linspace(0, 1, size)
    y = np.linspace(0, 1, size)
    X, Y = np.meshgrid(x, y)
    Z = a * np.sin(np.pi * n * X) * np.sin(np.pi * m * Y) \
      + b * np.sin(np.pi * m * X) * np.sin(np.pi * n * Y)
    return Z

Z = chladni(n=3, m=5)
plt.imshow(np.abs(Z) < 0.05, cmap='hot')  # shows nodal lines
plt.axis('off')
plt.savefig('chladni_3_5.png', dpi=150)
```

For circular membranes, use `scipy.special.jn_zeros(m, n)` to get the Bessel function zeros:

```python
from scipy import special as sc
alpha_mn = sc.jn_zeros(m=2, nz=3)  # angular mode 2, first 3 radial modes
```

**[Cymagix](https://github.com/f-asa/Cymagix)** (open source) takes this further — GPU-accelerated wave simulation with Pygame for real-time rendering.

### Stage 4: Real-Time Digital Visualizer

**Browser (Web Audio API + Three.js):**

```javascript
const audioCtx = new AudioContext();
const analyser = audioCtx.createAnalyser();
analyser.fftSize = 2048;
const dataArray = new Uint8Array(analyser.frequencyBinCount); // 1024 bins
// In animation loop:
analyser.getByteFrequencyData(dataArray); // update each frame
```

Map `dataArray` values to 3D vertex positions using Three.js `BufferGeometry` to create a live cymatic-style mesh that deforms with audio.

**Godot 4 (GDScript):**

```gdscript
# Step 1: Add AudioEffectSpectrumAnalyzer to Master bus in Audio panel
# Step 2: In script:
var spectrum = AudioServer.get_bus_effect_instance(0, 0) # bus 0, effect 0
var magnitude = spectrum.get_magnitude_for_frequency_range(freq_min, freq_max)
var energy = clamp((60 + linear_to_db(magnitude.length())) / 60, 0, 1)
# Pass energy as shader uniform to distort mesh vertices in real time
```

### Stage 5: Advanced Beat-Driven Cymatic Art

For production-quality audio-reactive visuals, intelligent beat detection per frequency band:

1. Compute per-frame FFT energy E
2. Maintain rolling energy history H of 64 frames
3. Compute `E_avg = (1/64) * sum(H)` and variance V
4. Detect beat when `E / E_avg - C > 0`, C derived from V
5. Apply **peak persistence** (0.25s decay) and cubic easing to smooth the beat signal:

```python
# Peak value decays smoothly over 0.25s after detection
peak = 1 - (t - t_start) / persistence  # linear decay
# Then apply cubic ease:
if x < 0.5:
    smoothed = 4 * x**3
else:
    smoothed = (x - 1) * (2*x - 2)**2 + 1
```

This creates natural, organic visual response — the difference between a visualiser that wiggles to everything and one that genuinely breathes with the music.

---

## 8. Artistic and Therapeutic Dimensions

### Generative Art and Live Performance

- **Nigel Stanford**: *Cymatics* music video (2014) used Chladni plates, ferrofluid, Tesla coils, water dishes, and a Rubens' tube (fire-based standing wave demonstrator)
- **Harry Yeff (Reeps One)**: Builds custom large-scale cymatics rigs driven by his voice for live performance; his *See Sound* installation allows audience members to create voice-driven sound sculptures in real time
- **Baryon** web app and **Hydra + Meyda**: Digital environments where audio content drives 3D geometry in real time, accessible from any browser

### Cymatic Therapy

Cymatic therapy was developed by physician Peter Guy Manners from Jenny's work. The broader field of **vibroacoustic therapy** — using sound waves applied to the body — has a growing clinical evidence base. Instruments such as singing bowls, tuning forks, and gongs are used in sound baths, which have demonstrated measurable effects on autonomic nervous system regulation.

---

## 9. Relevance to Game Development and Sound Design

For Godot-based game development with a sound design background, cymatics and audio visualization offer:

- **In-game audio visualization**: Use `AudioEffectSpectrumAnalyzer` to drive real-time shader effects — enemies that pulse at bass frequency, environments that visually react to ambient music
- **Procedural texture generation**: Chladni patterns as computed textures for floor tiles, UI elements, or environmental geometry — Houdini has a native Chladni Cymatic Patterns Copernicus node
- **Sound design feedback tool**: Real-time spectrogram and chromagram visualization for evaluating synthesised SFX, checking frequency masking, verifying ElevenLabs API output against target spectral profiles
- **Music visualizer for game menus / loading screens**: p5.js, Three.js, or a Godot shader-driven cymatic simulation linked to the game's soundtrack
- **Research and documentation**: Cymatic imagery as visual branding for audio-focused projects and game audio demo reels

---

## 10. Conclusion and Recommended Starting Points

The richest path into cymatics starts physical, then moves into digital simulation to understand the mathematics, and finally into real-time interactive coding for creative and game applications:

1. **This week**: Build a £20 salt-on-cling-film rig; run a tone generator from 60–500 Hz and document the resonant patterns with a phone camera overhead
2. **Within a month**: Run the Chladni Python simulation; explore Cymagix for GPU-accelerated real-time simulation
3. **Ongoing**: Integrate `AudioEffectSpectrumAnalyzer` into a Godot project; build a shader-driven spectrum visualiser; explore beat detection for organic audio-reactive gameplay effects
4. **Advanced**: Design a custom Chladni rig with a mid-range 8-inch speaker, vacuum-formed dish, and overhead camera mount for professional-grade cymatic photography

The mathematics of Bessel functions and the 2D wave equation, the physics of standing waves and resonant modes, and the signal processing of FFT and beat detection are all facets of the same underlying reality: **sound is geometry in motion**.

---

*Research generated by Perplexity AI — June 2026*
