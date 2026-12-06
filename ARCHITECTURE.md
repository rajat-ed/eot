# Architecture

The whole app is one file, `index.html`: about 260 KB of HTML, CSS and JavaScript. There is no build step and no framework.

## Dependencies

| Library | Version | Loaded from |
|---|---|---|
| Three.js | r128 | `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js` |

Everything else is written by hand: the noise functions, voxel meshing, models, audio, UI and saving.

## Main systems

| System | What it does | Key functions and data |
|---|---|---|
| **Eras** | 13 scenes with sky, terrain settings, plants, animals and notes | `P` (era array), `DOS`, `NEP`, `HZN`, `SKYT` |
| **Terrain** | Deterministic height field built from value noise. It adds mountains, local cliffs, gentle beaches, lakes, rivers and shallow seas. | `H(x,z)`, `vn()`, `hs()`, `tcol()` |
| **Biomes** | Classifies each spot as wet, mid, dry, mtn, shore, river, lake or sea (or reef, deep and land in marine eras) | `bioK(x,z)`, `bioAt()` (names) |
| **Plants** | Biome-aware lists per era. Plants are placed on a 5×5 grid and stamped as voxels. Positions are cached and shared with collision. | `BPL`, `plantsAt(a,b)`, `stamp()`, `blocked()` |
| **Chunks** | 16×16 voxel chunks, built within a time budget of about 5 ms per frame | `chunk()`, `faces()`, `manage()` |
| **Organisms** | Voxel models built from code. Parts (body, head, tail, legs, wings) are animated separately. | `E` (data), builders such as `thero()`, `quad()`, `fishM()`, `crocM()`, `insect()`; `entGeo()` |
| **Behaviour** | Activity choice: graze, browse, drink, go, look, hunt, flee, forage, perch, feed, fish, cruise. Also predator avoidance, separation between animals, canopy clearance for flyers, and tree perching. | `chooseAct()`, `lifeTick()`, `CLS`, `HAB`, `STRICT` |
| **Animation** | Gait tied to distance travelled: diagonal walk with foot lift, gallop at speed, hopping, swimming undulation, wingbeat bob | inside `lifeTick()` |
| **Player** | Walk, swim and drone modes. Collisions with terrain, plants and animal body capsules. | main loop, `canGo()`, `collideAnimals()` |
| **Sky** | Shader sky dome with sun, Moon phases, stars, shooting stars, horizon landmarks and the impact plume. A 6-minute day–night cycle. | `dome`, `todTick()`, `metTick()` |
| **Clouds** | Voxel cloud meshes (8 shapes) that fade into the horizon colour, and grow and darken with the weather | `cloudGeo()`, `puffTick()` |
| **Water** | Shader with ripples, Fresnel reflection, sun glint, shoreline foam (from a height texture), a lava mode and an underwater view | `WU`, `foamUpd()` |
| **Shared material** | The terrain and animal material gets a day–night tint and underwater caustics via `onBeforeCompile` | `MAT`, `GU` |
| **Weather** | A random Markov cycle (clear, overcast, storm, clearing) with era-specific particles and lightning | `WS`, `wxSet()`, `wxNext()`, `wxTick()` |
| **Audio** | Web Audio synthesis: ambient layers, footsteps by surface, splashes, thunder, the biophony of each era, and animal calls | `SND`, `sfx()`, `CALLS`, `sndTick()` |
| **Learning layer** | XP, ranks, journal, daily mission, quizzes, "Which came first?", guided tour | `award()`, `jhtml()`, `QD`, `MA`, `tourTick()` |
| **Pictures** | Live Wikipedia summary images. A figure is removed if the picture fails to load. | `WIKI`, `WIKIE`, `wkFig()`, `wkLoad()` |
| **UI** | Two-row navigation, info cards with size diagrams, lightbox, minimap, sunrise/sunset clock | `markTL()`, `showOrg()`, `scaleSVG()`, `drawMap()`, `clkTick()` |

## Adding an organism

1. Write a model builder that returns parts:
   ```js
   [{v: voxelMap, t: 'b' | 'h' | 't' | 'l' | 'w', p: [pivot x, y, z], ph: phase}]
   ```
   Reuse `quad()`, `thero()`, `fishM()`, `crocM()` or `insect()` where you can.
2. Add an entry to `E` with these fields:
   - `n` (name), `a` (age), `i` (description), `m` (movement: `walk`, `swim`, `crawl`, `fly` or `static`)
   - `sp` (speed), `z` (size text), `h` (habitat text)
3. Add the supporting data:
   - `EV` (evidence and its strength) and `QD` (quiz question).
   - `MA` (first appearance in Ma, for the game) and `SZ` (length, height and silhouette type, for the size diagram).
   - `WIKI` (Wikipedia article title).
   - Optionally `HAB` (biomes), `CLS` (diet and prey) and `CALL` (sound).
4. Push its id into `P[era].an`.

Set the scale `s` with `autoS(id, realLengthInMetres)`.

## Debug hook

If `window.__EDBG` is defined before the page loads, the app passes it an object of internals (state, era loader, entities, terrain functions). The test scripts use this; it has no effect for normal users.

## Testing

The app was tested in headless Chrome (Playwright, software WebGL) with checks for:

- Era loading.
- Valid habitats for all animals.
- Collisions.
- Swimming and flying.
- Behaviour states.
- Picture loading online and offline.
- The tour.
- The quiz game.
- Script errors.

Real-device testing on phones and GPUs is still recommended.
