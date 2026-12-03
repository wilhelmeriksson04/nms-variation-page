# Which parameters carry the variation in a small seeded planet generator?

*Technical breakdown and simplified re-creation in Unity.*

*Author: Wilhelm Eriksson. Thesis project (Examensarbete GP25), YRGO Game Developer (Game Creator Programmer).*

## I. Introduction

I'm Wilhelm Eriksson, a student on YRGO's Game Creator Programmer programme, and this article is the written part of my thesis project, eight weeks of work before I go out on my internship. The project is about No Man's Sky, more exactly about one fascinating function the game does: how it makes one planet look different from the next. I've always been amazed by how procedural generation works, and it impresses me most how the variation of it works.

Once a planet generator works it will happily give you thousands of planets, but that doesn't help much if they all look the same, which is what happened with the first ones I generated myself. Hello Games hasn't published much about how No Man's Sky gets around the problem. The best I could find was two GDC talks from 2017 and a modding wiki page where players have dug through the game's settings files, and most of what's written beyond that is people guessing. When I started I had a hard time knowing which parts of it I could rely on.

I've written this article with two readers in mind. The first is someone in the position I was in when the project started, a student or junior programmer who wants to build something seed-based and would like to know where the variation comes from before putting weeks into it. That's why every claim I make about the game is marked as Observed or Suggested when it isn't something Hello Games has said themselves, depending on how well I can back it up. The second is a studio that's thinking about taking me on as an intern, and I hope the same labels show them how I go about a problem, including the times I have to admit that I couldn't check something.

Next to the article there's a build, a simplified planet generator made in Unity 6.6. One seed gives a whole solar system, and a panel in the game lists the parameters behind each planet so that you can see where its look comes from.

## II. Research question

> Which parameters carry the variation in a small seeded planet generator?

By variation I mean the differences between planets that come from generation parameters, such as the noise patterns that shape the terrain and the size of the planet. The question is about which of those parameters decide how one planet differs from the next when everything comes from a seed, and nothing more than that. It doesn't ask how No Man's Sky or any whole game is built and it doesn't contain a method or a solution, so the answer had to come out of the research and the build and couldn't be a technique I had already decided to use.

I think the question is worth answering because of the scale Hello Games works at. One slide in Sean Murray's GDC talk lists what they were aiming for, and it includes diverse planet shapes and planets that are millions of square kilometres in size. A later slide says that with a near-infinite number of planets there's no way to test them all. Nobody builds planets like that by hand, so the variation has to come out of a fairly small set of parameters and some rules for how a seed turns into values for them. That conclusion is mine and not something the talk says, so I count it as Suggested. Anyone who builds something procedural has to decide which numbers should be allowed to change from one result to the next and how far each of them can move, and I got that wrong on my first try. Hello Games has shown how their solution is structured but not the numbers that go into it, so reading can only take you part of the way.

That's why I also built something. In my generator a seed gives a star and a set of planets, and for the planet closest to the camera a panel lists which values were drawn and where each of them sits in its range. The build can't tell me how No Man's Sky really does it, but it lets me try the same idea in a simplified version, based on what the game is documented or inferred to do, and see for myself what happens to the planets when the parameters change. That's where the answer to the question comes from, and what I could find out about No Man's Sky is the structure the build copies.

I kept the scope small on purpose. Every planet gets its own set of parameters from the seed, each one drawn between a minimum and a maximum, and those parameters control a layered noise, the planet's radius (80 to 320 km) and how its continents, ocean basins and mountain ranges turn out. The terrain is a 3D density field and not a heightmap, so that caves and overhangs are possible. Because I decided early on that a seed should give a whole system there's also a star with orbits and moons, and the biome, sea, atmosphere, clouds and rings vary from planet to planet as well. The analysis panel is the last part of it.

I left out the cube-to-sphere storage that No Man's Sky uses, smooth blending between levels of detail, rivers, resource deposits, a dedicated arch feature, foliage, creatures, buildings and multiplayer. I also don't try to match the game's real values, since I don't know what they are.

## III. Research

Since Hello Games has said so little in public, the first thing I had to do was sort what I found by how far I could trust it, and I use two labels for that throughout the article. Anything that someone at Hello Games has said or shown on a slide I state as it is, without a label. If I've seen something in the game myself and written it down, it's **Observed**. **Suggested** is what's left, things that I or someone else has worked out without the developers confirming them, and that includes everything from the community until I've checked it myself. Nothing in this article ended up being Observed, because I never got as far as recording my own observations from the game, so everything below is either stated by Hello Games or Suggested.

### What Hello Games has said

Almost everything Hello Games has said themselves comes from two talks at GDC 2017, and I found both of them on the first day. In [Continuous World Generation in No Man's Sky](https://gdcvault.com/play/1024265/Continuous-World-Generation-in-No), Innes McKendrick shows the generation as a chain that starts from the top. A positional seed goes into a solar system generator and comes out as the data for that system. That data and a seed go into a planet generator, and the planet data it produces passes a set of terrain parameters on to a terrain generator that outputs voxels. He also shows how the terrain is built in stages, first flat, then with 2D features and then as 3D density grids with overhangs and holes, and after that the caves are made by subtracting shapes from the solid ground. The finished voxels are stored in regions of 36 x 36 x 36 metres with one voxel per metre, and a method called dual contouring turns them into a surface.

Sean Murray's [Building Worlds Using Math(s)](https://gdcvault.com/play/1024514/Building-Worlds-Using) is about the noise. He starts with fractional Brownian motion (fBm), which makes natural-looking noise by adding several layers of the same noise together, where each layer is finer and weaker than the one before it. He then goes through four different attempts they made at terrain and ends up at something he calls Uber Noise, a single function controlled by a handful of settings: octaves, lacunarity, gain, sharpness, a domain warp and a few kinds of erosion. Sharpness was the most useful one for me, since that one value blends the noise between rounded "billow" hills and sharp "ridged" crests and can take a planet from soft to jagged on its own.

Neither talk gives any actual numbers. There are no ranges for the settings, and nothing about how a seed turns into them or how the size of a planet is chosen. Neither of them says outright that the terrain parameters in McKendrick's chain are the settings of Murray's Uber Noise either. I think they are, but that's me reading the two talks together. The details and time marks I refer to are taken from the slides, and I haven't gone back and checked them against what is said out loud, so a spoken caveat could have slipped past me.

### What the community has worked out

The [NMS Modding Wiki](https://nmsmodding.fandom.com/wiki/Terrain_Generation) fills in some of what the talks leave out. Players have gone through the game's terrain settings file and found ten landscape settings, each with a Min and a Max version. Each version contains seven noise layers, a group of features such as craters and arches, and an entry for caves. The obvious way to read it is that every setting on a planet ends up somewhere between the Min and the Max of its landscape type. I treat all of this as Suggested, because the page itself says that parts of the file still aren't fully understood, it has no numbers in it, and it doesn't say how the seed picks a value inside a range. I didn't open the game's data files myself either, so I still don't know what the real values are.

### Techniques from outside the game

For the parts that the talks don't cover I used techniques from other places, and nobody at Hello Games has said that these are what the game uses. The first chapter of [GPU Gems 3](https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-1-generating-complex-procedural-terrains-using-gpu), written by Ryan Geiss, describes terrain as one density function that's positive inside rock and negative in air. It also mentions that warping the sample position with low-frequency noise gives more caves, tunnels and arches, and that's where the overhangs in my build come from. For the mesher I read Andreas Baerentzen's [overview of isosurface polygonization](https://people.compute.dtu.dk/janba/gallery/polygonization.html), which says that surface nets and dual contouring give nicer meshes than marching cubes. McKendrick says the game uses dual contouring, and surface nets belongs to the same family of methods, so that's what I went with. The orbits are based on NASA's [planetary fact sheet](https://nssdc.gsfc.nasa.gov/planetary/factsheet/). I took the distances, periods, eccentricities and tilts of the eight planets in our own solar system and set my ranges from them. It says nothing about how No Man's Sky moves its planets.

### What I took from it

The talks and the wiki tell me how the system is put together but not what numbers go into it, so my generator follows their structure and uses ranges that I've made up myself. A seed gives each planet its own set of parameters, each drawn between a minimum and a maximum the way the wiki describes it. The parameters control a layered noise with a sharpness blend like the one in Murray's talk, and that noise sits inside a 3D density field with caves cut out of it, as in McKendrick's. The table lists the claims I rely on and how sure I can be of each one.

| Claim | Label | Source |
|---|---|---|
| A positional seed leads to solar system data, then planet data, then terrain parameters and voxels | – | McKendrick, 31:32 |
| Terrain is built in stages and caves are made by subtraction | – | McKendrick, 36:25 to 39:18 |
| Layered noise has octaves, lacunarity and gain, and one sharpness value blends between billow and ridged | – | Murray, 28:00 and 38:01 |
| A planet's terrain parameters are the Uber Noise settings | Suggested | My reading of the two talks together, no slide says it |
| Each landscape has a Min and a Max version of seven noise layers | Suggested | NMS Modding Wiki |
| Warping the sample position gives caves, tunnels and arches | As a technique, not shown for No Man's Sky | Geiss, GPU Gems 3 |
| Orbit distances, periods and tilts follow our solar system | Reference data, not about No Man's Sky | NASA fact sheet |

## IV. Knowledge transfer

This part goes through the work in the order it happened. I've followed my logbook for as long as it lasts and then continued with what I built after it. Most of the numbers come from test runs in a second, hidden copy of the project that I explain further down. Where something is my own reasoning and not a test result, I say so.

### Finding sources and deciding on voxels

My question was approved on the first day, even though I wrote in my logbook that it wasn't very well thought through, and I come back to that in the reflection. I found the two GDC talks and the modding wiki page the same day. The wiki's Min and Max settings were useful straight away, because they gave me names of parameters to start from. I watched Murray's talk the day after and found the GPU Gems chapter as well.

The first real decision was made at my first meeting with my supervisor, Mikael Litendahl. We discussed whether I should use voxels or not, and it came down to whether you should be able to zoom in on the surfaces or only watch the planets from a distance. If I wanted the first one, voxels were the best choice. We decided that a seed should create a whole solar system with voxel-based planets, so that caves and overhanging cliffs can be generated. A heightmap only stores one height for each point on the ground and can't do either of those.

After the meeting I watched McKendrick's talk and then a video about dual contouring, to understand how voxel data gets turned into a triangle mesh. I understood enough to see that my own version would have to be a lot simpler than the one in the talk.

### A first voxel world

At the second supervisor meeting we narrowed the meshing down to marching cubes and surface nets. Marching cubes is simpler and there's more written about it, while surface nets gives a better result. The meeting also made it clear that I would need to stream voxels and have some kind of level of detail (LOD), and I left with a goal for the next one: a Unity scene with voxel support and an LOD method, stress tested as far as I could push it.

I created the Unity 6.6 project the next day and named it ThesisVoxels. My first test was a flat voxel world, and in play mode it was the least optimised project I've worked on so far, since everything was generated at once and there was no LOD and no chunk-based terrain. I fixed that the following day by putting the voxel world in an octree with LODs, adding a vertex shader and making the renderer draw chunks of 32 x 32 x 32 voxels. The terrain still came out the same every time, so seeds were next on the list.

### Two small tests

Before moving on I ran two small tests, and the first was about the borders between chunks. A chunk has 32 voxels per side, and with the help of AI I got the suggestion to add a number of extra voxels around it through two parameters in my chunk script, `PaddingBefore` and `PaddingAfter`. I compared 32 voxels per side with 34. The extra voxels are there so that a chunk can look into the chunks next to it. If it can't, it assumes that its neighbour is air, and every voxel along its edge gets a surface even when the neighbour is solid rock. From above you can't see the difference, but with the camera inside the ground you're standing in a room of stone walls (Figure 1), and with 34 they're gone (Figure 2). The 32 version drew about 29 million triangles and the 34 version 4.1 million, so 34 won easily.

![Inside the rock with 32-voxel chunks: a wall and a floor made of grey stone faces fill the view](assets/images/padding-2-inside-32.png)

*Figure 1. Inside the ground with 32 voxels per chunk. The camera is boxed in by stone walls.*

![Inside the rock with 34-voxel chunks: no stone walls, a flat grey ground below and green terrain and blue sky in the distance](assets/images/padding-2-inside-34.png)

*Figure 2. The same spot with 34 voxels per chunk, where the walls are gone.*

For the second test I came up with a way to quickly check how well optimised my system was. With AI I made a hidden copy of my project in a second Unity, and asked the AI to move the main camera to each corner of the terrain and then to the middle while the time to build the new chunks was logged. I ran it both with Burst and without. Without Burst the same job runs as ordinary C# on the job system's worker threads. I thought that felt far too slow, and the numbers confirmed it: with Burst about 4,400 to 4,800 chunks were built per second and without it about 390, roughly eleven times slower (Figure 3). This was in the Editor, and it only compares the chunk job with and without Burst, so it says nothing about the frame rate.

![Bar chart of the time to build new chunks after moving the camera, with Burst 0.5 to 0.9 seconds and without Burst 7.4 to 10.5 seconds](assets/images/burst-1-chart-build-time.png)

*Figure 3. Time to build the new chunks after each camera move, with and without Burst.*

I also got a measurement out of the hidden copy that was plainly wrong. The first frame times were about 0.8 ms in every view, and they stayed the same when parts of the shader were switched off, so something had to be off. It was the timer, which stopped when the CPU had handed the work over to the graphics card and not when the card had finished drawing. Once the test read one pixel back after every render the card was forced to finish first, and the numbers made sense.

### From a flat surface to a solar system

When the surface worked and I was happy with the optimisation I wanted to move on to the actual goal, a solar system with a star in the middle and eight to ten planets with moons and orbits, all generated from one seed. The next day I decided which parameters should vary between planets (noise, size, biome, landscape and rings) and prototyped the classes that generate the system. At that point the planets and moons had three LODs, with cells of 8, 2 and 1 metres.

A day later all the data about a planet was collected in one struct, `PlanetSettings`. Every parameter has a minimum and a maximum, and the planet's seed decides where between them the planet lands. A second class, `PlanetOrbit`, gives each planet a fixed orbit around the star and its own speed along it.

The way a planet gets from a seed to pixels on the screen has stayed the same since then. The system's seed decides the star, how many planets there are and what their orbits look like, and each planet gets a seed of its own and a set of values drawn from the ranges. Those values go into a density function. It starts from the distance to the planet's average surface, which alone would give a perfectly smooth ball, and adds the layered noise on top. The planet is split into chunks, surface nets places one vertex in every cell that the surface passes through, and a shader works out the colour of each pixel from the planet's own values. The order of the steps comes from McKendrick's talk, and the numbers in them are mine.

### Getting the planets to look different

For the background I found a star map on NASA's website, so I gave it to my AI and told it to produce a fitting skybox texture.

The days after that went into how the planets look, and this is where I learned the most about my actual question. My first planets were bumpy balls of about the same roughness, and the main thing that set them apart was their colour (Figure 4). Every value was drawn from the same wide range for every planet. The way I understand it, when a planet has many values and each of them is picked on its own, most of them land somewhere near the middle, and so every planet ends up as roughly the same average.

![Three planets with similar bumpy spiky surfaces in brown, purple and teal](assets/images/similar-1-before.png)

*Figure 4. Three early planets. Two of them are almost the same ball.*

The fix came out of the research. I made six landscape types (rolling plains, mountains, mesas and arches, cavernous, shards and smooth boulders) and gave each one its own, narrower ranges, in the same spirit as the Min and Max settings on the wiki. The types are handed out so that the first six planets in a system all get different ones. Some planets still looked alike after that, so I added optional features such as craters, terraces, colour bands and rings. Figure 5 shows nineteen planets from two seeds after the changes. They go from soft lumps to sharp shards, although a few of the plain blue-grey ones are still hard to tell apart.

![Nineteen planets from two seeds, from smooth lumps to sharp shards, in many colours](assets/images/similar-2-after-19-planets.png)

*Figure 5. Nineteen planets from two seeds, after each landscape type got its own ranges.*

Around the same time I noticed pieces of rock floating in the air next to the cliffs. The terrain is a depth value plus several layers of noise, and the overhang noise can create pockets of rock that have air between them and the rest of the planet. The simple fix would be a rule that rock must have rock underneath it, but that would also remove the overhangs and arches that were the reason for using a density field in the first place. I made the check about whether the rock is connected to the planet instead. When a planet was built, a job sampled the density on a coarse grid, joined up all rock cells that touched each other, kept the biggest piece as the planet and masked out everything else (Figure 6). It removed very little, between 0.001 and 0.105 percent of the rock samples per planet.

![Five rows of planet close-ups, before on the left and after on the right, where a large floating shard in the second row is gone](assets/images/islands-1-floating-rock-before-and-after.png)

*Figure 6. The same camera positions before (left) and after (right) the floating rock was masked out. The big shard in the second row is gone.*

The colours were a problem as well. Each planet picked its colours more or less freely, and next to each other they clashed (the top row of Figure 7). Every system now gets one palette that's built around the colour of its star, and the planets take their colours from that.

![Planets of seed 7, with clashing neon colours on top and the new palette below](assets/images/palette-1-seed-7-old-and-new.png)

*Figure 7. Seed 7 with the old colours (top) and with the palette (bottom).*

The last thing written in my logbook is the note from the third supervisor meeting, and it's short: scale everything up enormously, to about our own size.

### Scaling everything up

Up to that point a planet had a radius of 80 to 300 metres. If you stood on one, the horizon was only 20 to 33 metres away, and you could walk around the whole planet in a few hundred steps. I raised the radius to 10 to 40 km first and later, in steps, to 80 to 320 km, and everything else in the system had to grow along with it so that the planets didn't end up inside each other.

I expected this to be mostly a matter of changing numbers, but four things that had worked fine at the small size stopped working, and none of them were about the terrain. Three fixed levels of detail can't cover a planet that's tens of kilometres wide. I replaced them with a new class, `PlanetLod`, which keeps an octree around the camera with cells from 1 metre up to several hundred metres. A float is only accurate to about 0.1 metres when it's millions of metres away from the origin, so the camera now stays at the origin and the whole solar system is moved around it (a floating origin). On the ground the near clip plane has to be as close as 0.2 metres, and with a far plane millions of metres away the depth buffer can no longer tell a distant planet from the empty sky behind it. I solved that by separating the star, the planets and the sky with the stencil buffer. Finally the fly speed had to follow the altitude, because at a fixed speed it would take hours to cross the system.

My parameter ranges broke too. I had only scaled the tunnel settings up a little from the small planets, and now there was a tunnel in almost every chunk under the ground. On one mountain planet there were 16.7 million triangles, and 80 percent of them were tunnel walls. After I made the tunnels thinner and placed them further apart the same planet was down to 3.7 million. What I took from it is that a range I've tuned at one size has to be tuned again at another.

### Terrain, atmosphere and caves

Until then the ground had been one noise that was applied in the same way everywhere, and it looked more like lumps than like a landscape. I rebuilt the density function in layers that work at different sizes. A noise as wide as the planet itself decides where the continents and the ocean basins are (Figure 8). Mountain ranges made of stacked ridges come on top of that, only on land, and hills fill in the rest. A planet's biome depends on its distance to the star, and the biome decides whether the sea is water, ice or lava. The sea is drawn in the shader and isn't part of the mesh.

![A planet seen from space with brown continents and a dark blue sea](assets/images/terrain-1-sea-globe.png)

*Figure 8. Continents and ocean basins, which come from a noise as wide as the planet.*

Every planet also got an atmosphere (the moons don't have one), so that space gradually turns into a sky when you fly down towards the surface. It's a single-scattering model with Rayleigh scattering for the gas and Mie scattering for the dust. How deep and dense the atmosphere is and which colour it scatters come from the planet's seed and biome. Most planets get a blue sky, and about one in five gets an orange, green or violet one. Inside the atmosphere there's a cloud layer that's built from 3D noise and lit by marching a short distance towards the star.

It took three tries to get the caves right. In the first rework I tried to make them realistic, and they became so rare that I couldn't find a single one. When I measured it, only about 1 percent of the ground let a cave reach the surface. The second try gave more openings, but every cave was still one thin tube. What I wanted was a cave system like the one in Minecraft, so the third version combines four kinds of cave that cross each other: tunnels in two sets, thin winding passages, wide flat rooms and ravines that are open to the sky. After that 12 to 15 percent of the rock down to the cave depth was hollow, and a flood fill on four test planets found one big connected system that reached the open air on three of them (Figure 9). Because it's now possible to get properly lost underground, I added a key, `R`, that lifts the camera straight up to the nearest open air.

![A wide dark opening in an orange plain, with more openings further away](assets/images/caves-2-sinkhole.png)

*Figure 9. An opening in a plain that leads down into the cave system.*

### Frame rate

The last thing I worked on was performance. Standing on a planet I got about 20 fps while chunks were being built, so I measured where the time went before changing anything. Drawing the picture only took 11 to 16 ms of a frame that took 25 to 47 ms, so the shaders weren't the problem and the chunk building was. Up to 30 chunk jobs were running at once. That kept all 15 worker threads busy with long jobs, and the engine's own per-frame jobs had to wait for a thread to become free. I limited chunk building to two thirds of the worker threads, counted across all planets together. After that a frame took 15 to 16 ms from the first second, and the ground around the camera was still finished after about 45 seconds, the same as before. I measured this on a laptop with an RTX 4070 at 2560 x 1440.

## V. Result

Pressing Play gives you a whole solar system from one seed. There's a star in the middle with eight to ten planets around it, some with moons and some with rings, and they all move along their own orbits (Figure 10). Page Up and Page Down step to the next or previous seed, and the same seed always gives the same system. You can fly anywhere in it and go down to the surface of any planet. All the pictures in this article are rendered from the hidden copy of the project that I described in the previous section.

![Three rows, one per seed. Left: a star with small planets around it. Right: one planet of that seed against a starry sky](assets/images/sky-1-in-unity-seeds-1-2-7.png)

*Figure 10. Seeds 1, 2 and 7 before the scale-up. Left: the whole system. Right: planet 5 of the same seed.*

Most of the clips below are from seed 4, which is the seed my scene is set to, and Clip 1 shows other seeds. They're rendered frame by frame from the hidden copy, like the pictures, and each frame waits a moment for the ground around the camera to finish building. So they show what the world looks like, but they don't show the frame rate or the way the ground pops in while you fly. Every video is between 33 and 36 seconds long. Clip 1 is a tour through eight different seeds, with 4.5 seconds for each one.

<div>
<video controls loop muted playsinline preload="none" poster="assets/clips/worlds.jpg" style="max-width: 100%;">
<source src="assets/clips/worlds.mp4" type="video/mp4">
</video>
</div>

*Clip 1. One planet from each of eight seeds (1, 5, 3, 7, 13, 12, 6 and 9), 36 seconds. Each one gets its landscape type, sea, atmosphere and colours from its seed. Press play to start it.*

The planets aren't the only bodies in the system. Clip 2 is a flight over one of the two moons of planet 4. The moon has no air, so the sky is black, and the planet with its clouds and its ring fills most of it. The ring is seen edge-on, which is why it's a thin line. The camera is 170 metres above the ground and moves at 380 metres per second toward the point of the moon that faces the planet, so the planet climbs in the sky.

<div>
<video controls loop muted playsinline preload="none" poster="assets/clips/moon.jpg" style="max-width: 100%;">
<source src="assets/clips/moon.mp4" type="video/mp4">
</video>
</div>

*Clip 2. Flying over Moon 4.1 of seed 4 with planet 4 in the sky, 36 seconds. Press play to start it.*

From space you can see a planet's continents, its sea and its clouds through the edge of the atmosphere (Figures 11 and 12). All of that comes from values that were drawn for that planet: its radius, the level and type of its sea, the depth and colour of its atmosphere, and the landscape type that sets how tall and how sharp the terrain can get.

![A planet from space with pale continents in a blue sea and a bright blue rim of atmosphere](assets/images/atmosphere-3-planet-from-space.png)

*Figure 11. A planet from space with its atmosphere.*

![A planet from space half covered in cream-coloured clouds, with sea and land between them and a blue halo](assets/images/clouds-2-planet-from-space.png)

*Figure 12. The cloud layer seen from space.*

Clip 3 follows the camera from space down to the ground on the third planet of the system. It starts 350 km above the surface, passes the ring, goes through the cloud layer and lands on a slope above a bay, and at the end it turns toward the star.

<div>
<video controls loop muted playsinline preload="none" poster="assets/clips/descent.jpg" style="max-width: 100%;">
<source src="assets/clips/descent.mp4" type="video/mp4">
</video>
</div>

*Clip 3. From space to the ground on planet 3 of seed 4, 33 seconds. Press play to start it.*

Once you're down on the ground you see the landscape itself. Where the terrain is mountainous there are long ridged ranges (Figure 13), and a scorched planet can have a sea of lava (Figure 14). The sky takes its colour from the planet's own atmosphere and turns red and yellow at the horizon when the star is low (Figures 15 and 16). Since the ground is a 3D density field it can fold over itself into overhangs and now and then an arch (Figure 17), and the cave system from the previous section runs underneath it.

![Pale mountain ridges with sunlit faces and dark shadowed slopes under a dark blue sky](assets/images/terrain-3-mountains.png)

*Figure 13. Mountain ranges made of stacked ridges.*

![A bright orange sea of lava with dark crust between dark shores](assets/images/terrain-2-lava-sea.png)

*Figure 14. A lava sea on a scorched planet.*

![The star low over an orange-brown plain under a blue-grey sky that turns white round the star](assets/images/atmosphere-1-sunset-ground.png)

*Figure 15. The star close to the horizon, seen from the ground.*

![Orange-lit clouds along the horizon at sunset over a flat plain under a hazy sky](assets/images/clouds-1-sunset-clouds.png)

*Figure 16. Clouds at sunset.*

![Dark orange rocky ground rising to a ridge with a small natural arch against a hazy sky](assets/images/scale-4-sunlit-ground.png)

*Figure 17. Ground with a small arch on the ridge, which a heightmap couldn't produce.*

Clip 4 is a low flight over the mountains of planet 9, which is a frozen planet 14,000 km from its star. The camera stays about 120 metres above the ground and moves at 330 metres per second.

<div>
<video controls loop muted playsinline preload="none" poster="assets/clips/peaks.jpg" style="max-width: 100%;">
<source src="assets/clips/peaks.mp4" type="video/mp4">
</video>
</div>

*Clip 4. Flying over the snow-covered mountains of planet 9 of seed 4, 36 seconds. Press play to start it.*

Some planets have rings, built from dozens of thin bands with gaps between them, and the planet casts a shadow on them (Figure 18).

![Rings of several planets, before on the left and after on the right, where the new rings have many thin bands and a shadow from the planet](assets/images/rings-1-old-and-new.png)

*Figure 18. Rings before (left) and after (right) they were rebuilt with many thin bands and a shadow from the planet.*

The planets and moons move the whole time, but too slowly to see in a short clip, so I sped the orbits up for the last two. In Clip 5 time runs about 700 times faster, and the camera swings in from 1,500 km to 520 km from planet 4 and goes round it, from the lit side to the night side, so you see the ring and the two moons move. Clip 6 shows the whole system at about 300 times the normal speed, first from the side and then from above, while the camera moves in toward the star.

<div>
<video controls loop muted playsinline preload="none" poster="assets/clips/ringsweep.jpg" style="max-width: 100%;">
<source src="assets/clips/ringsweep.mp4" type="video/mp4">
</video>
</div>

*Clip 5. Planet 4 of seed 4 with its ring and two moons, with the orbits about 700 times faster than in the game, 36 seconds. Press play to start it.*

<div>
<video controls loop muted playsinline preload="none" poster="assets/clips/system.jpg" style="max-width: 100%;">
<source src="assets/clips/system.mp4" type="video/mp4">
</video>
</div>

*Clip 6. The planets and their moons going round the star, about 300 times faster than in the game, 36 seconds. Press play to start it.*

The part of the build that has most to do with my question is the analysis panel. You open it with Left Alt, and for whichever planet or moon is closest to the camera it lists each parameter with the value that was drawn and says whether that value is low, mid or high in its range. It also shows what kind of sea the planet has, and ends with a line that picks out the values that stand out. This is the part of the panel's text that describes planet 3 of seed 4, the planet in Clips 3 and 4:

```
Landscape mountains
Biome cold  (distance from the star's surface 3178218 m, warmth 0.79)
Radius 159373.8 m  low  (planet size)
Terrain height 1849.49 m  high  (height of the mountains and depth of the sea floor)
Feature size 4564.46 m  low  (how wide the hills are)
Octaves 12  high  (layers of fine bumps)
Gain 0.56  high  (how strong the fine bumps are)
Sharpness 1  high  (how mountainous: low rolling hills or tall ridged ranges, biome shifted it +0.06)
Warp 320.42 m  low  (how much the ground folds over)
Overhang 247.93 m  mid  (ledges and leaning rock)
Cave scale 397.22 m  low  (distance between tunnels)
Cave width 0.09  low  (how wide the tunnels are)
Cave depth 715.23 m  low  (how deep caves reach)
Colour patch size 2242.3 m  mid  (how big the colour patches are)
Peak line 0.7  high  (how low the peak colour starts)
Lumpiness none  (big lumps that change the outline)
Crater depth none  (round dents)
Terrace steps none  (stairs in the hills)
Colour bands 0.46  low  (stripes of colour)
Accent patches 0.43  mid  (patches of a second colour)
Sea water  (level +10 m from the mean radius; ground below it is under the sea)
Atmosphere 72323 m deep (45 % of the radius), density 2.04 (1 is the Earth's), blue sky, haze 0.8 (1 is the Earth's)
Polar caps none  (white or pale ground near the poles)
Ring 208169 to 256702 m from the centre
Stands out: low radius, high terrain height, low feature size, high octaves, high gain, high sharpness, low warp, low cave scale, low cave width, low cave depth, high peak line, low colour bands
```

## VI. Reflection

### What the result shows

My build doesn't really answer the question I asked, only a smaller version of it. What it shows is that a seed, a set of parameters drawn between a minimum and a maximum, and a 3D density field are enough to get planets that look clearly different from each other and that have caves and overhangs.

The most useful thing I learned is where the variation comes from in my own generator. As long as every planet drew its values from the same wide ranges they all looked alike, and they only started to differ when each landscape type got ranges of its own. In my version, what the ranges are set to mattered more than which random value gets picked inside them. That matches the Min and Max structure on the modding wiki, and it's as close as my own evidence gets to the real game.

I noticed two more things during the build, but I haven't tested either of them by changing one parameter at a time, so they're my own reasoning. One is that the relation between how tall the terrain is and how wide its features are decides whether a planet keeps its round shape or breaks up into spikes. The other is that what you notice first from space is the widest layer, the continents and the sea. When it comes to No Man's Sky itself, the structure as a whole comes from Hello Games, but everything that depends on actual numbers is still Suggested.

### What I couldn't verify

I never recorded any observations from the game itself, which is why nothing in this article is labelled Observed. I didn't read the game's data files either, so I don't know what its real parameter ranges are. The analysis panel tells you which values a planet got and which of them are unusual, but it doesn't measure how much each value changes the way the planet looks. That means it answers "which parameters were drawn" better than "which parameters caused the variation". My choice of surface nets is also based on what I read, since I never ran a test of my own against marching cubes.

The build has limits that I know about. The levels of detail swap in a single frame, so you can see the ground pop. On the biggest planets a float is only accurate to about 30 mm at the surface, and the camera shakes by up to 125 mm per frame when it should be standing still. Tunnels end in dark rock after about 250 metres, the star is much bigger in the sky than it should be, and the orbits are copied from our own solar system and not from anything I know about the game. Most of my measurements were also made in the hidden copy of the project, without real keyboard and mouse input, and the pictures and clips are rendered from that copy.

### What I would do differently

If I started over I would've opened the game's data files, and if I had done that early, and kept a table of observations from the game, I would have had Observed claims next to the ones from Hello Games and real numbers to compare my build with. I'd also give each landscape type its own ranges from the first day and build at full scale from the beginning. When the planets grew I had to add a floating origin, change how the depth buffer is used and replace the level of detail system, and every range I had tuned at the small scale had to be tuned again.

On the first day I wrote in my logbook that the question was approved but not very well thought through, and I understand why now. "How does No Man's Sky create variation" can't be fully answered from what's public, so the question in this article is the narrower one about which parameters carry the variation in a small seeded planet generator, which is what I was able to test. My logbook also has a few days where I got no work done, and I stopped writing in it before the build was finished. If I had kept it up every day this article would have been easier to write, and easier for a reader to trust.

The next step would be the test I never did: lock the seed, change one parameter at a time and let the panel report how much the planet changes. That would give me the other half of the answer. After that I'd compare my ranges with the real values in the game's files, and get rid of the camera shake by rendering the planet relative to the camera in double precision.

## Sources

- Innes McKendrick, "Continuous World Generation in No Man's Sky", GDC 2017. <https://gdcvault.com/play/1024265/Continuous-World-Generation-in-No>
- Sean Murray, "Building Worlds Using Math(s)", GDC 2017. <https://gdcvault.com/play/1024514/Building-Worlds-Using>
- "Terrain Generation", NMS Modding Wiki. <https://nmsmodding.fandom.com/wiki/Terrain_Generation>
- Ryan Geiss, "Generating Complex Procedural Terrains Using the GPU", chapter 1 of GPU Gems 3, NVIDIA. <https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-1-generating-complex-procedural-terrains-using-gpu>
- Andreas Baerentzen, "Isosurface Polygonization", DTU, 2005. <https://people.compute.dtu.dk/janba/gallery/polygonization.html>
- NASA Goddard Space Flight Center, "Planetary Fact Sheet". <https://nssdc.gsfc.nasa.gov/planetary/factsheet/>
- NASA Scientific Visualization Studio, "Deep Star Maps 2020", the star map behind the skybox.
