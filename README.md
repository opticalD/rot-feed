# Rot

An endless swipe feed where every reel is a live GPU shader: liquid chrome, oil marble, a kaleidoscope tunnel, a neon cave, a ring loop and an aurora lake. A brain-cell counter ticks down as you scroll.

**Play it:** https://opticald.github.io/rot-feed/

- **Trip mode:** tap the note and pick a song file you own. It plays through tape wobble, a phaser, ping-pong echo and a big reverb, and the visuals zoom, warp and shift colour with the bass.
- **It learns you:** visuals you linger on or like come up more often.
- **Rare drops:** about 1 in 8 reels is a golden rare drop.

The last two are lifted from research on why short-video feeds are hard to put down. Roberts & David (2025, *International Journal of Human–Computer Interaction*) found that effortlessness, recommendation accuracy and serendipity drive addictive use of TikTok, Reels and Shorts. Su et al. (2021, *NeuroImage*) found that personalized videos activate the brain's reward area (VTA) more than generic ones. The counter is the honest part.

All accounts, captions and numbers in the feed are made up.

## Files

- `index.html`: the whole app, one file with no build step.
- `ios/`: Capacitor 6 iOS shell. Run `npm install && npm run sync`, then open `ios/App/App.xcworkspace` in Xcode.
