# Chladni Visualizer — square plate, audio-reactive

Real-time [Chladni figure](https://en.wikipedia.org/wiki/Ernst_Chladni) simulation:
the eigenmodes of a vibrating square plate, driven live by your voice (or a test
tone), rendered on the GPU via WebGPU. Bright lines are the **nodal lines** —
the still places where sand settles on a physically vibrating plate.

Sing low → big lazy loops. Go up top → fine filigree.

![idle pattern](docs/screenshot.png)

## Run it

No build, no dependencies, no server. One file.

1. **[Open the live demo](https://matthewcarven.github.io/chladni-visualizer/)** — or open `chladni.html` locally in Chrome/Edge 113+ (WebGPU required, hardware
   acceleration on).
2. It opens with an idle animation — the plate is always alive.
3. Click **Test tone** and sweep the frequency slider, or **Use microphone**
   and sing at it.

If the mic button is refused on `file://`, serve the folder
(`python -m http.server`) and use `http://localhost:8000`.

## The physics

The displacement field is an audio-weighted superposition of the antisymmetric
square-plate Chladni modes:

```
W(x,y) = Σ  w(m,n) · [ cos(mπx)·cos(nπy) − cos(nπx)·cos(mπy) ]
```

The subtraction is the whole trick: a single `cos·cos` term gives a boring
rectangular grid; the antisymmetric (m,n)↔(n,m) combination produces the
looping diagonal nodal curves of Chladni's actual 1787 plate experiments.
Modes for m,n ∈ 1..6 (m≠n — the diagonal terms vanish identically).

Each mode sits at a characteristic frequency ∝ √(m² + n²) (the plate
dispersion relation), log-mapped across 60–1500 Hz. The live FFT feeds energy
near each mode's frequency into that mode's weight, so pitch chooses pattern.

## Architecture

```
mic / oscillator ──► Web Audio AnalyserNode (FFT)
                            │ per-mode weights (CPU, smoothed)
                            ▼
                  WebGPU compute pass ── 512×512 grid, 16×16 workgroups
                            │ evaluates the weighted mode sum per cell
                            ▼ field buffer (storage)
                  WebGPU render pass ── fullscreen triangle
                            │ brightness = exp(−sharp·|field|·gain)
                            ▼
                         canvas (sand-on-plate look)
```

The compute pass is deliberately the **swappable heart**: it currently
evaluates the analytic mode superposition (correct by construction). The
planned upgrade replaces only that shader with a finite-difference integrator
of the biharmonic plate equation, letting nodal patterns *emerge* rather than
being prescribed — the field buffer, render pass, and audio plumbing all stay.

## Controls

| Knob       | What it does                                                       |
|------------|--------------------------------------------------------------------|
| tone freq  | Test oscillator pitch (sawtooth — harmonics light multiple modes)  |
| smoothing  | Per-mode weight decay: high = patterns morph, low = twitchy        |
| line sharp | Nodal line thinness — crank for the crisp photographic-sand look   |
| gain       | Input sensitivity — push up if singing barely registers            |

## Debugging war stories (kept honest)

1. **Solid blue on load.** `AudioContext` is suspended until a user gesture;
   the auto-started test tone fed silence, every mode weight smoothed to zero,
   and a zero field renders as a uniform nodal-everywhere wash. Fix: an
   audio-independent idle seed loop so the plate is alive from frame one, and
   audio only starts on a real click.
2. **Solid blue on connecting audio.** The dB→amplitude mapping assumed signal
   near 0 dB; real Web Audio FFT values live around −20…−90 dB, so everything
   floored to zero the moment real audio replaced the idle weights. Fix: a
   −90…−20 dB window, 5-bin neighbourhood sampling per mode (a single tone now
   feeds several modes — real superposition), a 12 % idle-drift baseline under
   the audio, and weight normalisation so loudness changes the *pattern*, not
   the exposure.

## Licence

CC0-1.0 — public domain. Do whatever you like with it.

## Credits

Built in collaboration between **Matthew** (direction, hardware, the singing)
and **Claude** (Anthropic PBC) (architecture, WGSL, the two bugs above) — 2026.

:-{D
