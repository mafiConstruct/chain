# CHAIN (playable prototype)

A one-button arcade score attack for the browser, desktop first. Canvas and WebAudio only, no assets, no dependencies.

Play: https://maficonstruct.github.io/chain/ (GitHub Pages)

Hold fire to rise, release to fall. The floor ends the run. Ammo is your altitude budget: it returns slowly while you are not firing and in bursts from kills.

- Red core: shoot it to build a chain.
- Blue pad: never shoot it. Land on it from above for a big bounce and full ammo.
- Gold diamond: shoot it within one second of your last kill for a bonus.

Five 20-second waves (WARM-UP, CROSSFIRE, BLUE TIDE, GOLD RUSH, STORM), then STORM continues. No win state. Controls: mouse steers, hold click or SPACE to fire, M mutes, P or Esc pauses. Best score is saved in your browser (localStorage, same browser only). Checked with one run and one reload, in one desktop browser, on the itch.io embed and on GitHub Pages; other browsers and privacy modes are not checked. Tip: fire in short bursts, holding non-stop empties ammo in about 1 second.

To run locally, open `index.html` in a desktop browser.

Inspired by one-button shoot-and-recoil games such as Downwell (recoil from the gun boots lets the player move in mid-air, per Fumoto's GDC 2016 talk). CHAIN is an unrelated small game with its own rules.

## Limits

- This is a prototype, not a validated game. No outside person has played it. I do not know if it is fun or fair.
- Sound was never heard.
- Touch input is not tuned. Mobile is not supported yet.
- `media/chain_clip_scripted.mp4` is a 30 s clip of a scripted controller run (not a human player, no sound).
- Balance numbers came from scripted bots, which are not players.

Made with AI assistance (AI Assisted). MIT license.
