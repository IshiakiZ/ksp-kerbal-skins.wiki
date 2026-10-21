# How it works

## What it does

A kerbal's head is drawn with one picture (one for the men, one for the women) that has the skin, the
hair and the inside of the mouth all on it. For each skin colour in use the mod makes a copy of that
picture in which only the skin (and since 0.2.0 the hair: below) is changed: every point that is the kerbals'
own yellow-green is given the new colour, as light or as dark as it was, so the shading round the eyes and under
the hair stays; lips, teeth, tongue, eyes and suits are left alone. The copy goes to that kerbal's head and
nowhere else.

Everything that shows the kerbal shows the new skin: the view from inside the cockpit, the portraits at
the bottom right, and the kerbal outside the ship.

**Skin in shade** (since 0.2.0). Light goes into skin and comes out again a little way on, the red of it furthest, through
the blood: so skin in shadow is warmer and redder than its lit colour merely darkened, most at a shadow's edge (the red rim of
a shadow across a face, which painters and the makers of film's digital faces both put in). The picture's own shading (round
the eyes, under the hair, along the jaw) is given that: red darkened by a little less than the shade, blue by a little more
(the shade to the powers 0.88 and 1.12). For people's colours of skin only, browns and tans: a green or blue kerbal's flesh is
no one's to know. Tried on the game's picture outside it: the shadows round the eyes and along the jaw warm brown, not grey.

**The hair** (since 0.2.0) is changed in the same copy. It is drawn on the head picture a strand at a time in a dark
brown: on the men's picture all across its upper part, on the women's in three pieces (the head's, a bun's and a strip's)
in a ground of unused picture of a flat dark grey-green. Where it is: on the men's, what is dark above the lower third
(below it are the face's lower edge and the mouth's black band, lips, teeth and tongue); on the women's, what is dark and
warm (redder than green, greener than blue, though not as red as the lips) or nearly black without the ground's green.
Only what is so over at least half of its neighbourhood counts, not a speck (a block of the picture's compression, a dot);
and near that, out to some thirty points past its edge, is the zone the hair covers (not as far as the shading round the
eyes). In that zone each point is taken as hair and skin mixed by how light it is, the hair as dark as the picture's hair
and the skin as light as plain skin, and given the new hair and the new skin in the same mix: the strands keep their
lighter and darker lines, softer for light hair (as light hair is: the light goes on through it), never so bright that
the colour is lost in white; the hairline keeps its soft edge, with a little of the hair's shadow on the skin below.
Tried first on both of the game's pictures in a copy in Python: with the hair found by its hue, as the skin is, the dark
hairline was taken for skin in shadow (a dark rim under blond hair) and the compression's blocks came out as black specks;
with the women's hair looked for only in the upper part, as on the men's, her bun and the darkest of her crown stayed dark
brown.

**Other mods' heads** (since 0.2.0). A mod that gives kerbals heads of its own (TextureReplacer's head packs, for one) puts
its own picture on the same mesh the game draws a head on (the men's `headMesh01`, the women's `..._polySurface51`), under a
name of its own. Such a head is known by its mesh, and its skin by its own colours: the hue most of its coloured points have
(skin is most of a head's picture: the face, the ears, the neck), found from a count of the hues of the points with some
colour to them and neither near black nor near white, each counted by how much colour it has; and its plain lightness, the
middle of those points'. Then it is coloured as the game's own are, round its own skin's hue instead of the kerbals'
yellow-green, wrapping past red where a person's skin lies. Its hair is left as that mod drew it: where hair is on another
mod's picture is not known.

## What it costs

Next to nothing while nothing changes (finding the kerbals: below). A new colour is a million points of arithmetic, done on another thread
(the game does not wait for it; the kerbal changes a moment later), and a picture of 5 MB on the
graphics card for as long as a kerbal wears it. While a slider is dragged a copy is made for about every
tenth colour passed through; the ones nobody is wearing are thrown away after four seconds.

Finding the kerbals to colour, twice a second: in flight they are the crews of the craft that are loaded, read from the
craft. Everywhere else (the opening screen, the buildings of the space centre) the scene itself is looked through, every
five seconds, the kerbals found kept between, and each kerbal's head pieces and eyes with them. Looked through twice a
second, as it first was before 0.2.0 came out, in the assembly building with a craft of 230 parts each look went through
every object in the scene three times over, 7 to 10 ms, and the dressing that followed gathered each kerbal's pieces again,
3.5 to 4.3 ms more, a hitch every half second (measured 2026-10-20, 6 of 362 frames over 20 ms); every five seconds, 1 of
404 frames over 20 ms, and none of the next 394.
