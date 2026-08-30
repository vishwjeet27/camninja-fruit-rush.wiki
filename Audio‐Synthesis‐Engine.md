# Procedural Audio Synthesis Engine
CamNinja incorporates a real-time procedural sound synthesizer eliminating the need for external WAV audio files.
## 1. Python Desktop Engine (`NumPy` & `Pygame Mixer`)
* **Katana Slash:** Exponentially decaying frequency chirps ($450\text{ Hz} \to 80\text{ Hz}$) modulated over $120\text{ms}$.
* **Squishy Fruit Splat:** Low-frequency impact impulse ($220\text{ Hz} \to 40\text{ Hz}$) combined with low-pass filtered white noise bursts.
* **Bomb Explosion:** Low-frequency sawtooth waves ($120\text{ Hz} \to 25\text{ Hz}$) decaying over $700\text{ms}$.
* **Combo Bells:** Multiplier-scaled harmonic sine chimes ($520\text{ Hz} + \text{multi}\cdot 120\text{ Hz}$).
## 2. Web & Mobile Engine (`Web Audio API`)
* Zero-latency synthesis using Web Audio `OscillatorNode`, `GainNode`, and `BiquadFilterNode`.
* Background Soundtrack: Looping playback of `Thunder_in_the_Dojo.mp3`.