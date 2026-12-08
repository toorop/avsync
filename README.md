# AV Sync Test

**Live: [avsync.dppst.com](https://avsync.dppst.com)**

![AV Sync Test](public/og.png)

A browser test for audio-video sync, built around a film clapperboard. The board snaps shut at the exact moment the browser believes each clap leaves your speakers or headphones. Slide the picture until clap and snap land together: the number you read is the delay you will see in YouTube and other browser videos. It is handy for catching Bluetooth headsets that drift out of sync.

## Features

- Clapperboard test with a slider (−100 to +500 ms) and the latency the browser already knows (`AudioContext.baseLatency + outputLatency`).
- Rough tapping check: tap on the sound alone, then on the picture alone, and get the difference.
- Measurement log kept in `localStorage`, to spot a delay that drifts over time.
- Fixes for Windows, macOS, Linux (PipeWire, PulseAudio), Android and iOS, with the visitor's system selected automatically.
- No cookies, no analytics, no third-party requests: fonts are self-hosted.

## How it works

Claps are scheduled on the Web Audio clock. `AudioContext.getOutputTimestamp()` maps that clock to `performance.now()` at the moment the browser expects the sound to come out of the device. The clapstick is drawn closed at that moment, plus the slider offset. If the browser's latency estimate is right, the offset that looks in sync is close to zero. If it is wrong (a common Bluetooth problem), the offset you need is the uncompensated delay.

## Run locally

It is a static site, with no build step:

```sh
npx wrangler dev        # or any static server pointed at ./public
```

## Deploy

Hosted on Cloudflare Workers (static assets only). `wrangler deploy` publishes `./public` to the custom domain set in `wrangler.toml`.

## Licence

MIT. See [LICENSE](LICENSE).

Made by [Stéphane Depierrepont](https://github.com/toorop), independent developer: [dppst.com](https://dppst.com).
