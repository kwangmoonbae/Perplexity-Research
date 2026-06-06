# The Complete Encyclopedia of Audio Visualization: All Techniques, Physical to Digital
## Executive Summary
Audio visualization is one of the richest intersections of physics, mathematics, software engineering, and art. It spans at least **15 distinct categories** — from 250-year-old physical experiments with sand on plates, to real-time 3D GPU shaders, to levitating particles sculpted by ultrasound into holographic mid-air displays. This report is the complete reference: every technique catalogued, explained, and graded for DIY accessibility, with tools and build guides for each. Cymatics is one flavour among many; this document covers them all.

***
## The Master Map: All Audio Visualization Techniques
| # | Category | Core Principle | DIY Difficulty | Best Tool |
|---|---|---|---|---|
| 1 | Cymatics (Chladni / water) | Standing wave resonant modes in physical media | ★★☆ | Tone generator + speaker |
| 2 | Rubens' Tube / Pyroboard | Acoustic standing waves visualized in fire | ★★★★ | Propane + metal tube |
| 3 | Ferrofluid Visualizer | Magnetic fluid sculpted by speaker coil field | ★★★☆ | Arduino + MSGEQ7 + electromagnet |
| 4 | Laser / Mirror Oscilloscope | Speaker-deflected mirror traces Lissajous curves | ★★☆ | Laser pointer + speaker |
| 5 | Plasma Speaker / Corona Arc | Ionized plasma arc driven by audio signal | ★★★★★ | High-voltage flyback circuit |
| 6 | Acoustic Holography (MATD) | Ultrasound levitating beads in 3D space | ★★★★★ | 512-speaker phased array (research only) |
| 7 | Waveform / Oscilloscope Display | Amplitude vs time graph | ★☆☆ | Web Audio API |
| 8 | FFT Frequency Spectrum / Bars | Energy per frequency bin | ★☆☆ | Web Audio API, p5.js |
| 9 | Spectrogram (2D heat map) | Frequency energy over time | ★★☆ | librosa, Sonic Visualiser |
| 10 | Chromagram | Harmonic pitch class energy | ★★☆ | librosa |
| 11 | Lissajous Figures (XY stereo) | Phase relationship between L/R stereo channels | ★☆☆ | Oscilloscope / browser |
| 12 | 3D Particle System (audio-reactive) | FFT data drives GPU particle physics | ★★★☆ | Three.js / TouchDesigner |
| 13 | Raymarching / GLSL Shader | Signed distance fields modulated by FFT | ★★★★ | Shadertoy, ISF, GLSL |
| 14 | Generative Shader Visualizer (MilkDrop-style) | Pixel-warping feedback loops with beat detection | ★★★☆ | projectM, Synesthesia |
| 15 | VR / Immersive Audio Visualization | 3D spatial audio + reactive geometry in headset | ★★★★ | Unity/Unreal + Resonance Audio |
| 16 | Laser Light Show (ILDA/DMX) | Galvanometer mirrors deflect laser beams in sync | ★★★★ | LaserCube + LaserOS |

***
## Category 1: Cymatics — Standing Waves in Physical Media
### What It Is
Cymatics is the visualization of acoustic standing wave resonant modes in a physical medium. The word was coined by Swiss physician Hans Jenny (1904–1972), though the phenomenon was first documented by Robert Hooke in 1680 and systematized by Ernst Chladni around 1787. When a vibrating surface reaches a natural resonant frequency, the medium (sand, salt, water, powder) organizes into geometric nodal patterns — the physical expression of the surface's eigenmodes.[^1][^2][^3][^4]

The mathematical basis involves Bessel functions for circular plates, and sinusoidal superposition for rectangular plates. Higher frequencies produce more intricate, higher-order patterns.[^5][^6][^1]
### The Six Cymatic Media
| Medium | Gathers at | Visual Quality | Best Frequency |
|---|---|---|---|
| Fine salt / sand | Nodal lines | Sharp, geometric | 50–2000 Hz |
| Lycopodium powder | Nodal lines | Very sharp | 50–3000 Hz |
| Water surface | Antinodes | Fluid, rippling | 30–500 Hz |
| Cornstarch (oobleck) | Structural | 3D spikes/tendrils | 30–150 Hz |
| Ferrofluid | Magnetic nodes | Spiky metal sculptures | N/A (magnetic driver) |
| Latex membrane | Nodal lines | Fine-grained | Wide range |
### DIY Build: £20 Entry Level
1. Place a bowl/petri dish on a speaker cone (silicone-seal if possible)[^7]
2. Stretch cling film tightly over the bowl; secure with rubber bands[^8]
3. Spray interior matte black for photographic contrast[^7]
4. Play pure sine tones from 60–500 Hz; increase volume slowly until patterns form[^9]
5. Use as little salt as possible — excess powder damps higher modes[^10]

**Cornstarch variation**: Mix cornstarch + water 1:1 by mass. At 40–80 Hz, non-Newtonian spikes grow and retract in real time.[^11][^9]

***
## Category 2: Rubens' Tube and the 2D Pyroboard
### What It Is
The **Rubens' tube** (1905, Heinrich Rubens) is a sealed metal tube perforated with holes along its top. Propane gas fills the tube; holes are lit with a lighter. A speaker on one end drives sound in. At certain resonant frequencies, standing waves form inside the tube, causing pressure antinodes to push more gas out — producing taller flames — while pressure nodes produce shorter flames. The flame height profile across the tube directly visualizes the acoustic standing wave pattern.[^12][^13]

The **2D Pyroboard** (popularized by Danish science group Fysikshow at Aarhus University, viral 2012) extends this to a flat steel box with a grid of hundreds of small holes on top — a 2D Rubens' tube driven by two speakers on perpendicular walls. The result is spectacular: two-dimensional cymatic flame patterns that reshape when frequency changes.[^13]

Flame height is directly proportional to local gas pressure, which is proportional to acoustic pressure amplitude. Pressure antinodes = taller flames; pressure nodes = shorter flames.[^12]
### DIY Build (Advanced, Fire Risk)
**Materials:**
- 60-inch copper or steel tube, 4-inch diameter (steel preferred — PVC warps)[^14][^15]
- Propane supply with valve + regulator
- 64 equally spaced holes drilled along top, 1mm diameter
- One end sealed with a thin silicone membrane (acts as flexible acoustic boundary)
- Speaker + amplifier connected to open end (or via membrane)

**Operation:**
- Run tone generator at 600 Hz to find standing wave (~600 Hz is a good harmonic for a 60-inch tube)[^12]
- Open gas valve slowly; light with lighter; allow 30 seconds to pressurize
- Increase speaker amplitude; observe flame height variation matching wave nodes
- Sweep frequency — wavelength visible = distance between flame peaks[^12]

⚠️ **Safety**: Requires outdoor or well-ventilated space; fire extinguisher mandatory; never use indoors or in crowded spaces.[^12]

***
## Category 3: Ferrofluid Audio Visualizer
### What It Is
Ferrofluid is a colloidal suspension of nanoscale magnetic particles (iron oxide) in a carrier liquid (water or oil). It has no fixed form — but in the presence of a magnetic field, it deforms into spiky cone-shaped structures called the **Rosensweig instability** (or hedgehog pattern). By driving an electromagnet with audio signal data (via an Arduino reading the MSGEQ7 IC for frequency band amplitudes), the magnetic field strength varies with music, causing the ferrofluid to dance, spike, and collapse in sync with the audio.[^16][^17]

This technique was used by **Nigel Stanford** in his 2014 *Cymatics* music video in a particularly dramatic form, with ferrofluid in a petri dish spiking to music.[^18]
### DIY Build
**Components (total ~£40–70):**
- Ferrofluid (Aliexpress; get the pre-mixed bottle form, not iron filings in water)[^17]
- Arduino Nano + MSGEQ7 IC (7-band audio spectrum analyser chip)[^16]
- IRLZ34N MOSFET transistor (drives the electromagnet)
- 24V electromagnet (coil, minimum 5W)[^17]
- 1N4003 diode (flyback protection)
- APA102 LED strip for backlight (adds glow effect)
- Audio jack input

**Circuit logic:**
1. Audio signal → MSGEQ7 → reads 7 frequency bands (63 Hz, 160 Hz, 400 Hz, 1 kHz, 2.5 kHz, 6.25 kHz, 16 kHz)[^16]
2. Arduino maps bass-band amplitude → MOSFET gate voltage → electromagnet current
3. Stronger bass = stronger magnetic field = taller ferrofluid spike
4. LED strip backlit through ferrofluid bottle for maximum visual impact[^17]

The full schematic and Arduino code are available in [GreatScott's Instructables guide](https://www.instructables.com/Making-Ferrofluid-Dance-to-the-Music/).[^16]

***
## Category 4: Laser Mirror / Optical Oscilloscope
### What It Is
This is the simplest yet most visually striking entry-level audio visualizer. A small mirror (or piece of mirror tile, even a CD fragment) is affixed to the cone of a speaker. A laser pointer is aimed at the mirror at a slight angle. As the speaker cone vibrates, the mirror angle changes with the displacement, deflecting the laser beam and tracing curves on a distant wall or ceiling.[^19]

With a single tone (pure sine wave), the result is a **Lissajous figure** — a two-axis parametric curve tracing the relationship between the horizontal and vertical frequencies. With music, the result is a flowing, constantly morphing geometric light painting.[^20]

**Two-axis version**: Use two speakers with mirrors, one controlling x-deflection, one controlling y, and pass the left stereo channel to one and the right channel to the other. The resulting figure is a real-time stereophonic Lissajous that encodes the stereo field of the music. This is actually used professionally for phase-correlation monitoring in recording studios.[^21][^20]
### DIY Build
- Tape a 2×2cm mirror shard to a speaker cone with a tiny amount of Blu-Tack (small displacement = large beam movement at distance)[^19]
- Position laser 30–50cm from mirror at ~30° angle
- Project onto wall 2–3m away in a darkened room
- For long-exposure photography, set camera to 1–3 second exposure: the beam traces complex Lissajous geometry

***
## Category 5: Plasma Speaker / Corona Discharge
### What It Is
A **plasma speaker** (ionophone) generates sound without any physical diaphragm. It uses a high-voltage electric arc (corona discharge or full plasma arc) between two electrodes. When audio signal is fed to a flyback transformer that modulates the arc voltage, the plasma itself expands and contracts at audio frequencies, directly compressing the surrounding air and producing sound. The plasma arc is also a spectacular visual — a flickering electric flame that physically pulses with every note.[^22][^23]

The **EPFL plasmacoustic transducer** design uses a perforated plate (collector) and thin wire array (emitter) separated by a 5mm air gap. A high DC voltage causes corona discharge and air ionization; AC modulation at audio frequencies creates sound with virtually zero mass and near-instantaneous response (no cone inertia).[^23]
### Visual and Sound Properties
- Plasma arc glows blue-violet (nitrogen emission) and is inherently visible in low light[^22]
- The arc **physically changes size and colour** with audio amplitude — a completely natural, analog audio visualization[^24]
- Frequency response is nearly flat up to 100 kHz (vs. typical speakers cutting off at 20 kHz) due to masslessness[^23]

⚠️ **High danger**: Voltages of 10,000–50,000V are involved. Not suitable for beginners. Research builds (e.g., ExcelPhysics variant with flyback transformer + 555 timer + MOSFET) exist but require thorough HV electronics knowledge.[^22][^24]

***
## Category 6: Acoustic Holography — Mid-Air Volumetric Display
### What It Is
The most advanced form of audio visualization is also literally made of sound. The **Multimodal Acoustic Trap Display (MATD)**, developed by researchers at the University of Sussex (2019), uses two arrays of 512 ultrasound transducers to levitate a polystyrene bead in mid-air. The bead is moved at ~40,000 frames per second — fast enough that persistence of vision creates the illusion of 3D shapes and images floating in space. Coloured LEDs illuminate the bead in real time, adding colour to the volumetric display.[^25][^26][^27]

The same phased ultrasound array simultaneously:
- Levitates the bead (using phase-controlled standing wave traps)[^26]
- Generates audible sound (amplitude-modulates the ultrasound to produce vibration at audio frequencies)[^25]
- Creates haptic feedback (secondary acoustic hologram presses against the user's hand)[^27]

A 2022 version from the same team solved a major limitation: the display now works near obstacles (walls, houseplants, people), using a real-time computational algorithm that recalculates the phased array to compensate for scattering.[^28]

This is currently a research technology requiring specialist hardware, but UCL's FabDisp project (2024, UKRI-funded, 5-year) is working toward practical consumer form factors.[^29]

***
## Category 7: Waveform / Oscilloscope Display
### What It Is
The simplest digital audio visualization: amplitude (on the y-axis) plotted against time (x-axis). This is what a classic oscilloscope shows. It reveals transients, attack/release envelopes, clipping, and rhythmic structure, but not frequency content.[^30][^31][^32]
### Implementation
**Web Audio API** (browser):
```javascript
analyser.getByteTimeDomainData(dataArray); // fills array with amplitude values 0-255
// Draw with Canvas API: iterate array, map values to y-coordinates
```

**Python (PyQt5 / WaveCatcher)**:[^32]
```python
import sounddevice as sd
import numpy as np
# Callback captures audio buffer → plot with matplotlib or PyQtGraph
```

***
## Category 8: FFT Frequency Spectrum / Bar Visualizer
### What It Is
The classic music player visualizer: frequency bins from the FFT mapped to vertical bars. Low frequencies (bass) on the left, high frequencies (treble) on the right, bar height showing energy. Updates every frame (~60fps). This is what media players like Winamp used in the 1990s, and what every modern DAW meters show.[^30][^31][^33]

**Critical subtlety**: human hearing is logarithmic (each musical octave doubles in frequency), so a linear-frequency FFT display looks heavily weighted toward the left (low end). Professional visualizers use log-frequency scaling so each octave gets equal screen space.[^34]
### Beat Detection on Top of FFT
The energy-detection algorithm (per frequency band):[^35]
```
E_band = sum of FFT bin values for that band (0-255)
E_avg = rolling average over last 64 frames
beat_detected = (E_band / E_avg) - C > 0
```
where C is computed from signal variance. On beat detection, trigger visual events (pulse, flash, color change).

***
## Category 9: Spectrogram
### What It Is
A 2D heatmap: time on x-axis, frequency on y-axis, energy encoded as pixel brightness/colour. Unlike the bar spectrum (which is a snapshot), the spectrogram is a scrolling record of the entire spectral history. Spectrograms reveal:[^34]
- Harmonic series (horizontal bands of overtones)
- Formant structure of vowels and instrument tones
- Transient events (vertical lines)
- Reverb tails (energy smearing right from transients)

**Variants**:[^34]
- **Linear**: Frequency in Hz, equal spacing — treble compressed
- **Log/Mel**: Perceptual frequency scaling — more musical
- **CQT (Constant-Q Transform)**: Bins align to musical pitches — ideal for harmony/chord analysis
- **Chromagram**: 12 pitch classes only, octave-invariant — shows chord progressions
### Tool: Sonic Visualiser
**[Sonic Visualiser](https://www.sonicvisualiser.org)** is the reference free tool for all spectrogram types. Supports multiple layers, beat detection, chromagram, VAMP plugin API (for ML-based analysis), annotation export. Runs on Windows, Mac, Linux.[^36]

***
## Category 10: Lissajous / XY Stereo Phase Display
### What It Is
A Lissajous figure plots one signal on the x-axis and a second signal on the y-axis, tracing the phase and frequency relationship between them as a parametric curve. In audio, the left stereo channel controls x and the right channel controls y.[^21][^20]

- A perfectly mono signal → diagonal line at 45°
- Perfectly out-of-phase signal (L = -R) → diagonal line at -45°
- Wide stereo → oval or circular shape
- Complex music → intricate, constantly morphing cloud of curves

This is used professionally in recording studios to check for mono-compatibility and phase issues. It is also beautiful — a direct portrait of the stereo field as an evolving geometry.[^37][^21]

**Browser tool**: [Mondniles Oscilloscope](https://mondniles.com/en/tools/oscilloscope) — browser-based Lissajous visualizer with CRT phosphor trail effect and MP4 export.[^38]

**Synthesizer/hardware approach (modular)**: Route two LFOs or audio signals to the X and Y inputs of a hardware oscilloscope set to XY mode. By varying LFO rates and phase, you can create controlled, tuneable Lissajous geometry — both a visual and sound design tool simultaneously.[^39]

***
## Category 11: 3D Particle Systems (Audio-Reactive)
### What It Is
Three-dimensional point clouds or mesh geometries where thousands of particles move, burst, and reconfigure in response to FFT frequency bands. The typical architecture:[^40][^41]

1. Web Audio API `AnalyserNode` splits spectrum into bass (0–200 Hz), mid (200–2000 Hz), high (2000–20000 Hz) bands[^40]
2. Three.js creates a `THREE.Points` object with a custom `ShaderMaterial`
3. In the vertex shader: particle positions are modified by **curl noise** (giving organic fluid motion) scaled by audio amplitude:[^40]
   ```glsl
   vec3 target = position + (normal * 0.1) + curl(pos * frequency) * amplitude;
   newpos = mix(position, target, pow(d, 4.0));
   ```
4. Particle color mapped to frequency band (e.g., red=bass, green=mid, blue=treble)[^41]
5. BPM detection triggers burst events on the beat[^40]

The visual result is a reactive organism that breathes and pulses organically with music — far more engaging than bar spectrums because the particles carry "memory" of past audio energy through their inertia.
### TouchDesigner Approach
**[TouchDesigner](https://derivative.ca)** is the production tool of choice for real-time audio-reactive installation art:[^42][^43]
1. `Audio File In` CHOP → `audioAnalysis` palette component → splits into Low/Mid/High/Kick/Snare channels[^42]
2. `Select CHOP` → `Math CHOP` (remap to desired range) → `Filter CHOP` (smooth) → `Null CHOP`
3. Null CHOP drives parameters of `Noise SOP` applied to a `Sphere SOP` → exported to `Geometry COMP` + `Render TOP`[^42]
4. Audio CHOP reference drag-and-dropped onto any parameter — no coding required for basic setups

TouchDesigner supports instancing (thousands of geometry copies driven by audio textures), feedback loops (self-referential visual patterns), and GLSL custom shaders alongside its visual node graph.[^43]

***
## Category 12: Raymarching / GLSL Shader Visualizers
### What It Is
Raymarching is a rendering technique for 3D computer graphics that casts rays through a scene, using **Signed Distance Functions (SDFs)** to define implicit 3D surfaces rather than polygon meshes. The GPU traces each ray iteratively until it gets close enough to an SDF surface. This enables rendering of infinitely complex organic shapes (fractals, fluid surfaces, smoke, terrain) that would be impossible with traditional polygons.[^44][^45]

When combined with audio, the FFT energy values are passed as **uniform variables** to the fragment shader, modulating SDF parameters in real time:[^46][^47]
```glsl
// In JavaScript:
analyser.getByteFrequencyData(freqData);
gl.uniform1f(shader.uniforms['uBass'], freqData[^2] / 255.0);
// In GLSL fragment shader:
float terrain_height = noise(pos.xz * frequency) * uBass;
```

The result is music-driven terrain that rises and falls with bass, or a fractal sphere that morphs with harmonics. The shader community **Shadertoy** ([shadertoy.com](https://www.shadertoy.com)) has thousands of open-source examples, many with audio input support.[^47][^46]
### ISF (Interactive Shader Format)
**[ISF](https://isf.video)** extends GLSL with a standard JSON header for declaring audio waveform and FFT inputs. Host applications (Resolume, Synesthesia, VDMX) automatically connect audio data to shader uniforms, making ISF the portable format for audio-reactive shaders across VJ software.[^48]

**[Synesthesia](https://synesthesia.live)** wraps ISF shaders in a user-friendly UI, imports Shadertoy scenes, and maps audio features (bass hits, mid presence, high energy) to shader uniforms through a graphical interface — no GLSL knowledge required to customize and perform.[^49]

***
## Category 13: Generative Feedback Visualizers (MilkDrop / projectM)
### What It Is
**MilkDrop** (Ryan Geiss, 2001) was the first GPU-accelerated music visualizer plugin, originally for Winamp. Rather than representing audio data as bars or particles, it uses a **pixel-warping feedback loop**: each frame takes the previous frame as input, applies a warp transform (defined by a mathematical preset), and blends in new audio-reactive elements. The result is an endlessly evolving psychedelic visual — the audio drives the intensity and direction of the warp, while the visual generates its own emergent complexity.[^33][^50]

The open-source continuation is **[projectM](https://projectM.sourceforge.net)** — available on Mac, Windows, Linux, Android, and iOS. It runs the thousands of community-made MilkDrop presets and supports live microphone/line-in input. For VJ use, **ProjectMilkSyphon** (Mac) and a **Spout-output version** (Windows) pipe the visuals as textures into VJ apps like Resolume and VDMX.[^51]

The **Cthugha** program (Kevin Burfitt, 1993) preceded MilkDrop as a DOS-era oscilloscope with a "spreading fire" algorithm that created flowing liquid-like audio-reactive patterns — arguably the origin of the entire genre.[^33]

***
## Category 14: Laser Light Show (ILDA / DMX)
### What It Is
Professional laser shows use galvanometer-driven mirrors (galvos) inside a laser projector to deflect laser beams at up to 30,000 points per second. The **ILDA standard** (International Laser Display Association protocol) defines the frame format for laser graphics — logos, text, animations, and geometric forms traced in mid-air by the moving beam.[^52]

**Audio synchronization** is achieved two ways:[^53]
- **Beat-reactive auto mode**: Software (LaserOS, Pangolin Beyond) detects audio transients and advances through patterns on each beat
- **Timeline programmed**: Cues are placed at exact timestamps in a show file (linked to DAW/MIDI timecode) for frame-accurate sync[^54]

The **LaserCube** (Wicked Lasers) is the accessible entry: a portable ILDA-capable RGB laser projector that runs the LaserOS app on any device. DMX-controlled laser fixtures (under £100) react to sound via onboard microphones, cycling through patterns triggered by music transients.[^55][^54]

***
## Category 15: VR / Immersive Audio Visualization
### What It Is
VR places the viewer inside an audio-reactive environment rather than looking at a flat screen. Sound sources exist in 3D space around the user; turning your head changes the audio mix in real time (binaural rendering). Reactive geometry fills the user's full 180° visual field.[^56]

**VR audio visualization apps**:[^57]
- **Vision** (Quest): colors, lights, and 3D shapes animate based on audio input
- **Virtual Music** (Oculus Go): multiple visualization configurations for personal music
- **ChromaLab** (VR): floating orbs whose brightness is modulated by system audio levels

**Building in Unity/Unreal**:
1. Use `AudioSource.GetSpectrumData()` (Unity) or MetaSounds (Unreal) to get FFT arrays
2. Map frequency bands to vertex positions of a sphere or grid mesh
3. Use **Resonance Audio SDK** (Google) or built-in spatializer for 3D sound positioning
4. Scale geometry with bass: `transform.localScale = Vector3.one * (1 + bassEnergy * 2)`

The combination of **spatial audio** (sound positioned in 3D) and **visual reactivity** creates synesthetic experiences where music is literally seen as a surrounding environment — arguably the most immersive form audio visualization can currently take.[^58]

***
## Building Your Own: Staged Roadmap
### Tier 1 — Immediate (£0–30)
**Digital: Waveform + FFT in browser**
- Open [p5.js Web Editor](https://editor.p5js.org)
- Add `p5.sound` library; create `p5.FFT`, call `analyze()` each frame
- 30 lines of code; works with any audio file or microphone

**Physical: Salt on speaker**
- Any speaker + tone generator app + salt + cling film bowl
- Run 80–400 Hz; document with overhead phone camera
### Tier 2 — Weekend Project (£20–80)
**Digital: Lissajous browser visualizer**
- [Mondniles oscilloscope](https://mondniles.com/en/tools/oscilloscope) — zero build, instant use[^38]
- Or: Web Audio API + Canvas, plot L stereo → x, R stereo → y

**Digital: Python Chladni simulation**
```python
import numpy as np, matplotlib.pyplot as plt
def chladni(n, m, size=512):
    x, y = np.meshgrid(np.linspace(0,1,size), np.linspace(0,1,size))
    return np.sin(np.pi*n*x)*np.sin(np.pi*m*y) + np.sin(np.pi*m*x)*np.sin(np.pi*n*y)
plt.imshow(np.abs(chladni(3,5)) < 0.05, cmap='inferno'); plt.axis('off'); plt.show()
```

**Physical: Laser mirror**
- Mirror shard on speaker cone, laser pointer, dark room — done in 5 minutes[^19]
### Tier 3 — Multi-Week (£50–200)
**Digital: Three.js 3D particle visualizer**
- Clone [github.com/tgcnzn/Interactive-Particles-Music-Visualizer][^59]
- Customize curl noise amplitude, frequency band routing, colour mapping

**Digital: Godot 4 spectrum shader**
- Add `AudioEffectSpectrumAnalyzer` to Master bus
- Download spectrum analyzer shader from GodotShaders[^60]
- Wire frequency band magnitudes to mesh vertex shader uniforms

**Physical: Ferrofluid visualizer**
- Arduino Nano + MSGEQ7 + 24V electromagnet + ferrofluid bottle + APA102 LEDs
- Full schematic + code from GreatScott Instructables[^16]
### Tier 4 — Advanced (£100–500+)
**Digital: GLSL Raymarcher on Shadertoy**
- Study [Inigo Quilez's SDF tutorials](https://iquilezles.org)
- Import audio-reactive Shadertoy example; add `iChannel0` = audio FFT texture[^47]
- Modulate SDF scale parameter with bass, surface colour with high-frequency energy

**Digital: TouchDesigner installation**
- Install TouchDesigner (free non-commercial); follow interactiveimmersive.io tutorials[^42]
- audioAnalysis → Noise SOP → 3D geometry with full audio-reactive instancing

**Physical: Rubens' Tube**
- 60-inch steel tube, 64 holes, propane supply
- Outdoor use only; requires metal fabrication skills[^12][^15]

***
## Key Tools Quick Reference
| Tool | Type | Cost | Platform | Best For |
|---|---|---|---|---|
| Web Audio API | Code library | Free | Browser | FFT, waveform, beat detection |
| p5.js + p5.sound | Code framework | Free | Browser | Rapid prototyping |
| Three.js | 3D library | Free | Browser | 3D particles, geometry |
| Shadertoy | GLSL sandbox | Free | Browser | Raymarching experiments |
| [Sonic Visualiser](https://www.sonicvisualiser.org) | Desktop app | Free | Win/Mac/Linux | Professional spectrograms |
| librosa | Python library | Free | Python | Spectrograms, chromagram, ML prep |
| projectM | Visualizer app | Free | All platforms | MilkDrop-style generative |
| [Mondniles](https://mondniles.com/en/tools/oscilloscope) | Browser tool | Free | Browser | Lissajous, oscilloscope |
| TouchDesigner | Node-based IDE | Free (non-com) | Win/Mac | Production installations |
| Synesthesia | VJ software | Paid | Win/Mac | Live performance, ISF/GLSL |
| Cymagix | Python/GitHub | Free | Python | Cymatic simulation (GPU) |
| Baryon | Web app | Free | Browser | 3D cymatic music visualizer |
| LaserCube + LaserOS | Hardware+software | £300–800 | Win/Mac/iOS | ILDA laser shows |
| Godot 4 | Game engine | Free | All | Game-integrated audio visualization |

***
## The Synesthetic Connection
All these techniques, despite their wildly different implementations, pursue the same fundamental goal: making the invisible perceptible. They convert the time-domain and frequency-domain information of sound into spatial, geometric, or luminous form that the visual cortex can process alongside the auditory cortex — creating **synesthetic fusion**, where the two senses reinforce each other.[^30]

The most powerful audio-visual experiences tend to preserve the **causal link**: the visual must be transparently *caused* by the audio, not merely correlated with it. When you watch ferrofluid spike exactly as a bass note hits, or see a Chladni pattern snap into a new geometry as frequency changes, the brain registers genuine physical causality — and this is qualitatively different from watching a music video. The goal for any builder is to maintain that causal transparency while pushing the visual complexity as far as the medium allows.[^18][^1]

***

*Report expanded with all audio visualization technique categories — June 2026*

---

## References

1. [What is Cymatics? Science of Visible Sound Explained](https://journeyofcuriosity.net/pages/what-is-cymatics-how-to-explained) - Cymatics is the study of sound and vibration made visible, typically on the surface of a plate, diap...

2. [Cymatics Research - The Physics of Sound](https://cymascope.com/the-physics-of-sound/) - The Physics of Sound. Sound in air is the transfer of periodic movements between adjacent colliding ...

3. [Ernst Chladni: Physicist, Musician and Musical Instrument Maker](https://www.whipplemuseum.cam.ac.uk/explore-whipple-collections/acoustics/ernst-chladni-physicist-musician-and-musical-instrument-maker) - Ernst Chladni (1756-1827) is regarded by many historians as the 'father of acoustics' for his semina...

4. [Cymatics | The influence of vibration and sound on human ...](https://www.higherfrequency.living/cymatics) - By using sound waves to create a near-optimal environment for healing, cymatic therapy supports the ...

5. [Cymatics Simulator - Chladni](https://pettaboy.github.io/cymaticssimulator_chladni) - Attempt at simulating cymatic patterns on a chladni plate. Inspired from this video. Sound wave equa...

6. [Vibration of a circular membrane](https://en.wikipedia.org/wiki/Vibration_of_a_circular_membrane) - The vibrations of the membrane are given by the solutions of the two-dimensional wave equation with ...

7. [Cymatics.org. Create your own Cymatics machine using over ...](http://www.janmeinema.com/cymatics/make_rig.html) - Here's our guide to building a basic Cymatics rig using commonly available parts. We've built ours u...

8. [Making Sound Visible: Portable Cymatics Machine](https://www.instructables.com/Making-Sound-Visible-Portable-Cymatics-Machine/) - To start, you'll need to 3D print two parts for your cymatics machine: a base to hold your old speak...

9. [How to Make Sound Come Alive - Cymatics : 10 Steps](https://www.instructables.com/How-to-Make-Sound-Come-Alive-Cymatics/) - I started with a solid medium, powder. Here are the pictures of what happened. I used a Sine Frequen...

10. [44.45 -- Chladni plates](https://web.physics.ucsb.edu/~lecturedemonstrations/Composer/Pages/44.45.html) - Plates driven in this manner are called Chladni plates, and the standing wave patterns are called Ch...

11. [Collin's Lab Notes: DIY Cymatics](https://makezine.com/article/science/collins-lab-notes-diy-cymatics/) - Cymatics explores the amazing effects that sound has on liquids and some downright bizarre effects o...

12. [Rubens Tube](https://www.physics.wisc.edu/outreach/wonders-of-physics-outreach-fellows/activities/rubens-tube/) - A Rubens tube is used to visualize standing sound waves. When filled with flammable gas, holes in th...

13. [Rubens tube](https://en.wikipedia.org/wiki/Rubens_tube) - A Rubens tube, also known as a standing wave flame tube, or simply flame tube, is a physics apparatu...

14. [Ruben's Tube. Create a music visualiser with fire and a bit of ...](https://www.reddit.com/r/Physics/comments/2ugqe4/rubens_tube_create_a_music_visualiser_with_fire/) - A Rubens tube, also known as a flame tube, is an apparatus for demonstrating acoustic standing waves...

15. [The Rubens Flame Tube](https://flowvis.org/OldGalleries/2011/Team-3/Reports/Molina_Piper_Daniela.pdf) - This experiment consisted of building a Rubens tube to demonstrate a dramatic and visual representat...

16. [Making Ferrofluid Dance to the Music!](https://www.instructables.com/Making-Ferrofluid-Dance-to-the-Music/) - In this project I will show you how I took a boring flask filled with ferrofluid and turned it into ...

17. [A Speaker With Dancing Ferrofluid](https://hackaday.com/2023/08/14/a-speaker-with-dancing-ferrofluid/) - It features dancing ferrofluid and is an unusual work of art. The housing is 3D printed and includes...

18. [Cymatics by Nigel Stanford](https://nigelstanford.com/cymatics/) - 'Cymatics' is the science of visualizing audio frequencies. · All of the experiments are real. · Beh...

19. [Turning your music into geometric art with laser cymatics. I ...](https://www.reddit.com/r/edmproduction/comments/8336ji/turning_your_music_into_geometric_art_with_laser/) - Turning your music into geometric art with laser cymatics. I can now make my own music videos!

20. [Lissajous curve](https://en.wikipedia.org/wiki/Lissajous_curve) - A Lissajous curve /ˈlɪsəʒuː/, also known as Lissajous figure or Bowditch curve /ˈbaʊdɪtʃ/, is the gr...

21. [Visualizing stereo information using Lissajous figures](https://www.audiomasterclass.com/blog/visualizing-stereo-information-using-lissajous-figures) - The Lissajous display is an excellent way of visualizing a stereo signal, and provides an important ...

22. [Plasma speaker](https://en.wikipedia.org/wiki/Plasma_speaker) - Plasma speakers or ionophones are a form of loudspeaker which varies air pressure via an electrical ...

23. [Plasma loudspeakers ‒ LWE](https://www.epfl.ch/labs/lwe/page-142113-en-html/plasma-loudspeakers/) - Once the intensity of this field exceeds the electric breakdown threshold, a corona discharge initia...

24. [Plasma Speaker - exploring properties of plasma | Details](https://hackaday.io/project/160041-plasma-speaker-exploring-properties-of-plasma/details) - Electrical discharge – flow of current through an isolating environment due to very strong electroma...

25. [Ultrasound device creates an audio, visual and tactile 3D ...](https://physicsworld.com/a/ultrasound-device-creates-an-audio-visual-and-tactile-3d-display/) - An ultrasound-powered, 3D visual display that can also produce audible sound and holograms that you ...

26. [UCL explores new frontiers in acoustic levitation](https://www.ucl.ac.uk/engineering/ucl-explores-new-frontiers-acoustic-levitation) - Acoustic levitation uses the pressure from sound waves to hold particles in the air. Think of the vi...

27. [University of Sussex Researchers Develop Method for Making ...](https://next.reality.news/news/university-sussex-researchers-develop-method-for-making-holograms-touchable-0212812/) - Dubbed the Multimodal Acoustic Trap Display (MATD), the system involves an LED projector, a speaker ...

28. [3D rabbit hologram created by levitating objects with sound](https://www.newscientist.com/article/2324931-3d-rabbit-hologram-created-by-levitating-screen-using-sound-waves/) - 3D rabbit 'hologram' created by levitating screen using sound waves. Sound waves can be used to keep...

29. [FabDisp: Acoustic holography for multimodal 3D display ...](https://www.ucl.ac.uk/uclic/research-projects/2024/feb/fabdisp-acoustic-holography-multimodal-3d-display-and-fabrication) - Funded by UKRI, this 5-year project aims to use recent advances in acoustic holography and high-perf...

30. [Music visualization](https://en.wikipedia.org/wiki/Music_visualization) - Visualization techniques range from simple ones (e.g., a simulation of an oscilloscope display) to e...

31. [A Guide to Audio Visualization on the Web](https://dev.to/okoye_ndidiamaka_5e3b7d30/your-audio-deserves-to-be-seen-a-guide-to-audio-visualization-on-the-web-1g0i) - Here are some popular types: Waveforms. Frequency Bars (FFT) Spectrograms Visualizes audio across fr...

32. [A Real-Time Audio Visualization System" by Aidan Roach](https://scholarship.claremont.edu/steam/vol6/iss1/8/) - This paper presents the design, development, and analysis of my real-time audio visualization system...

33. [The History of Winamp's Visualizations - Hybrid Copy](https://hybridcopynet.wordpress.com/2025/02/19/the-history-of-winamps-visualizations/) - In 1993, Kevin “Zaph” Burfitt developed Cthugha, a pioneering music visualization program for DOS th...

34. [Sound Visualization -](https://maelfabien.github.io/machinelearning/Speech10/) - In this article, we'll explore visualization techniques for signal which allow us to derive some add...

35. [Audio analysis for advanced music visualization pt.1](https://ciphrd.com/articles/audio-analysis-for-advanced-music-visualization/) - Algorithms and studies on signal processing for audio visualization.

36. [Sonic Visualiser](https://www.sonicvisualiser.org) - Sonic Visualiser itself is the most general, a program for highly configurable detailed visualisatio...

37. [LISSAJOUS + L-SCOPE](https://www.audiobulb.com/LISSAJOUS.htm) - Lissajous is a real-time audio reactive graphics application (MaxForLive) and inspired by the work o...

38. [Oscilloscope — Lissajous & Trace Audio Visualizer](https://mondniles.com/en/tools/oscilloscope) - Browser-based oscilloscope visualizer. Glowing curves that react to your music, with CRT-style phosp...

39. [Lissajous figures created with audio signals and oscilloscope](https://www.facebook.com/groups/SemiModular/posts/1161745250624672/) - Using two SQ-1 sequencers in 16 step mode, or one in two track 8 step mode, is also awesome for maki...

40. [Creating Audio-Reactive Visuals with Dynamic Particles in ...](https://tympanus.net/codrops/2023/12/19/creating-audio-reactive-visuals-with-dynamic-particles-in-three-js/) - Learn how to build a particles music visualizer in Three.js, with techniques covering audio synchron...

41. [Audio Reactive Particles in Three.js](https://threejsdemos.com/demos/audio/particles) - Audio-reactive particle simulation using Web Audio frequency bands (bass, mid, treble) to drive moti...

42. [Beginner's Guide to TouchDesigner Audio Reactive Visuals](https://interactiveimmersive.io/blog/touchdesigner-lessons/audio-reactive-visuals-a-beginner-guide/) - Step 1: Add the audioAnalysis Tool · Step 2: Add an Audio Input · Step 3: Enable and Adjust Audio Ch...

43. [Audio Reactive | Derivative - TouchDesigner](https://derivative.ca/tags/audio-reactive) - Marco shows you how to create an audio reactive visualizer in TouchDesigner using sine wave patterns...

44. [Painting with Math: A Gentle Study of Raymarching](https://blog.maximeheckel.com/posts/painting-with-math-a-gentle-study-of-raymarching/) - In this article, you will find a condensed version of my study of Raymarching to get a gentle head s...

45. [Ray marching](https://en.wikipedia.org/wiki/Ray_marching) - Ray marching is a class of rendering methods for 3D computer graphics where rays are traversed itera...

46. [First try at making an audio reactive shader : r/generative](https://www.reddit.com/r/generative/comments/viacvz/first_try_at_making_an_audio_reactive_shader/) - Sure! I get the live frequency data with Web Audio API and pass the maximum of the bass frequencies ...

47. [How do Shadertoy's audio shaders work?](https://stackoverflow.com/questions/34859701/how-do-shadertoys-audio-shaders-work) - To start off, I couldn't really find any appropriate community to post this question in so I picked ...

48. [Audio Visualizers in ISF](https://docs.isf.video/primer_chapter_8.html) - One of the ways that ISF extends GLSL is by providing a convention for working with audio waveform d...

49. [Synesthesia | Shadertoy, ISF Integration | Custom audio ...](https://www.youtube.com/watch?v=GoHO_3r5F44) - Synesthesia | Shadertoy, ISF Integration | Custom audio reactive shader. 7.3K views · 3 years ago. #...

50. [MilkDrop](https://en.wikipedia.org/wiki/MilkDrop) - MilkDrop is a hardware-accelerated music visualization plugin for Winamp and Kodi, which was origina...

51. [Recreate classic MP3 visualizers, free - and use them in VJ ...](https://cdm.link/recreate-classic-mp3-visualizers-free-use-vj-apps/) - “MilkDrop” made history with their ability to produce ever-changing generative imagery for music.

52. [Mastering Laser for Light Show: ILDA & DMX Explained ...](https://www.starshinelights.com/blogs/news/laser-light-show-control-guide) - Starshine laser projectors fully support ILDA input, so your show lights laser light performance can...

53. [Show Laser Software: A Complete Guide](https://www.laseros.com/blog/show-laser-software/) - Discover the best show laser software for your needs. This guide compares integrated systems vs. sta...

54. [How to Program a Laser Light Show with a LaserCube](https://www.youtube.com/watch?v=Mk0bUIiCQqk) - Learn how to program a laser light show with an amazing LaserCube from Wicked Lasers. Using the free...

55. [A Light Show for Under $100??: Lasers + LED's + DMX!](https://www.youtube.com/watch?v=tIJTy4IspCM) - You can have an amazing light show- with both Lasers and LED's for less than $100! Learn all about t...

56. [Immersive Sound In VR](https://www.resolutiongames.com/blog/immersive-sound-in-vr) - The immersive impact and sense of presence in VR can be breathtaking for a first time user and are e...

57. [VR in Audio Visualization - VR Software wiki](https://www.vrwiki.cs.brown.edu/applications-of-vr/vr-in-audio-visualization) - Available on the Oculus Go app store, Virtual Music allows users to manually load music and immerse ...

58. [How VR Music Creates Immersive Sound Experiences](https://yordstudio.com/how-vr-music-creates-immersive-sound-experiences/) - VR music is reshaping how we compose, perform, and experience sound, yielding results that are nothi...

59. [tgcnzn/Interactive-Particles-Music-Visualizer](https://github.com/tgcnzn/Interactive-Particles-Music-Visualizer) - Learn how to build audio-reactive visual experiences in Three.js, featuring synchronized sound and d...

60. [Spectrum Analyzer](https://godotshaders.com/shader/spectrum-analyzer/) - We will demonstrate how to create a spectrum analyzer that responds to music played by the Godot aud...

