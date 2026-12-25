# Christmas Show: the prompt

Open Claude Code, Antigravity or Codex in a new empty folder and put your photo there as `me.jpg`. Head and
shoulders on a plain light background works best. Change the two values at the top of the prompt: the photo
file name, and the words written under your photo. Then paste the whole prompt.

```
PHOTO: me.jpg
MESSAGE: Merry Christmas

Build a Christmas light show website from my photo (PHOTO above) and my words (MESSAGE above). Use one
index.html with plain HTML, CSS and JavaScript on a single full-screen <canvas>: no libraries, no build step,
no sound files, and nothing uploaded anywhere. Bake my photo into photo-data.js as
window.PHOTO_SRC = "data:image/jpeg;base64,..." and my words as window.LIGHTS_MESSAGE = "...". That way the page
works when I double-click it. Also accept ?text=... in the address to change the words.
Everything that lights up is made of LIGHT BULBS: my photo, the hat, Santa, his sleigh and reindeer, the elves,
the trees, the hearts and the words. The sky and the city are the only backdrop. The show starts by itself,
with no start screen.

HOW A BULB LOOKS (use this for every light)
- A solid round LED in its colour, with a smaller, lighter centre when the radius is over 1.3 px.
- Its glow goes onto a quarter-size bloom canvas. Each frame, blur that canvas twice (2 px and 7 px) and add it
  over the scene with 'lighter', so every bulb softly glows. Fall back to an unblurred add if canvas filters
  aren't supported.

THE BACKDROP (drawn once into an offscreen canvas)
- A night sky from deep navy to violet. Soft, dreamy aurora hazes in mint, periwinkle, pink and violet, added
  with 'lighter'. A pale moon with a halo at the top right. A warm pink glow along the horizon.
- A snowy city skyline along the bottom: near-black buildings with random warm lit windows and white snow caps.
  The buildings in the middle 68% of the screen stay LOW (2 to 5% of the screen height), so the words never
  overlap them. The buildings at the sides can be taller. Then a snowy ground and a soft vignette.
- Over the backdrop: about 200 twinkling stars (the bigger ones get cross glints), 22 slow, soft bokeh orbs,
  an occasional shooting star, and 240 snowflakes of mixed sizes falling and swaying (drawn last).

THE SHOW, IN ORDER
1. Coloured string lights along every rooftop switch on one by one as three tiny elves walk along the roofs
   and hang them. Each elf is a 7-wide pixel sprite made of bulbs (white pompom, red hat, skin face, green
   suit, gold belt, orange shoes, two walking frames). The elves jump for joy when the hat lands and at the
   first HO HO HO.
2. Two 3D Christmas trees in the bottom corners (see below) burst out of a small firework and gather into
   shape.
3. MY PHOTO is built from bulbs that rise from the rooftops like drones and fly into place. See THE PHOTO.
4. A Santa hat made of bulbs drifts down from the sky like a falling leaf, swaying and turning, settles on my
   head, and then keeps hovering gently, as if floating on air. Photo bulbs under the hat fade out once it lands.
5. 3D Santa (see below) enters small from the top-left corner on a smooth curve and grows as he joins an
   elliptical orbit around my photo. On his first pass under the photo, going left to right, he WRITES MY
   MESSAGE. Each letter bulb drops from the sleigh as he passes over it and eases into place.
6. Then he keeps orbiting forever. Across the bottom he is in front and full size. Up the right side he goes
   away from me, across the top he is behind the photo (smaller and dimmer, drawn before the photo), and he
   comes back down the left side. He turns smoothly at the sides and never flips. A slow, layered bob makes
   him float. A sparkle trail of gold dust follows the sleigh, heavier while he writes.
7. Every 6.5 seconds, HO HO HO appears above him in red, white and gold bulb letters. Each word pops in with
   an overshoot and leaves fading echo copies that grow outwards. Rings of bulbs spread from his mouth like
   sound waves. This is animation only, with no voice.
8. BETWEEN HO HO HOs he spreads red HEARTS made of tiny lights and floating wishes (Love, Happiness, Good Luck,
   Joy, Peace, Success, Health, Warm Hugs), three per gap. The hearts fly to random points on my photo, pop
   gently and drift down. The wishes settle either side of my face in a script font with a soft pink glow and
   a small red heart.
9. A small round glass Replay button appears at the bottom right, next to the sound button.

THE PHOTO (crisp, not washed out)
- Find the person and keep the whole photo, never cropping the head. Leave headroom above it for the hat.
- Sample the photo onto a dense grid, with bulb spacing of about 4.5 units on a 560-unit-wide photo. Shrink the
  image in halving steps, so each bulb gets the true average colour of its patch. Add a touch of contrast and a
  warm tint. White background bulbs and the deepest shadows stay as gaps.
- Photo bulbs get a very low bloom (0.05) and no bright centre, so my face stays sharp. Each bulb gently
  shimmers.
- The photo is as big as possible in the upper part of the sky, about 64% of the width on a laptop.
- HAT FIT: find the top of my head and its width from the photo (person pixels differ from the corner
  background colour). Scale and place the hat on top of my hair. The hat is a red curved cone with a white
  furry brim and a white pompom. Draw it sharp at 2x size and average it down the same way as the photo.

THE 3D CHRISTMAS TREES (a slowly turning cone of bulbs with real depth)
- Big tree at the right (height about min(40% of the screen height, 36% of the width)), and a slightly smaller
  one at the left, which turns the other way.
- A point cloud of about 760 tiny green bulbs on a cone with 7 tiers. Most bulbs sit on the surface and some
  dimmer ones are inside. Add two spiral ribbons (warm white and gold, half a turn apart, 4.5 turns), red,
  gold, blue and pink ornament balls, and a bulb trunk.
- Six wrapped presents in a ring around the foot of the tree, turning with it. Each one is a real 3D box of
  bulbs with a ribbon cross on every face and a bow on top.
- Every frame, rotate the points about the trunk and apply perspective. Tilt the camera slightly, so the far
  side sits a little higher. Far bulbs are dimmer and smaller with less glow. Draw them in three depth layers,
  back to front.
- The star on top always faces me. It is a 5-point bulb star with a radial glow, eight thin lens-flare rays
  that slowly turn and pulse, and a little fountain of gold and white sparks.

3D SANTA (a solid model made of bulbs, never a flat cut-out)
- Build him from real 3D shapes covered with bulbs about 3.3 units apart: ellipsoids (Fibonacci sampling),
  tubes and cones, rings and boxes. Every bulb stores its surface normal.
- SLEIGH: a curved red hull with two side walls (a gold stripe), a raised seat back, a front that sweeps up
  into a curl, a gold rim along the top, a dark red floor inside, and gold runners with struts. The walls are
  double-sided, so you can see inside from above.
- SANTA, turned a little towards me: a red body with a dark belt and gold buckle and white fur down the front.
  A round head with a skin face, eyes, rosy cheeks, a nose and a big white beard and hair. A red cone hat with
  a white fur rim and a pompom. Red arms with white cuffs and white mittens holding the reins.
- Behind him, a gift sack and two presents.
- TWO REINDEER side by side. Each has a rounded body with a pale belly, a white tail, a neck, a head with eyes,
  a snout, ears and branching antlers, a red collar with a gold bell, and four legs that swing from the
  shoulders and hips as they gallop, with the body bobbing. One is Rudolph, with a big glowing red nose.
- REINS from each mitten to each reindeer's collar.
- Every frame, turn the whole model to face the way he is flying, then apply perspective and a slight camera
  tilt. Light each bulb from the upper left with 5 brightness steps. Hide bulbs on the far side of their own
  surface. Sort all bulbs by depth and draw them back to front.
- So, flying round my photo, he shows his side across the bottom, a three-quarter view at the corners and his
  back across the top, always with volume.

THE WORDS (my MESSAGE)
- Written in Dancing Script (Google Fonts, bold), sampled into a grid of TINY multicoloured Christmas lights.
  Each bulb gets a random colour from red, gold, green, blue, pink, warm white, orange and purple, and twinkles
  on its own. A soft band of light sweeps across the words every few seconds.
- Use one line on wide screens, and split into two lines on narrow ones if there are several words. The words
  fill about 60% of the width and sit in the band between the bottom of the photo and the elves' rooftops,
  never overlapping the buildings or the elves.
- Wait for the font before building (up to 1.5 s), and rebuild when it arrives.

HEARTS
- Each heart is a cluster of tiny red bulbs: deep red inside, a brighter red rim and a small pale highlight.
  Behind it is a soft HEART-SHAPED red glow, a pre-rendered blurred heart shape, never a square.
- Each heart slowly turns about its upright axis as it flies, so it shows its depth.

CLICK SNOW
- A click or tap anywhere (except on the buttons) makes a gentle puff of snow: about 26 small flakes burst
  outwards, slow down and drift down. A few are tiny six-armed snow crystals that turn, and a faint ring
  spreads out. Everything fades within 3 seconds.

MUSIC (synthesised live with the Web Audio API)
- Jingle Bells on a glockenspiel-like bell (a few inharmonic sine partials with quick decays), a triangle
  bass, and sleigh bells made from high-passed noise bursts.
- Loop it seamlessly with a lookahead scheduler. Start the music automatically where the browser allows;
  otherwise start it on the first click, tap or key press.
- A round glass sound button at the bottom right shows only an SVG speaker icon (with waves when playing, an
  X when muted), and reflects whether music is actually playing.

SMOOTHNESS AND SCREENS
- Use requestAnimationFrame with frame-time capping, and pre-render anything static. Cap the device pixel
  ratio at 2.
- Make it work on laptop and phone screens, and rebuild on resize.
- Add ?t=N to jump ahead N seconds for testing.

When it's done, start a local server (python3 -m http.server) and open the page in my browser.
```

Make it yours: change `MESSAGE` to "Happy New Year", "Happy Birthday Riya" or "Season's Greetings". Or ask
for things like "make Santa fly faster", "add more elves", "make the trees taller" or "use a snowy pink sky
instead".

Why a local server: some browsers block reading pixels from a photo opened as a plain file. Baking the photo
into `photo-data.js` avoids that, so after the build you can simply double-click `index.html`.
