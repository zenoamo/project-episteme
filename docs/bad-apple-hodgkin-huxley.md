# Bad Apple!! Hodgkin–Huxley — results

Repository: https://github.com/zenoamo/bad-apple-hodgkin-huxley
Video: https://www.youtube.com/watch?v=tLI3tzxWL98

## Claim tested
A full video and its audio can be carried by a physical neural model: one squid giant-axon Hodgkin–Huxley model per pixel.

## Results
- Native 480×360, no downscaling: 172,800 axons for video, 8,192 axons for audio.
- Full-length local run: nearly 600 million action potentials; roughly 3-minute video published.
- Identical-input-history grouping verified byte-identical against brute-force per-pixel simulation on a 30-frame test.
- Validation: dt=0.05 ms makes the firing period ~1% short and the video ~0.93 grey levels brighter than dt=0.01 ms; dt=0.025 ms difference ~0.045 grey levels.
- Audio is flat within ±0.08 dB for small signals; distortion is mainly low-frequency, large-amplitude spiking.
- A settled-state skipping error (up to 125 grey levels at transitions) was found and fixed by phase correction; max 1 grey level on the first 600 frames vs exact.

## Limits
This is a representation experiment, not a model of perception. Brightness is frame-maximum membrane potential mapped from −70…+40 mV; the axons do not "see" the video.
