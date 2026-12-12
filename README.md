# tone3000-presets

Guitar presets for the free [TONE3000 app and plugin](https://github.com/tone-3000/tone3000-plugin), each one matched to a song.

I couldn't find many ready-made presets for it, so I'm sharing the ones made for my guitar. **They are experimental**: I'm still playing them and changing them.

I play them on a **Fender Squier Classic Vibe '60s Stratocaster** into a Behringer UMC202HD. On another guitar, expect to adjust them.

If you like them, a ⭐ on this repo is appreciated. It also helps other players find them.

## Presets

| Preset | What it is | Distance from the record: dry guitar → preset |
|---|---|---|
| **Another Brick Pt 2 rhythm (IR)** | Pink Floyd's clean rhythm part, straight into the desk. The closest match here. | 3.1 → 0.75 dB |
| **Another Brick Pt 2 rhythm (EQ)** | The same idea with the app's 6-band EQ, so you can edit it. | 3.1 → 1.8 dB |
| **Layla Unplugged** | Makes the Strat's bridge pickup sound like a miked acoustic. | 8.8 → 1.3 dB |
| **Layla Unplugged (EQ only)** | The same without the acoustic body model. | 8.8 → 1.2 dB |
| **Layla (electric, ribbon)** | The Derek and the Dominos riff: a small tweed Champ turned all the way up, ribbon mic. | 5.7 → 2.4 dB |
| **Layla (electric, SM57)** | The same amp with an SM57, one of the mics used on the record. After EQ it sounds close to the ribbon version. | 5.7 → 2.7 dB |
| **Foxy Lady** | Germanium fuzz into a 1966 Marshall and a small room. | 7.5 → 2.6 dB |
| **Foxy Lady (amp as captured)** | The same chain without the EQ. | 7.5 → 4.1 dB |

The distance is the average difference in frequency balance between 80 Hz and 10 kHz, measured on my own playing (Spread on for Layla Unplugged, off for the others). It says nothing about feel, dynamics or the kind of distortion, so trust your ears over the number.

## Install

1. Get the [TONE3000 app](https://www.tone3000.com/plugin) (the presets were made with v0.0.12) and **sign in**. The Foxy Lady and electric Layla presets need that, see below.
2. Download the `.t3kpreset` files from [`presets/`](presets).
3. In the app, open the plugin settings, click **Open presets folder** and put the files there.

They show up in the preset list. A file with the same name as one of your own presets would replace it.

### Foxy Lady and electric Layla download their captures

The amp and pedal captures in these presets are other people's work, and their licence doesn't allow re-uploading them. The presets only point to them, and the app downloads them from TONE3000 with your account:

| Preset | Capture | Model |
|---|---|---|
| Foxy Lady (both) | [ThroBak Fuzz Haze](https://www.tone3000.com/tones/throbak-fuzz-haze-complete-gain-sweep-14-captures-pre-gain-on-off-calibrated-114690) by virgilkane | `Fuzz Haze_Fz Max` |
| Foxy Lady (both) | [Marshall JTM 45/100 Super 100 Amplifier 1966](https://www.tone3000.com/tones/marshall-jtm-45100-super-100-amplifier-1966-56237) by AmalgamAudio | `MRSH SA100 I Edge BAL CAB` |
| Layla (electric, ribbon) | [Mojotone 5F1 Style Champ](https://www.tone3000.com/tones/mojotone-5f1-style-champ-70819) by chrisvdw | `Input 1 Vol 10 Ribbon` |
| Layla (electric, SM57) | the same Champ | `Input 1 Vol 10 off axis 57` |

If a block shows **Retry**, you were probably signed out. Sign in, load any other preset, then load this one again (Retry alone keeps failing). If that doesn't help, download the model from its page and drop the `.nam` file onto that block.

The other four presets are complete and work offline.

## Getting a good sound

- **Pickup:** bridge, with volume and tone fully open. Foxy Lady was fitted on bridge chords plus some single-note lead.
- **Input level:** my hardest strums reach the very top of the interface's range (0 dBFS). If yours is set lower, turn up the input in the app, mostly for Foxy Lady and both kinds of Layla.
- **Crunch in electric Layla:** use the input knob. It is set to -3 dB, where single notes start to break up. Up to 0 gives more, around -12 is cleaner.
- **Noise gate:** the gates in Foxy Lady (-51 dB) and electric Layla (-54 dB) are set for my room's noise. Raise the gate if you hear hum between notes, lower it if notes get cut off.
- **Spread** is on in every preset except *Foxy Lady (amp as captured)*. It makes one guitar sound like two. Turn it off for a plain mono guitar.
- **Volume:** the presets are not level-matched. Foxy Lady and electric Layla are the loudest and Another Brick (EQ) the quietest, about 20 dB apart, so **turn down before you switch to a loud one**.

## How they were made

I made them with [Claude Code](https://claude.com/claude-code), which wrote the scripts and did the measuring:

1. Split the guitar out of the original recording with [Demucs](https://github.com/adefossez/demucs).
2. Record my Strat dry, with no effects.
3. Compare the two average spectrums and build the chain that closes the gap: an impulse response, the app's EQ, or captures of similar gear to what was used on the record.
4. Render my dry take through the real TONE3000 plugin, measure again and correct.

A few details:

- **Another Brick (IR)** is one impulse response that corrects the Strat's frequency balance. There is no amp in it.
- **Layla Unplugged** is a correction with modelled acoustic body resonances, then a tiny hand-written NAM model that works as a limiter, then a short room. Without the limiter, lifting the treble turns every pick attack into a loud click.
- **Electric Layla** follows the [session engineers' account](https://www.soundonsound.com/techniques/classic-tracks-derek-dominos-layla): tweed Fender Champs, with SM57s among the mics. It is made for the riff and the solo, not the piano ending. It was fitted on other things I had recorded, not on the riff itself, so it may change.
- **Foxy Lady** follows the gear listed for the record: Fuzz Face, Marshall JTM45/100, 4x12 cab.

TONE3000 has no compressor, delay or modulation, so those parts of a record are missing.

No audio from the records is included.

## Licence

[MIT](LICENSE) for the presets and the impulse responses inside them. The linked captures belong to their authors and stay under TONE3000's T3K licence.

This is a fan project. It is not affiliated with TONE3000, Fender, or any of the artists or brands named here.
