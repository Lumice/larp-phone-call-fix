# larp: fix for the silent caller on phone calls

During phone calls in larp you hear only your own character. The person on the other end is silent. TVs and
in-world reverb are silent for the same reason. This patch fixes all three.

## Why it happens

The game plays the caller's voice through a "phone speaker" effect, which runs on the console's audio DSP.
larp's `XDspSubmitCommand` (`crates/larp-hle/src/modules/dsp.rs`) returned silence for every DSP job, so any
voice that went through that effect came out silent. Your own character's lines don't use the effect, which is
why you still hear them.

## What the patch does

- Makes the DSP compute the effect's mono convolutions properly, so those voices play again.
- Ported from VIctory-NVIDIA (GPL-3.0), commits `eca45ac2`, `03183b82` and `fba29a4a`, with their unit tests.
- `LARP_DSP_CONVOLVE=0` restores the old behaviour, for comparison.
- `LARP_DSP_GAIN` sets the volume of these voices (default 2).
- The log shows `audio DSP: computing mono convolutions (phone calls, TVs, reverb)` once it kicks in.

## Apply it

One file, [`phone-call-audio-fix.patch`](phone-call-audio-fix.patch), made against the larp source as released.
It changes `crates/larp-hle/src/modules/dsp.rs` and adds `crates/larp-hle/src/modules/dsp/convolve.rs`.
From the larp source folder:

```
curl -L -o phone-call-audio-fix.patch https://raw.githubusercontent.com/Lumice/larp-phone-call-fix/main/phone-call-audio-fix.patch
git am phone-call-audio-fix.patch
```

## Tested

- In game: the caller's voice is heard on phone calls, and TV audio plays.
- All 8 DSP unit tests pass.
- Tested on Linux (Proton). The change is plain audio code and should work the same on Windows, but nobody has
  tried it there yet.

## Known limits

- Only mono, 1024-frame convolutions are computed. Stereo and 512-frame ones are still silent. Phone calls only
  use mono.
- Reverb now plays too, so the overall sound is a little different. That's expected.

## Licence

GPL-3.0-or-later, like larp and VIctory-NVIDIA, which this patch modifies and is ported from.
