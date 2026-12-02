# How does No Man's Sky create variation in its planet generation system?

*Technical breakdown and simplified re-creation in Unity.*

*Author: Wilhelm Eriksson. Thesis project (Examensarbete GP25), YRGO Game Developer (Game Creator Programmer).*

## I. Introduction

I'm Wilhelm Eriksson, a student on YRGO's Game Creator Programmer programme, and this article is the written part of my thesis project, eight weeks of work before I go out on my internship. The project is about No Man's Sky, more exactly about one fascinating function the game does: how it makes one planet look different from the next. I've always been amazed by how procedural generation works, and it impresses me most how the variation of it works.

Variation is where a generator most easily fails. It can produce a million planets and still be dull if they all look alike, and my own first attempt did exactly that. Hello Games has said little about how it avoids the problem, so what's known is scattered over two GDC talks, a fan-run modding wiki and a fair amount of guesswork, and a beginner has no way to tell which of it holds up. If you're a student or junior about to build seeded content, I wrote this to save you from finding that out the slow way, and every claim about the game carries one of three labels, Documented, Observed or Inferred, so you can see how far to trust it. If you're a studio deciding whether to take on an intern, the same labels show how I research and test, and where I say that I couldn't check something.

Next to the article I built a small generator in Unity 6.6, where one seed gives a whole solar system and an in-game panel names the parameters behind each planet's look.

## II. Research question

> How does No Man's Sky create variation in its planet generation system?

By variation I mean differences between planets in size, shape and surface that come from generation parameters, for example the settings of the noise that shapes the terrain and the radius of the planet. The question is about how one game turns a seed into planets that differ from each other, not about how the whole game is built, and it holds no method or solution, so the answer has to come out of the research and not from a technique I picked beforehand.

An answer is worth having because of the scale Hello Games works at. Sean Murray's GDC 2017 talk lists diverse planet shapes and planets millions of kilometres across among the goals, and a later slide says that near-infinite planets can never all be tested. At that size nobody authors a planet by hand, so I read it (Inferred) as variation coming from a small set of parameters and the rules that turn a seed into values for them. Choosing which few numbers change, and how far they may move, is where a student or junior building seeded content tends to go wrong, and a studio reading this can judge from how I handle the gaps whether I research a problem properly. Hello Games has shown the structure of its answer but not the numbers, and reading alone doesn't close that gap.

That's the reason for the build. In my generator a seed gives a star and a set of planets, and an in-game panel lists, for the planet nearest the camera, which parameters were drawn and where each one sits in its range. It can't show how No Man's Sky really does it, but it can show which parameters carry the variation in a simplified version made from what the game is documented or inferred to do, and that's the part of the question I can answer with evidence of my own.

I kept the scope small and chose each limit on purpose. In scope are a seed that gives every planet a set of parameters drawn between a minimum and a maximum, layered noise whose settings differ per planet, a planet radius of 80 to 320 km, continents, ocean basins and mountain ranges, a 3D density field so that caves and overhangs can exist, and the analysis panel. The star, orbits and moons follow from my decision on 14 October that a seed should make a whole system, and biome, sea, atmosphere, clouds and rings are further parameters that vary from planet to planet. Left out are the cube-to-sphere storage that No Man's Sky uses, smooth blending between levels of detail, rivers, resource deposits, a dedicated arch feature, foliage, creatures, buildings and multiplayer, and I make no attempt to match the game's real values.

## III. Research

Hello Games has said little in public about how No Man's Sky builds its planets, so the first job was to sort what I could find by how well it was backed up. **Documented** means someone at Hello Games said it or showed it on a slide. **Observed** means I saw it in the game and wrote it down. **Inferred** means I or someone else worked it out, and community write-ups stay Inferred until I've checked them myself. Everything in this section is Documented or Inferred, because I recorded no observations from the game itself.

### What Hello Games has said

Two talks from GDC 2017 carry most of the weight, and I found both on the first day of the project. In [Continuous World Generation in No Man's Sky](https://gdcvault.com/play/1024265/Continuous-World-Generation-in-No), Innes McKendrick describes a chain that runs from the top down: a positional seed produces the data for a solar system, a planet generator turns that data and a seed into planet data, and the planet data hands a set of terrain parameters to a terrain generator that outputs voxels. The terrain is built in stages, first flat, then with 2D features, then as 3D density grids with overhangs and holes, and caves are made by subtracting shapes from the solid. The finished voxels sit in regions of 36 by 36 by 36 metres with 1 m voxels, and a method called dual contouring turns them into a surface.

Sean Murray's [Building Worlds Using Math(s)](https://gdcvault.com/play/1024514/Building-Worlds-Using) is about the noise. Its base is fractional Brownian motion (fBm), which makes natural-looking noise by adding several layers of the same noise, each layer finer and weaker than the one before. He walks through four attempts at terrain and ends with what he calls Uber Noise, one function steered by named settings such as octaves, lacunarity, gain, sharpness, a domain warp and several kinds of erosion. Sharpness mattered most to me, because a single value blends rounded "billow" hills into sharp "ridged" crests, which is a lot of visible difference for one number.

Neither talk gives a numeric range, explains how a seed becomes those settings, or says how a planet's size is chosen. The slide details and time marks in this article were read from frames of the recordings and not from a transcript, so a caveat that was only spoken could be missing.

### What the community has inferred

The [NMS Modding Wiki](https://nmsmodding.fandom.com/wiki/Terrain_Generation) fills part of that gap. Players have picked apart the game's terrain settings file and found a set of landscape settings, each with a Min and a Max version, and each version holds seven noise layers together with features such as craters and arches and an entry for caves. The natural reading is that a planet's value for each setting lands somewhere between the Min and the Max of its landscape type. I treat all of it as Inferred, because the page says itself that parts aren't fully understood, it gives no numbers, and it doesn't say how the seed picks a value inside a range. I didn't read the game's data files myself, so the real values stay unknown to me.

### Techniques from outside the game

Where the talks stop, I borrowed documented techniques from elsewhere. Ryan Geiss's chapter in [GPU Gems 3](https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-1-generating-complex-procedural-terrains-using-gpu) defines terrain as one density function that is positive in rock and negative in air, and says that warping the sample position with low-frequency noise produces more caves, tunnels and arches. That's the idea behind the overhangs in my build, although nobody has shown it to be what No Man's Sky does. Andreas Baerentzen's [overview of isosurface polygonization](https://people.compute.dtu.dk/janba/gallery/polygonization.html) says surface nets and dual contouring give nicer meshes than marching cubes, which, together with McKendrick's statement that the game uses dual contouring, was my reason for choosing surface nets as the mesher. The orbits come from the [NASA planetary fact sheet](https://nssdc.gsfc.nasa.gov/planetary/factsheet/), whose distances, periods, eccentricities and tilts for the eight planets set my ranges. That's reference data about our own solar system and says nothing about how the game moves its planets.

### What this meant for my build

The structure is documented and the numbers aren't, so my generator copies the structure and invents the numbers. A seed gives each planet its own parameter set with every value drawn between a minimum and a maximum (the Inferred wiki idea), and those values steer a layered noise with a sharpness blend (Murray) inside a 3D density field with caves cut out of the rock (McKendrick). Every range in the code is my own design.

| Claim | Label | Source |
|---|---|---|
| A positional seed leads to solar system data, planet data, terrain parameters and voxels | Documented | McKendrick, 31:32 |
| Terrain is built in stages, and caves are made by subtraction | Documented | McKendrick, 36:25 to 39:18 |
| Layered noise has octaves, lacunarity and gain, and one sharpness value blends billow and ridged | Documented | Murray, 28:00 and 38:01 |
| A planet's terrain parameters are the Uber Noise settings | Inferred | Both talks read together, no slide says it |
| Each landscape has a Min and a Max version of seven noise layers | Inferred | NMS Modding Wiki |
| Warping the sample position gives caves, tunnels and arches | Documented technique, not shown for No Man's Sky | Geiss, GPU Gems 3 |
| Orbit distances, periods and tilts follow our solar system | Reference data, not about No Man's Sky | NASA fact sheet |

## IV. Knowledge transfer

This section follows my daily logbook in the order things happened, and then continues past the last logbook entry with the work that came after it. Numbers from my own build carry a label of their own: **Measured** is a number from a test run, **Seen** is something visible in a picture, and **Reasoned** is worked out from the code without a test. Most of the measurements come from a second copy of the project that runs in a hidden Unity and is driven by script, a setup I describe under 25 October.

### 12 to 16 October: sources and the first decision

The question was approved on the first day, and my own logbook entry calls it "not very well thought through", which section VI comes back to. That day I found the two GDC talks and the modding wiki page, whose Min and Max settings gave me names of parameters to start from. On 13 October I watched Murray's talk and found the GPU Gems chapter.

The first real decision came on 14 October, in the first meeting with my supervisor Mikael Litendahl. The choice was between watching planets from a distance and being able to go down to the surface, and going down means voxels. We settled that a seed should create a whole solar system with voxel-based planets, so that caves and overhangs can exist, because a heightmap stores one height per point and can't fold over itself. I watched McKendrick's talk on 15 October and spent the next day on dual contouring, enough to understand that voxel data can be turned into a triangle mesh and that my version would be much simpler than the one in the talk.

### 19 to 23 October: a voxel world that could be measured

At the second supervisor meeting, on 19 October, the meshing choice narrowed to marching cubes and surface nets. The first is simpler and better documented, and the second gives better results. The meeting also made clear that I would need to stream voxels and use some form of level of detail (LOD), and it gave me a goal for the next meeting: a Unity scene with voxel support, an LOD method and a stress test.

I created the Unity 6.6 project, ThesisVoxels, on 20 October. The first test world followed on 22 October, a flat voxel plane that generated everything at once with no chunks and no LOD, and it was the least optimised thing I had ever run in play mode. A day later it sat in an octree with LOD, a vertex shader and a renderer that drew chunks of 32 by 32 by 32 voxels. Every run still gave the same terrain, so seeds were next.

### 24 and 25 October: two small tests

The first test was about chunk borders. I added extra voxels around each chunk through two settings, `PaddingBefore` and `PaddingAfter`, and compared 32 voxels per side against 34. Without the extra layer a chunk can't see into its neighbour and assumes it is air, so every solid voxel on the chunk's edge gets a face even where the neighbour is rock. From above nothing looks wrong, but from inside the ground the camera stands in a room of stone walls (Figure 1). The 32 version drew about 29 million triangles against 4.1 million for 34 (Measured), so 34 won clearly.

![Inside the rock with 32-voxel chunks: a wall and a floor made of grey stone faces fill the view](assets/images/padding-2-inside-32.png)

*Figure 1. Inside the rock with 32-voxel chunks, the camera is boxed in by stone walls.*

![Inside the rock with 34-voxel chunks: no stone walls, a flat grey ground below and green terrain and blue sky in the distance](assets/images/padding-2-inside-34.png)

*Figure 2. The same spot with 34-voxel chunks. The walls are gone.*

The second test gave me a way to measure quickly. I made a hidden copy of the project in a second Unity, where a script moved the camera to each corner of the terrain and then to the middle while the build times were logged. I ran it with Burst and without, since plain C# jobs skip the Burst optimisations and had felt far too slow. With Burst the builder finished roughly 4,400 to 4,800 chunks per second and without it about 390, around eleven times slower (Measured, Figure 3). The test compares one job on worker threads in the Editor and says nothing about frame rate. It also taught me to distrust my own numbers, because the first timings from the hidden copy were an impossible 0.8 ms per frame in every view. I was timing the CPU handing work over and not the graphics card finishing it, and reading one pixel back after each render fixed the measurement.

![Bar chart of the time to build new chunks after moving the camera, with Burst 0.5 to 0.9 seconds and without Burst 7.4 to 10.5 seconds](assets/images/burst-1-chart-build-time.png)

*Figure 3. Time to build the new chunks after each camera move, with and without Burst.*

### 26 to 28 October: from a surface to a solar system

With the surface working and the speed acceptable, I moved to the real goal on 26 October: a system with a star in the middle, eight to ten planets with moons, and orbits, all from one seed. On 27 October I decided which parameters should vary between planets (noise, size, biome, landscape type and rings) and prototyped the classes that generate the system. By 28 October a `PlanetSettings` struct held all the data of one planet. Every parameter has a minimum and a maximum, the planet's seed picks a value between them, and `PlanetOrbit` gives each planet a fixed orbit round the star at its own speed.

The chain from seed to pixels has stayed the same since then. A system seed decides the star, the number of planets and their orbits. Each planet gets its own seed, one of six landscape types and a set of values drawn between the limits of that type. Those values feed a density function that starts from the distance to the planet's mean surface, which alone would give a perfect ball, and adds the layered noise. The planet is cut into chunks, surface nets places one vertex in every cell the surface crosses, and a shader works out the colour of each pixel from the planet's own values. The order follows McKendrick's talk and the numbers inside it are mine.

### 29 October to 2 November: making the planets differ

On 29 October I found a star map on NASA's site and had a skybox made from it. The rest of that week went into the look of the planets, and it produced the most useful lesson of the project. My first planets differed mostly in colour (Figure 4). Every value was drawn from the same wide range for every planet, and with many independent values each planet ended up near the middle on most of them, so they averaged out into the same bumpy ball. The fix came straight from the research: six landscape types, each with its own narrower ranges in the spirit of the wiki's Min and Max settings, handed out so that the first six planets of a system always differ. Craters, terraces, colour bands and rings came later for planets that still looked alike. Nineteen planets from two seeds then ran from soft lumps to sharp shards (Seen, Figure 5).

![Three planets with similar bumpy spiky surfaces in brown, purple and teal](assets/images/similar-1-before.png)

*Figure 4. Early planets. Two of these three are almost the same ball.*

![Nineteen planets from two seeds, from smooth lumps to sharp shards, in many colours](assets/images/similar-2-after-19-planets.png)

*Figure 5. Nineteen planets from two seeds after each landscape type got its own ranges.*

The same days exposed a problem that a density field invites. The overhang noise can leave pockets of rock hanging in the air with nothing joining them to the planet. A rule such as "rock needs rock below it" would also delete the overhangs and arches I wanted, so the check had to be about connection. When a planet is built, a job samples the density on a coarse grid, joins the rock cells that touch, keeps the largest piece as the planet and masks out the rest (Figure 6). It removed between 0.001 and 0.105 percent of the rock samples per planet (Measured).

![Five rows of planet close-ups, before on the left and after on the right, where a large floating shard in the second row is gone](assets/images/islands-1-floating-rock-before-and-after.png)

*Figure 6. The same cameras before (left) and after (right) the floating rock was masked out. The big shard in the second row is gone.*

Colour needed a rule as well. Planets that each drew their colours freely clashed with each other, so every system now gets one palette placed round the colour of its star (Figure 7).

![Planets of seed 7, with clashing neon colours on top and the new palette below](assets/images/palette-1-seed-7-old-and-new.png)

*Figure 7. Seed 7 before (top) and after (bottom) the palette rule.*

The last entry with text in my logbook is the third supervisor meeting on 2 November, and it holds one instruction: scale everything up enormously, to about our own size.

### After the logbook: the scale-up (17 and 18 November)

The work on that instruction is from 17 November. Until then a planet was 80 to 300 m in radius, so the horizon was 20 to 33 m away from eye height and a planet was a few hundred steps round (Measured from the code). I first raised the radius to 10 to 40 km and later to 80 to 320 km, and the rest of the system grew with it so that neighbours don't collide.

Bigger numbers broke four things that had worked at the small size, and none of them had anything to do with terrain. Three fixed levels of detail couldn't cover a planet tens of kilometres wide, so a new class, `PlanetLod`, keeps an octree round the camera with cells from 1 m up to several hundred metres. A float is only precise to about 0.1 m far from the origin, so the camera now stays at the origin while the whole system is moved round it (a floating origin). The near clip plane has to shrink to 0.2 m on the ground, and with a far plane millions of metres away the depth buffer can no longer tell a distant planet from empty sky, so the star, the planets and the sky are separated with the stencil buffer. Finally the fly speed follows the altitude, because crossing a system that size at a fixed speed would take hours.

The scale-up also showed that a parameter range is only right for one scale. Tunnel ranges that had been fine on a 300 m planet put a tunnel in nearly every chunk under the ground, and on one mountain planet 80 percent of the triangles were tunnel walls (Measured). The same planet went from 16.7 million triangles to 3.7 million once the tunnels were thinner and further apart.

### After the logbook: terrain, air and caves (20 November)

Up to this point the ground was one noise applied everywhere, which read as lumps and not as landscape. On 20 November the density function was rebuilt in layers that match how a planet looks from far away and from close up: a noise as wide as the planet gives continents and ocean basins, stacked ridges give mountain ranges on the land, and hills fill in the rest (Figure 8). A planet's biome, which follows its distance to the star, decides whether its sea is water, ice or lava. The sea is drawn in the shader and isn't part of the mesh.

![A planet seen from space with brown continents and a dark blue sea](assets/images/terrain-1-sea-globe.png)

*Figure 8. Continents and ocean basins come from one noise as wide as the planet.*

Every planet also got an atmosphere, built on a single-scattering model with Rayleigh scattering for the gas and Mie scattering for the dust, so that space turns into sky on the way down. Its depth, density and colour are drawn from the planet's seed and biome. Most planets scatter blue, and about one in five gets an orange, green or violet sky. A cloud layer inside the atmosphere is found from 3D noise and lit along a short march toward the star.

Caves took three attempts in one day. The first rework made them realistic and so rare that I couldn't find a single one, because only about 1 percent of the ground let a cave reach the surface (Measured). The second raised the number of openings but kept single thin tubes. The third built a system out of four kinds of cave that cross each other: tunnels in two sets, thin winding passages, wide flat rooms and ravines open to the sky. After that, 12 to 15 percent of the rock in the cave layer was hollow, and a flood fill found one joined system connected to the open air on three of four test planets (Measured, Figure 9). Since a player can now get lost underground, pressing `R` lifts the camera straight up to the first open air.

![A wide dark opening in an orange plain, with more openings further away](assets/images/caves-2-sinkhole.png)

*Figure 9. An opening in a plain that leads down into the cave system.*

### After the logbook: frame rate (2 December)

On a planet I was getting about 20 frames per second while chunks were being built. Measuring showed that drawing took only 11 to 16 ms of a 25 to 47 ms frame. The cause was that up to 30 chunk jobs were in flight at once, which kept all 15 worker threads busy with long jobs while the engine's own per-frame jobs waited for a free thread. Limiting chunk building to two thirds of the worker threads, counted across all planets together, brought a frame down to 15 to 16 ms from the first second (Measured on an RTX 4070 laptop GPU at 2560 by 1440), and the ground round the camera was finished after about 45 seconds, the same as before. It's the same lesson as the Burst test in a new place: I had guessed at the shaders, and the measurement pointed somewhere else.

## V. Result

A seed gives a whole solar system that you can fly through and land in. Press Play and a star appears with eight to ten planets round it, some with moons and some with rings, each moving on its own orbit (Figure 10). Page Up and Page Down step through seeds, and the same seed always gives the same system. All figures in this article are renders from the scripted copy of the project.

![Three rows, one per seed. Left: a star with small planets around it. Right: one planet of that seed against a starry sky](assets/images/sky-1-in-unity-seeds-1-2-7.png)

*Figure 10. Seeds 1, 2 and 7 at the end of October, before the scale-up. Left: the whole system. Right: planet 5 of that seed.*

From space a planet shows its continents, its sea and its clouds through a rim of air (Figures 11 and 12). Each of those comes from a drawn value: the radius, the sea level and the kind of sea, the depth and colour of the atmosphere, and the landscape type that sets how tall and how sharp the terrain may be.

![A planet from space with pale continents in a blue sea and a bright blue rim of atmosphere](assets/images/atmosphere-3-planet-from-space.png)

*Figure 11. A temperate planet from space with its atmosphere.*

![A planet from space half covered in cream-coloured clouds, with sea and land between them and a blue halo](assets/images/clouds-2-planet-from-space.png)

*Figure 12. The cloud layer seen from space.*

On the ground the same planet becomes a landscape. Mountain planets have ridged ranges with sunlit and shadowed sides (Figure 13), scorched planets can have a sea of lava (Figure 14), and the sky takes the colour of that planet's atmosphere, with a red and yellow horizon when the star is low (Figures 15 and 16). Because the ground is a 3D density field and not a heightmap, it can fold over itself into overhangs and the occasional arch (Figure 17), and the cave system from section IV runs underneath.

![Pale mountain ridges with sunlit faces and dark shadowed slopes under a dark blue sky](assets/images/terrain-3-mountains.png)

*Figure 13. Mountain ranges built from stacked ridges.*

![A bright orange sea of lava with dark crust between dark shores](assets/images/terrain-2-lava-sea.png)

*Figure 14. A lava sea on a scorched planet.*

![The star low over an orange-brown plain under a blue-grey sky that turns white round the star](assets/images/atmosphere-1-sunset-ground.png)

*Figure 15. The star near the horizon, seen from the ground.*

![Orange-lit clouds along the horizon at sunset over a flat plain under a hazy sky](assets/images/clouds-1-sunset-clouds.png)

*Figure 16. Clouds at sunset.*

![Dark orange rocky ground rising to a ridge with a small natural arch against a hazy sky](assets/images/scale-4-sunlit-ground.png)

*Figure 17. Ground with a small arch on the ridge, which a heightmap couldn't produce.*

Rings are made of dozens of thin bands with gaps and take a shadow from their planet (Figure 18).

![Rings of several planets, before on the left and after on the right, where the new rings have many thin bands and a shadow from the planet](assets/images/rings-1-old-and-new.png)

*Figure 18. Rings before (left) and after (right): many bands and a shadow from the planet.*

The part of the build that speaks most directly to the question is the analysis panel, toggled with Left Alt. For the body nearest the camera it lists the drawn value of each parameter, whether that value sits low, mid or high in its range, what kind of sea the planet has, and a closing line that names the values that stand out. Any planet can be traced back to the numbers that shaped it.

## VI. Reflection

### What the result shows

The build answers a narrower question than the one I asked. It shows that a seed, a set of parameters drawn between a minimum and a maximum, and a 3D density field are enough to make planets that look clearly different from each other and have caves and overhangs. It also shows where the variation lives. My first planets drew every value from the same wide ranges and came out alike, and they only separated once each landscape type had ranges of its own, so in my version the limits of the ranges mattered more than the random draw inside them. That fits the Min and Max structure the modding wiki describes, which is the closest my own evidence comes to the real game. Two more things stood out, both Reasoned from what happened during the build and not tested one parameter at a time: the ratio between terrain height and feature width decided whether a planet kept a round outline or broke into spikes, and the layer that reads most strongly from space is the widest one, the continents and the sea. How No Man's Sky itself does it stays Documented in outline and Inferred wherever the numbers would matter.

### What I couldn't verify

I recorded no observations from the game, so no claim in this article is Observed, and I didn't read the game's data files, so its real parameter ranges are unknown to me. The analysis panel says which values a planet drew and which of them are unusual, but it doesn't measure how much each one changes the look, so it answers "which parameters were drawn" better than "which parameters caused the variation". My choice of surface nets rests on the sources and not on a test of my own against marching cubes.

The build has limits that I know of. Chunks swap levels of detail in one frame and pop. On the largest planets a float is only precise to about 30 mm at the surface, and the camera shakes by up to 125 mm per frame when it should be still (Measured). Tunnels end in dark rock beyond about 250 m, the star is far too large in the sky, and the orbits copy our solar system and not anything I know about the game. Most of the measurements were made in the scripted copy of the project, without real keyboard and mouse input, and the figures are renders from that copy.

### What I would change

Starting again, I would do the evidence work first. A table of observations from the game, and an early look at its data files, which my teacher allowed, would have put Observed claims next to the Documented ones and given the build real numbers to be compared with. I would also give every landscape type its own ranges from the first day, and I would build at full scale from the start, because the floating origin, the depth buffer and the level of detail all had to be redone when the planets grew, and every range tuned at the small scale had to be tuned again.

My logbook called the question approved but not well thought through, and I see why now. "How does No Man's Sky create variation" can't be answered in full from public sources. A question such as "which parameters carry the variation in a small seeded planet generator, and what does that say about No Man's Sky" would have matched what I could test. The logbook also has days with no work on them and stops on 4 November, while the build went on for another month, and a record kept every day would have made this section easier to write and easier to trust.

The next steps follow from the gaps. With the seed fixed I would change one parameter at a time and let the panel report how far each one moves the look, which is the missing half of the answer. After that come a comparison with real values from the game's files and drawing the planet relative to the camera in double precision to remove the shake.

## Sources

- Innes McKendrick, "Continuous World Generation in No Man's Sky", GDC 2017. <https://gdcvault.com/play/1024265/Continuous-World-Generation-in-No>
- Sean Murray, "Building Worlds Using Math(s)", GDC 2017. <https://gdcvault.com/play/1024514/Building-Worlds-Using>
- "Terrain Generation", NMS Modding Wiki. <https://nmsmodding.fandom.com/wiki/Terrain_Generation>
- Ryan Geiss, "Generating Complex Procedural Terrains Using the GPU", chapter 1 of GPU Gems 3, NVIDIA. <https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-1-generating-complex-procedural-terrains-using-gpu>
- Andreas Baerentzen, "Isosurface Polygonization", DTU, 2005. <https://people.compute.dtu.dk/janba/gallery/polygonization.html>
- NASA Goddard Space Flight Center, "Planetary Fact Sheet". <https://nssdc.gsfc.nasa.gov/planetary/factsheet/>
- NASA Scientific Visualization Studio, "Deep Star Maps 2020", the star map behind the skybox.
