# Limits

* Flight only. The kerbals on the game's opening screen are not changed (the astronaut complex and the
  crew lists show no faces).
* Tried on 2026-10-07 with the stock heads: a man and a woman in their seats, the portraits, and a man
  outside the ship.
* **Other mods' heads** (since 0.2.0) are known by the mesh they are drawn on and their skin by its own colours. Tried on
  2026-10-19 without such a mod installed: Bill's head given a picture of another name, the game's own with its skin turned a
  person's light tan, on a copy of its material, as TextureReplacer's head packs do it: its skin was found at hue 0.085 (the
  tan's own 0.064), and coloured the dark brown kept for him as his own head was; with the mod off, the tan showed. Not yet
  with TextureReplacer itself or a real head pack, whose pictures may lay the face out differently (the skin is still found
  by its colour, wherever it is); their hair is left as drawn.
* The hair (0.2.0) is found by where and how it is drawn on the game's own two head pictures; another head's hair would
  not be. Tried in the game on 2026-10-18 (Mac): a woman, Bill and Bob in the Kerbal X with people's skin and their own
  hair, and with hair chosen outright (the woman blond on light skin, Bill red, Bob grey): the portraits right, both
  heads. Not looked at: the cockpit view, a kerbal outside the ship, Windows.
* Eye colour (0.2.0) is on the pupil: a kerbal's eye is a white ball with a big dark pupil of its own, with no iris and no
  picture to paint one on, so its colour is the whole pupil's, kept dark. Tried in the game (2026-10-18): the portraits the
  game draws, written out at their own size (256 by 256), a woman's blue and Bill's brown against the game's black.
* **Windows:** tried on Windows 11 (KSP 1.12.5, 2026-10-09): with "any colour" for each their own, the
  kerbals in the pod on the pad had skins of their own colours in their portraits, and the setting was
  kept across a restart; the log had nothing from it. Not looked at there: the cockpit view, a kerbal
  outside the ship, a colour chosen for one kerbal.
* **Linux:** it is plain C# and asks only the game itself for things (no shader, no library of its own), so
  it should work there as on a Mac and Windows; it has never been run there.
