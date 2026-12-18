# Rot

An endless swipe feed where every reel is a live GPU shader: liquid chrome, oil marble, a kaleidoscope tunnel, a neon cave, a ring loop, an aurora lake, a hypnosis spiral, a lava lamp, a synthwave sunset and an endless fractal zoom. A brain-cell counter ticks down as you scroll.

**Play it:** https://opticald.github.io/rot-feed/

- **Music (the note button):**
  - **Mic:** Rot listens to music playing around you (Spotify, a speaker, anything), so the visuals react to the real beat. Audio only goes to an analyser; nothing is recorded.
  - **Song file:** plays a file you own through tape wobble, a phaser, ping-pong echo and a big reverb.
  - The mic doesn't work inside the claude.ai artifact preview.
- **It learns you:** visuals you linger on or like come up more often.
- **Animal brainrot:** about 6 in 10 reels star an animal (36 of them) that spins, bounces, stares, rains, parades, orbits or does zoomies, or a made-up hybrid like Rospo Razzo the rocket frog, with its own lore.
- **Rare drops:** about 1 in 8 reels is a golden rare drop.
- **Aura:** likes, rare drops and scroll streaks earn aura points, praise and confetti, plus the odd kind reminder to drink water.

The last two are lifted from research on why short-video feeds are hard to put down. Roberts & David (2025, *International Journal of Human–Computer Interaction*) found that effortlessness, recommendation accuracy and serendipity drive addictive use of TikTok, Reels and Shorts. Su et al. (2021, *NeuroImage*) found that personalized videos activate the brain's reward area (VTA) more than generic ones. The counter is the honest part.

All accounts, captions and numbers in the feed are made up.

## Files

- `index.html`: the whole app, one file with no build step.
- `ios/`: Capacitor 6 iOS shell. Run `npm install && npm run sync`, then open `ios/App/App.xcworkspace` in Xcode.
