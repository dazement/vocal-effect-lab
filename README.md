# Vocal Effect Lab

**▶ Live demo: https://dazement.github.io/vocal-effect-lab/**

Record your voice, pick an effect, and hear the changed voice. While it plays, the page shows what each effect does in the frequency domain.
It is a single HTML file built for a signals & systems course, using only the browser's Web Audio API.

> 목소리를 녹음하고 이펙트를 골라 변조된 목소리를 들어보는 웹 데모입니다. EQ가 주파수 영역에서 어떻게 설정되는지 그래프로 보여 주고, 원하는 값으로 나만의 이펙트를 만들어 저장할 수 있습니다.

## The title is a sound

The page opens with a scrolling spectrogram. Press **▶ Play the title** and the app plays a sound built by additive synthesis from a bitmap of the words "Vocal Effect Lab". The spectrogram then draws the title again from that sound.
After that, the same spectrogram shows your own voice whenever something plays.

## How to use it

### 1. Record or load a voice
- **Record** from the microphone, **Load a file**, or **Use a sample voice** (a synthesized vowel, for when you have no mic).
- **Live mic** processes the microphone in real time. Use headphones to avoid feedback.
- Switch **Effect ON / Original** to A/B compare. Turn on **Loop**, press <kbd>Space</kbd> to play or stop, and click the waveform to jump.
- **Download processed WAV** renders the result offline to a 16-bit WAV file.

### 2. Pick an effect
26 presets, each with a small sparkline of its EQ curve:

| Classic effects | Pro vocal-processor styles |
|---|---|
| Original, Studio Pop, Telephone, Walkie-Talkie, Megaphone, Robot, Chipmunk, Monster, Alien, Cathedral, Echo Canyon, Underwater | Hard-Tune, Natural Tune, 3-Part Harmony, Low Harmony, Octaver, Vocoder Robot, Vocoder Choir, Radio DJ, Double Track, Flanger Jet, Dreamy Chorus, Lo-Fi Tape, 8-bit Game, Trap Vocal |

### 3. See what the EQ does
- The pink curve is the total magnitude response |H(f)| in dB of 7 cascaded biquad filters: high-pass, low shelf, 3 peaking bands, high shelf and low-pass.
- The thin gray curves are the individual bands. The live input spectrum (teal) and output spectrum (navy) are drawn on top.
- Drag a dot to move a band: left/right changes the frequency, up/down changes the gain. Scroll over a mid band to change its Q.

### 4. Build your own effect
Set every block by hand, name it, and **Save as my effect**. Saved effects stay in the browser (localStorage). **Export my effects** and **Import** let you move them as JSON.

## Signal chain and DSP

| Block | How it works |
|---|---|
| Pitch correction ("auto-tune") | YIN pitch detection about every 10 ms, snapped to the chosen key and scale. Retune speed sets how fast it corrects; 0 ms gives the robotic hard-tune sound. A live graph shows the sung pitch (teal) and the corrected pitch (pink). |
| Pitch shift | Time-varying delay line with two read heads cross-faded by sin² windows. Ratio r = 2^(semitones/12). |
| Harmonizer | Up to two extra pitch-shifted voices at *diatonic* intervals, so a "3rd above" follows the key. |
| Vocoder | 18-band filter bank. Each band's envelope (rectify + 30 Hz low-pass) drives the same band of a sawtooth carrier that follows your pitch, as one note or a triad. |
| EQ | 7 biquads (RBJ cookbook). Cascading multiplies the transfer functions, so the dB responses add. |
| Compressor | Above threshold T, the output rises only 1/R dB per input dB. Makeup gain restores loudness. |
| Distortion | Memoryless `y = tanh(k·x)`. A non-linear system adds new harmonics; an LTI system cannot. |
| Bit-crusher | Re-quantization to B bits plus sample-and-hold by M with no anti-alias filter, so content above fs/2M aliases. |
| Ring modulator | `y(t) = x(t)·cos(2πf_c t)`, which shifts the spectrum to X(f ± f_c)/2. |
| Chorus / flanger / doubler | LFO-swept delay `y[n] = x[n] + x[n − D(n)]`. A short D with feedback is a flanger; 15–30 ms is chorus or double-tracking. |
| Delay | `y[n] = x[n] + g·y[n − D]`, an IIR comb filter, with optional ping-pong between left and right. |
| Reverb | Convolution `y = x ∗ h` with a synthetic room impulse response (noise × exponential decay). |
| Output | Gain plus a safety limiter so no preset clips. |

$$H_{EQ}(z)=\prod_{k=1}^{7}\frac{b_{0k}+b_{1k}z^{-1}+b_{2k}z^{-2}}{1+a_{1k}z^{-1}+a_{2k}z^{-2}}\quad\Rightarrow\quad |H(f)|_{dB}=\sum_k 20\log_{10}\left|H_k\!\left(e^{j2\pi f/f_s}\right)\right|$$

The "Pro" presets imitate what commercial tools do: pitch correction like Auto-Tune or Melodyne, harmonizer and doubler like TC-Helicon VoiceLive or the Boss VE series, vocoder like the Roland VT-4, and EQ plus compressor like a vocal channel strip. These are simplified educational versions of the same ideas, not copies of those products.

## Run it locally
Everything is in `index.html`, with no build step and no libraries. The browser only allows the microphone on HTTPS or `localhost`, so serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in Chrome, Edge or Safari. Opening the file directly also works with **Use a sample voice** or **Load a file**, but recording may be blocked.

## Files
- `index.html`: the whole app (HTML, CSS, JavaScript, and the AudioWorklet code loaded from a Blob URL)
- `README.md`: this file
