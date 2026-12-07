# 3DSIMUL: 3D simulacija Braunovog kretanja

## 3Dsimul: Simulirani prostor / Simulated space

The text shown as subtitles in the "Simulirani prostor" view of [3dsimul.html](3dsimul.html) (source: `TXT.sr.subs` / `TXT.en.subs`). The Serbian is written without diacritics, as in the program.

3Dsimul je napravljen 1991. godine kao seminarski rad iz fizike Zorana Dimitrijevica u Istrazivackoj stanici Petnica, blizu Valjeva u Srbiji. Bilo je to u vreme kada je Jugoslavija pocinjala da se raspada. Zadatak je bio da se vizualizuje Braunovo kretanje, a seminar je trajao nedelju dana.

Braunovo kretanje je nasumicno kretanje sitnih cestica u gasu ili tecnosti. Robert Braun ga je 1827. godine video pod mikroskopom, kod zrnaca polena u vodi.

Cestica se trese jer je sa svih strana neprestano udaraju molekuli koji se haoticno krecu. Ajnstajn je to 1905. objasnio i time pokazao da molekuli zaista postoje.

Ovde gledamo same molekule gasa. Svaka kugla je jedan molekul (podrazumevano vodonik, H2) u svom kinetickom precniku od 290 pm.

Molekul leti pravo dok ne udari u drugi molekul ili u zid. Sudari su elasticni: ukupni impuls i kineticka energija ostaju isti.

Ekran je prednji zid prostora, a zadnji zid je mnogo veci: prostor je zarubljena piramida sa vrhom u oku posmatraca. Zato su dalji molekuli manji.

Prostor je deo veceg gasa: kroz bocne zidove molekuli izlaze i ulaze, a novi dobijaju brzine po Maksvelovoj raspodeli za zadatu temperaturu.

Broj molekula sledi iz jednacine idealnog gasa, N = PV/kT. Jedan korak traje nekoliko desetina femtosekundi, pa je sve oko 10^12 puta usporeno.

Panel D meri brzinu, temperaturu i pritisak iz samog kretanja molekula. Pritisak sadrzi i doprinos sudara izmedju molekula.

Temperatura, brzina i pritisak mogu da se menjaju interaktivno: u panelu D povucite stubic gore ili dole. Sto je temperatura veca, boja se menja prema crvenoj, a sto je manja, molekuli su plavlji.

U Podesavanju moze da se promeni relativna molekulska masa (npr. 4 za helijum, 28 za azot), precnik molekula i sirina ekrana u pikometrima.

Svaki sudar se prikazuje i usporeno (dugme U), a ovaj prikaz pokazuje ceo simulirani prostor spolja.

## English

3Dsimul was written in 1991 as Zoran Dimitrijevic's high-school physics seminar project at Petnica Science Center, near Valjevo in Serbia. It was the time when Yugoslavia was starting to fall apart. The task was to visualize Brownian motion, and the seminar lasted one week.

Brownian motion is the random movement of small particles in a gas or a liquid. Robert Brown saw it in 1827 under a microscope, in pollen grains in water.

A particle jiggles because molecules in chaotic motion keep hitting it from all sides. Einstein explained this in 1905, showing that molecules are real.

Here we watch the gas molecules themselves. Each ball is one molecule (hydrogen, H2, by default) at its kinetic diameter of 290 pm.

A molecule flies straight until it hits another molecule or a wall. Collisions are elastic: total momentum and kinetic energy stay the same.

The screen is the front wall of the space, and the back wall is much larger: the space is a truncated pyramid with its tip in the eye. That is why distant molecules look smaller.

The space is part of a larger gas: molecules leave and enter through the side walls, and new ones get speeds from the Maxwell distribution for the set temperature.

The number of molecules follows from the ideal gas law, N = PV/kT. One step lasts a few tens of femtoseconds, so everything is slowed down about 10^12 times.

The D panel measures speed, temperature and pressure from the motion of the molecules. The pressure includes the contribution of collisions between molecules.

Temperature, speed and pressure can be changed interactively: drag a bar in the D panel up or down. The hotter the gas, the more the colour turns to red; the colder it is, the bluer the molecules.

In Settings you can change the relative molecular mass (e.g. 4 for helium, 28 for nitrogen), the molecule diameter and the screen width in picometres.

Every collision is also replayed in slow motion (U button), and this view shows the whole simulated space from outside.

- [3dsimul.html](https://zorand.github.io/Petnica/3dsimul.html): the version being modernised, and the one the Android app ships. So far: only the fixed
  physics (the 1991 mode and its toggle are gone; see `petnica1991.html` for those); molecules are lit
  3D spheres rendered with WebGL (per-pixel sphere impostors; a 2D gradient fallback without WebGL), drawn
  under the 2D canvas that still renders the VGA menus and the parameter panel.
  Near balls are bright and far ones fade into the dark. Every collision flashes both molecules (with a short
  halo) and plays a panned glassy click: louder and lower when near. `Z` or the speaker key mutes (remembered);
  switching it on plays a sample click. Defaults are hydrogen at 300 K and 500 kPa (~61 molecules
  in 6400x3480x2500), so collisions are frequent enough to see and hear.
  On start-up the simulation runs one step, pauses, and the 3Dsimul box opens over it; closing the box
  leaves the paused gas (tap, Space or Simulacija starts it).
  The 3Dsimul box has a "Simulirani prostor" link: a slowly swinging side view of the simulated space
  (frustum, eye point, current molecules, sizes in nm) showing that it is a cut pyramid, not a cube. Any tap
  or key returns to the box. The gas colour follows the measured
  temperature: blue at room temperature, icier below ~250 K, turning red from ~450 K (mostly red at 1000 K).
- Real units (3dsimul.html only). A ball is one molecule at its kinetic diameter (H2: 290 pm = 100 world
  units). Podesavanje sets temperature (K), pressure (kPa), real time per 20 Hz step (fs, default 64, about
  10^12 times slower than real), box size, molar mass (default 2) and diameter (pm). The number of molecules
  follows from N = PV/kT (shown in the dialog, 2..99999) and the speeds from T and the mass. The D panel
  measures mean speed (m/s), T = m<v²>/3k, pressure (kinetic part plus the hard-sphere collision virial, so
  dense gases read above the ideal-gas value) and the real time elapsed; the bars compare v, T and P with
  the expected values (the black line); the numbers and bars show the mean of the last 200 ms, refreshed 5 times a second. Drag a bar up or down (mouse or finger) to change the gas live,
  x2 per 60 px, and Podesavanje follows: T heats or cools at constant N (P follows), v does the same via
  T (v ~ sqrt T), P compresses or expands at constant T (molecules added uniformly or removed at random). The 1991 grams-vs-J/K mix-up that made T read 1000x high is gone.

Both are a single-file HTML/JS port of Zoran's 1991 Petnica program (Turbo C + BGI, VGA 640x350, 16 colours).
Original source: [zorand/Petnica](https://github.com/zorand/Petnica) (`3dsimul.c`). Open [3dsimul.html](https://zorand.github.io/Petnica/3dsimul.html) in any browser; nothing to build.

## What is the same

- The VGA screen: 640x350 shown at 4:3, the EGA/VGA palette with the two `setrgbpalette` blues, the bottom menu
  (DESK / Podesavanje / Simulacija / Kraj), the about box, the PODESAVANJE dialog with its number editor and
  "Los unos", and the gas-parameter panel (`d`). Text uses the strokes decoded from Borland's `LITT.CHR` that
  shipped with the program, so the lettering is the original small font.
- Keys: arrows, Enter, Esc, `d`. Leaving the simulation restarts the menu at DESK; molecules and the running
  averages persist between runs, as in the C globals. "Kraj" drops to a `C:\PETNICA>` prompt (any key restarts).

## Physics modes (in petnica1991.html; keypad toggle, remembered)

- **1991** (default): a line-by-line port of `3dsimul.c`, bugs included: the unparenthesised `ABS()` macro in
  `menjajbrz()`, integer divisions (`zmax/(xmax/2-320)` is 0), stale velocities reused in `rnd()`, `zmax/2`
  where `ymax/2` was meant, the y projection scaled by 640 instead of 350 (only the top of the box is on screen),
  running `Vsr`/`Ek` sums that are never reset, T from the last molecule only, 16-bit wraparound in the editor,
  and the `Divide error` crash when Z-maksimum < 2500 or X-maksimum = 641. One deviation: `pow()` of a negative
  number gives 0 instead of a DOS math error.
- See PHYSICS.md for the 1991 collision physics vs the elastic collisions used now.
- **ispravljena** (fixed): elastic collisions of equal spheres, molecules entering through every face of the
  frustum with Maxwell-distributed speeds, the whole box projected, and Vsr / Ek / T = 2<Ek>/3k.

The simulation steps at 20 Hz (about what a 386 with an FPU managed); drawing interpolates at the display rate
on a high-DPI canvas.

## Touch

- `3dsimul.html`: no keypad. Tap a menu item to open it, tap a settings row to edit it (any bottom menu button
  closes Podesavanje like OK; the phone's number
  keyboard opens), tap the about box to close it. In the simulation, tap the D panel to hide it, tap anywhere
  else in the scene to pause / continue (the D key or the gauge button in the bottom left corner, shown only while the panel is hidden, brings it back). In the menu bar,
  3Dsimul and Podesavanje pause the simulation and open over it; closing them returns to the paused
  simulation, and only changed settings start it over. Simulacija pauses / continues, Kraj quits, and Esc
  (or Android Back) goes back to the menu; the speaker button in the scene's top right corner
  mutes the collision sound, the ⛶ button (browser only) goes full screen; both stay visible in the menu too. Keyboard: arrows, Enter, Esc, D,
  Z (sound), F (full screen on/off), Space (pause / continue, also the ❚❚ button). R or the ↻ button starts the gas over in the same box. Esc stops the simulation,
  and in the menu a further Esc leaves full screen; in Chrome/Edge it is claimed with the
  Keyboard Lock API so it does not also leave full screen (Safari/Firefox always exit on Esc).
- Uniform gas: the visible region is a frustum (far wall xmax x ymax at z=0, near wall 640 x 350 at
  z=zmax). It starts filled uniformly by volume and molecules enter through every face, near wall included,
  in proportion to the face's area, with flux-weighted Maxwell velocities, so density stays uniform with
  depth (1991-style spawning left the front ~3x denser). Balls are drawn with true perspective size.
- Slow-motion collision replay (hourglass button or `U`; empty hourglass = off, bright = on, remembered):
  every step's world (all positions) goes into a ring buffer. On a collision the simulation runs 10 steps
  ahead into the buffer, then the view zooms in on the collision, plays the 8 steps before and 10 after at
  3.5 steps/s (~6x slower) showing every molecule within 6 R of it in depth, with a low click at the impact,
  and zooms out. Every collision is replayed: others in the same step or in the steps already run ahead
  follow one after another (~6.7 s each), then the live simulation continues from the last step.
- No 1991 caps: up to 99999 molecules and any speed (exact while a step moves the fastest molecules
  < ~25 R, e.g. H2 at 300 K up to ~1500 fs per step). Collisions use a hash grid (O(n) per step) and fast
  molecules are integrated in substeps (≤ 0.4 R each, at most 64) so they don't tunnel. The corner readout
  shows molecules, physics ms per 50 ms step, substeps and fps.
- [petnica1991.html](https://zorand.github.io/Petnica/petnica1991.html) still has the on-screen keypad (Esc, arrows, D, Enter) beside or under the screen.
