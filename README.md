# ASUS ROG Zephyrus G14 - EasyEffects Preset

An EasyEffects output preset tuned for the internal speakers on the ASUS ROG Zephyrus G14 (tested on the RTX 5060 revision, running Nobara Linux). Fixes the typical thin/boxy/tinny laptop-speaker sound with a fuller low end and clearer top end.

## What it does

Signal chain: `Gate -> Compressor -> 10-Band Equalizer -> Limiter`

- **Gate** - mild noise gate to quiet background hiss during silence
- **Compressor** - gentle 4:1 boosting compression to even out volume swings
- **Equalizer** - the main tone shaping:
  - Bass lift around 32-128 Hz for more low-end presence
  - Dip around 512 Hz-1 kHz to cut the boxy/muddy resonance common on small laptop drivers
  - Strong lift at 8-16 kHz for clarity and sparkle
- **Limiter** - ceiling at -1 dB to keep the boosted signal from clipping

## Requirements

- [EasyEffects](https://github.com/wwmm/easyeffects) (tested on the Flatpak build)
- ASUS ROG Zephyrus G14 internal speakers (may work on other laptops with similarly thin speakers, but it was tuned by ear on the G14)

## Installation

**Flatpak install:**
```bash
cp g14.json ~/.var/app/com.github.wwmm.easyeffects/data/easyeffects/output/
```

**Native/distro package install:**
```bash
cp g14.json ~/.config/easyeffects/output/
```

Then open EasyEffects, go to the **Presets** menu, and select `g14` from the Output list to load it.

## Notes

- This is an *output* preset only, for speaker/headphone playback. No input/mic preset included.
- Feel free to tweak the EQ bands to taste, especially the 8-16 kHz lift, which is aggressive by design to compensate for the small drivers' rolloff.

## License

MIT - use it, modify it, share it.
