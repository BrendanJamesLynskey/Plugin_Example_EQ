# Parametric EQ — RBJ Biquads in the Browser

A single-page, self-contained presentation building a six-band parametric equaliser from first principles: the biquad derived via the bilinear transform, the full RBJ Audio-EQ Cookbook coefficient formulas (peaking, shelves, low/high-pass, notch), and magnitude/phase evaluated on the unit circle. The live demo cascades hand-written Direct Form I biquads in an `AudioWorklet`, so the equations on the page are literally the code processing the sound. Drag six band nodes across a live FFT spectrum, switch source between a synthesised loop, microphone or a dropped file, and A/B against bypass.

**▶ Live site:** https://brendanjameslynskey.github.io/Plugin_Example_EQ/

Part of the [DSP & Music](https://github.com/BrendanJamesLynskey/DSP_and_Music) collection.

## Contents
- The biquad and its derivation from the analogue prototype via the bilinear transform (Direct Form I difference equation, transfer function $H(z)$).
- The RBJ cookbook coefficient formulas for peaking, low/high shelf, low/high-pass and notch filters.
- Reading magnitude $|H(e^{j\omega})|$ and phase off the unit circle; cascading as multiplication.
- Live demo: a draggable six-band parametric EQ (HPF + low shelf + 3 bells + high shelf) with a live spectrum analyser, per-band frequency/gain/Q/type/enable, output and mix knobs, output metering, three sources (synthesised loop, mic, dropped file) and A/B bypass.
- Extra visualisations: cascade phase response and a self-contained single-biquad explorer.
- Idiomatic JUCE implementation: APVTS parameter layout, `dsp::IIR` coefficient factories in a `ProcessorChain`, and a bare hand-coded biquad struct mapping one-to-one onto the JavaScript.
- History timeline (Pultec, Neve, API, Massenburg's 1972 parametric, the cookbook, linear-phase, FabFilter Pro-Q), a comparison table, and references.

## Credits
Built by Brendan Lynskey. Maths rendered with KaTeX. Audio via the Web Audio API.
