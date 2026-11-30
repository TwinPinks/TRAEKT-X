# TRAEKT X

**TWIN PINKS TRAEKT X** is a spatial complex oscillator for VCV Rack, built on
the core idea of the original TRAEKT. A point called the carrier travels along
a generated three-dimensional figure, and its X, Y and Z coordinates become
three waveforms with their own harmonic content at the same frequency. A second,
internal point runs along the same figure at a set frequency ratio, locked to
the first, and modulates it: TM, FM, XM, EM or PM. Rotation turns the figure;
Fold reshapes it. Every one of these has its own control on the panel.

## Ports

| Port | Function |
|---|---|
| **MOD** | Modulation input. With nothing patched, the internal modulator selected by MOD AXES is used; a cable replaces it |
| **DEPTH** | Modulation depth CV, 0–10 V; adds to the MOD DEPTH knob |
| **SYNC** | A rising edge above 1 V restarts the carrier from the beginning of the figure |
| **FREQ** | Frequency CV, 1 V/oct |
| **X** | X-coordinate output |
| **Y** | Y-coordinate output |
| **Z** | Z-coordinate output |

Each output is normalized to 10 V peak-to-peak, then passes through
a soft saturation stage, so even heavy modulation stays within about ±10 V.

Mixing the outputs gives yet another waveform. For a stereo image, the TWIN
PINKS module SCENA takes X in its centre input and Y and Z as the sides.

## Controls

| Control | Range | Function |
|---|---|---|
| **FREQ** (large knob) | 27.5–7040 Hz | Laps around the figure per second. In LFO range: 0.11–27.5 Hz |
| **MOD RATIO** | 1/8 – ×8 | Frequency of the internal modulator relative to FREQ |
| **MOD DEPTH** | 0–10 | Modulation amount; default 0 |
| **ROTATE** | ×0 – ×20 | Rotation speed of the figure; default ×1, ×0 stops rotation |
| **FOLD** | ×1 – ×5 | Expands the figure and folds it back through its boundary |
| **MOD TYPE** | TM / FM / XM / EM / PM | What the modulation does; default FM |
| **MOD AXES** | X / Y / Z / SINE | Which signal of the internal modulator is used |
| **G** | button | Generates a new figure with the selected Shape Algorithms setting |

### MOD RATIO

In the default **Stepped (intervals)** mode the knob snaps to fixed intervals: 1/8, 1/4,
1/2, 1, 1.5, 2, 3, 4, 5, 6, 7 and 8. In **Free** mode (right-click menu) it moves
continuously across the same range.

### MOD AXES

**X**, **Y** and **Z** take the corresponding coordinate of the internal
modulator: the modulating waveform has the character of the same figure.
**SINE** uses a plain sine wave at the modulator frequency instead.

A cable in the MOD input overrides MOD AXES. Any CV or audio source works; the
input accepts up to ±10 V and limits anything beyond that.

### Fold and rotation

**FOLD** ranges from **×1 to ×5**. At ×1 the figure is unchanged. Increasing it
expands the figure and folds it back toward the centre where it crosses its
boundary. A wavefolder folds a single wave; FOLD folds the whole figure, so X,
Y and Z change at once. Fold is set by the knob only.

**ROTATE** is a rotation speed multiplier, not an oscillator frequency. X, Y
and Z are read along fixed axes, so as the figure turns, each bend falls onto
them differently and the three waveforms shift against each other. At ×0 the
figure stops and holds its angle; the carrier keeps running.

## Sync

A rising edge above **1 V** at SYNC restarts the carrier from the beginning of
the figure. At LFO speeds, a clock pulse makes each loop start on the beat
while the contour inside it runs free. At audio rates SYNC works as hard sync:
the section of the figure between resets becomes the waveform.

## Modulation

The figures below assume a modulation signal of **±5 V** — the level of the
internal modulator.

| Type | Behaviour |
|---|---|
| **TM** | Timbre modulation, as on Buchla oscillators: the modulator drives a wavefolder on the outputs. The figure itself is not changed. |
| **FM** | Linear through-zero frequency modulation. At full depth, ±5 V produces a deviation of ±10 times the frequency. |
| **XM** | Ring modulation by the rectified modulator, with the carrier removed. Depth crossfades from the plain signal to the full effect. |
| **EM** | Even-harmonic modulation. Positive modulation strengthens the waveform’s even harmonics, negative weakens them, so the timbre swings at the rate of the modulator. Depth crossfades from the plain signal to the full effect. |
| **PM** | Phase modulation. The modulator shifts the carrier’s position along the figure instead of its speed. At full depth, ±5 V moves the carrier ±1.5 laps. |

MOD RATIO decides where the sidebands fall. Ratios that put them between the
carrier’s harmonics give bell-like tones or a mechanical, industrial edge.

## Screen

The screen shows the figure, its orientation and the moving carrier. It is not an
oscilloscope of the outputs.

## Menu (right-click)

* **Shape Algorithms** — the generator used by the G button:
  * **Harmonic** — curves built from combinations of harmonics.
  * **Lissajous** — sinusoidal motion along the three axes.
  * **Torus Knot** — closed paths around a torus.
  * **Closed Spline** — smooth paths through generated control points.
  * **Chaos Capture** — a captured section of chaotic motion formed into a
    closed path.
* **Frequency Range** — **OSC** (27.5–7040 Hz) or **LFO** (0.11–27.5 Hz). The
  panel scale changes with it.
* **Mod Ratio** — **Stepped (intervals)** or **Free**.
* **Normalize Axes** — **DC kept** (default) or **DC removed**. DC removed
  subtracts each output’s mean so it sits around zero; an asymmetric waveform
  can then reach a little beyond 5 V on one side.

## Patches and presets

Rack patches and module presets save the figure’s algorithm and seed, the knob
positions and the menu options. That is enough to rebuild the same figure —
there is no separate waveform file to keep track of.

---

© TWIN PINKS. Concept and development by Stepan Chernov.
