# 3Dsimul: Brownian Motion

*[Srpski / Српски](README.sr.md)*

3Dsimul is a 3D simulation of a gas: molecules flying, colliding and bouncing inside a box you
look into, in real physical units. It shows the molecular motion behind Brownian motion, the random
jiggling of small particles in a gas or liquid. That jiggling is caused by molecules in constant chaotic
motion hitting them from all sides. Einstein's explanation of it in 1905 helped prove that molecules are
real.

Since version 1.1 (December 2026, 35 years after the original) it shows Brownian motion itself too: a big
molecule in the middle of the gas, kicked and turned by every molecule that hits it, with a gold trail of
its random walk.

<a href="https://zorand.github.io/Petnica/3dsimul-embed.html"><img src="3dsimul-live.gif" width="480" alt="3Dsimul running: a big gold molecule drifting among blue gas molecules"></a>

*Click it to run the live simulation. GitHub can't run it inside this page.*

- **Run it in a browser:** [zorand.github.io/Petnica/3dsimul.html](https://zorand.github.io/Petnica/3dsimul.html).
  It's one HTML file, with nothing to install or build, and it fills the browser window.
- **Embed it** in your own page (no menus; ? opens About, 3D the simulated space, D the gas panel):
  `<iframe src="https://zorand.github.io/Petnica/3dsimul-embed.html" width="800" height="450" allowfullscreen></iframe>`
  Start-up settings go in the URL: `T` (K), `P` (kPa), `width` (1–10 screen widths, default 4), `gas` (H2, He, CH4, H2O, Ne, N2, O2, Ar,
  CO2, Kr, Xe, SF6), `particles` (0–2), `diameter` (pm), `mass`, `transparency` (0–95 %), `moltransparency` (0–99 %, default 50), `highlight` (collision highlight, 0–100 %, default 20), `panel=closed`, `lang`
  (`sr`, `sr-Cyrl`, `en`). For example, nitrogen on a summer day in Santa Barbara (25 °C, 1040 mbar) in a space 3 screen widths wide:
  `<iframe src="https://zorand.github.io/Petnica/3dsimul-embed.html?T=298&P=104&width=3&gas=N2" width="800" height="450" allowfullscreen></iframe>`
- **Android:** [3Dsimul: Brownian Motion on Google Play](https://play.google.com/store/apps/details?id=com.sabacdroid.petnica3dsimul)
  (in review as of December 2026).
- **The 1991 original:** the Turbo C source [`3dsimul.c`](3dsimul.c). Original converted to java script (still runs much faster): **Run it in a browser:** [3dsimul petnica 1991](https://zorand.github.io/Petnica/petnica1991.html).

## 1991: a week at Petnica

Zoran Dimitrijevic wrote 3Dsimul in July 1991 as a high-school physics seminar project at
[Petnica Science Center](https://petnica.rs) near Valjevo, while Yugoslavia was falling apart. It took about
a week, much of it without sleep, "mostly between swimming, basketball, playing games, exploring the great
mud cave" (from the original readme). It was also how he learned C.

It is Turbo C with Borland's BGI graphics, on a VGA screen of 640×350 pixels in 16 colours, drawn with the
small stroked `LITT.CHR` font. The menus were in Serbian only; the remake adds English.

The idea was a real 3D model, not a flat one. The screen is the front wall of a truncated pyramid whose tip
is the viewer's eye, so the molecules further away look smaller, and the program measures the gas's speed,
temperature and pressure from the motion itself.

## 2026: the remake and the bugs

In 2026 the program was ported line by line to HTML/JavaScript and then remade. Two versions live here:

- [`petnica1991.html`](https://zorand.github.io/Petnica/petnica1991.html) is the straight port, bugs
  included, kept as a museum piece. It also has a toggle to a fixed physics mode.
- [`3dsimul.html`](https://zorand.github.io/Petnica/3dsimul.html) is the modern version, and the one the
  Android app ships.

The port made the 1991 bugs visible. An earlier version of the collision code had worked, but a refactor
just before the seminar deadline broke it, and there was no time left to find the bug. The structure was
right: average the two velocities to get the centre-of-mass velocity, then mirror the bounce off the
contact plane, "angle in = angle out". The slips were the kind a refactor introduces:

- **The centre-of-mass velocity was never added back.** After a collision the pair's total momentum was
  always zero, and if the same pair touched again, both molecules stopped dead.
- **`#define ABS(x) x<0 ? (-1)*(x) : (x)` has no parentheses**, so `ABS(a+b)/2` flipped negative averages
  without halving them.
- **Three 2D reflections (in the xy, xz and zy planes) are not one 3D reflection**, and one component was
  overwritten.
- **Smaller ones:** there was no "are they approaching?" test, so overlapping pairs could stick. Integer
  divisions made the depth scaling all-or-nothing. The temperature came from the last molecule in the loop,
  and the running sums were never reset.

Over 100,000 random collisions, the 1991 code changed momentum in every one of them and energy in every
one, raising the energy by 33% on average. The simulation still looked alive only because molecules keep
leaving the box and are replaced with fresh ones.

The remake uses the textbook elastic collision of equal hard spheres. The two molecules swap their velocity
components along the line between their centres, and only if they are approaching:

```
rel = (va − vb) · n        // n: unit vector between the centres
if (rel < 0) { va −= rel·n;  vb += rel·n }
```

That is the same mirror bounce the 1991 code was aiming for, done once in 3D, with momentum and energy
both conserved.

## Features

**Physics, in real units**

- Each ball is one molecule at its real kinetic diameter. The default is hydrogen, H₂, 290 pm across.
- **Settings** has Temperature (K), Pressure (kPa), Time step (fs: the real time per step, default 64, so
  everything runs about 10¹² times slower than reality), Screen width (pm), Relative molecular mass,
  Molecule diameter (pm), View angle (degrees) and View depth (pm), and the two Brownian particle settings
  below.
- The number of molecules follows from the ideal gas law, N = PV/kT (2 to 99,999). Speeds are
  Maxwell-distributed for the chosen temperature and mass.
- The box is open, like a window into a larger gas. Molecules enter through every face of the pyramid,
  the near wall included, at the rate and with the speed distribution of a real gas at that wall, so the
  density stays uniform from front to back.
- Collisions use a spatial hash grid, O(n) per step. Fast molecules move in substeps of at most
  0.4 diameters, so they can't pass through each other.

**The Brownian particle**

- Set **Brownian particle (pm)** to its size (0 turns it off) and **Particle rel. mass** to its mass
  (default 100). Try 4000 pm with a denser gas, for example 2000 kPa.
- It is a big molecule: a rigid chain of about a hundred atoms, folded at random like a globular protein.
  It starts at rest in the middle of the view, half way back, and stays near that depth.
- Every molecule that hits one of its atoms bounces off elastically and gives it a kick and a spin, so it
  drifts and tumbles. More hits from one side push it the other way, until the other side catches up.
  At 4000 pm it is hit about 4 times a second at 500 kPa and about 19 times a second at 2000 kPa.
- A gold trail shows its path over the last minute. Molecules in front of it are drawn faded, so the gas
  doesn't hide it.

**The D panel (press D)**

- It shows the measured mean speed (m/s), the temperature T = m⟨v²⟩/3k, the pressure (the kinetic part
  plus the hard-sphere collision virial, so dense gases read above the ideal-gas value) and the simulated
  time that has passed.
- Each bar shows the measured value against the expected one, marked by a black line.
- Drag a bar up or down to change the gas while it runs. Temperature and speed heat or cool the gas.
  Pressure compresses or expands it, adding or removing molecules.

**Seeing it**

- Molecules are lit 3D spheres rendered with WebGL, with a 2D fallback. Near molecules are bright and far
  ones fade into the dark.
- The gas colour follows the measured temperature: icy blue when cold, blue at room temperature, red when
  hot (mostly red at 1000 K).
- Every collision flashes both molecules and plays a click, panned and louder when the collision is near.
- **Slow-motion replay** (the hourglass button or U): at most every 3 seconds, the view turns to the
  nearest collision, zooms in and replays it about 6 times slower, then zooms out. The colliding pair is
  drawn solid and bright, and every other molecule is faded.
- **Simulated space**, a link in the 3Dsimul box: an outside view of the whole
  simulated volume (the cut pyramid, the eye and the molecules) that turns by itself. Drag it to turn it
  yourself. Subtitles under it tell the story of the project and the physics, and you can step through
  them by swiping or with the arrow keys.

**Everything else**

- English and Serbian. The choice is made from the device language, and the pull-down in the 3Dsimul box
  switches it. Serbian is written without diacritics, because the 1991 font is ASCII only.
- It works with touch, mouse and keyboard: arrows, Enter, Esc, D, Space (pause), R (restart), U (replay),
  Z (sound), F (full screen) and L (language).
- No ads and no tracking, and it works offline ([privacy policy](android-privacy-policy.txt)).

## How the physics was tested

The fixed physics was checked numerically, with headless test runs of the real page code.

1. **Single collisions.** The same 100,000 random collisions were run through the 1991 code and the new
   code. The 1991 code broke momentum and energy in 100% of them, and when one pair collided over and
   over, the energy went to zero after the second hit. The new code conserved both in 100% of them, to
   rounding error (the mean energy ratio after/before is 1.000).
2. **Uniform density.** With 400 molecules over 2,000 steps, the gas density in each tenth of the
   pyramid's depth was compared with the volume of that slice. It is the same within 1–3% through most of
   the depth, and within 7–9% in the two thinnest slices nearest the eye, where the samples are few. The
   1991-style spawning left the front about 3 times denser than the back.
3. **Measured against expected.** Hydrogen was simulated for 1,500 steps at each setting, and the
   measured values were averaged after the first 300 steps:

   | Set | Molecules | Measured T | Measured P | Mean speed (expected) |
   |---|---|---|---|---|
   | 300 K, 101 kPa | 12 | 295 K | 98 kPa | 1750 m/s (1782) |
   | 300 K, 500 kPa | 61 | 295 K | 496 kPa | 1762 m/s (1782) |
   | 1000 K, 500 kPa | 18 | 1011 K | 500 kPa | 3271 m/s (3254) |
   | 100 K, 500 kPa | 182 | 103 K | 521 kPa | 1042 m/s (1029) |
   | 300 K, 50 MPa | 6067 | 293 K | 77 MPa | 1759 m/s (1782) |

   The temperature, pressure and the Maxwell mean speed √(8kT/πm) agree within a few percent, the
   statistical noise of a few dozen molecules. At 50 MPa (about 500 atmospheres) the gas is so dense that
   the molecules' own size matters, and the pressure reads about 1.6 times the ideal-gas value, as hard
   spheres should. A closed box would read higher, about 1.9 times by the Carnahan–Starling equation. In
   the open box, molecules near the faces have no partners outside to collide with.
4. **The Brownian particle.** 2,000 random hits on the big molecule conserved the total energy
   (the molecule's, plus the big molecule's movement and spin) to 10⁻¹⁵.
5. **On screen.** Every change was also checked by driving the page in a headless browser at phone and
   desktop sizes, in portrait and landscape, with screenshots.

---

© 1991, 2026 Zoran Dimitrijevic. Android app published by SabacDroid.
