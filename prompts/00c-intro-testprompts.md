# 00c – Test-Prompts Intro (günstig)

Zweck: testen, ob die Sheets halten (Gesichter, Kamel, Outfits), bevor die teuren 15-s-Clips laufen.
Reihenfolge: erst die zwei Bilder (billig), nur wenn die passen, die zwei 5-s-Videos.

Credits sparen:
- Video immer **5 s**, **niedrigste Auflösung** (720p reicht zum Testen), **nur 1 Variante** statt 4.
- Immer Bild → Video: das getestete Startbild ist @image1. So würfelt das Video nicht noch mal das ganze Bild neu.
- Wenn ein Test scheitert: nur die eine kaputte Sache im Prompt ändern, nicht alles neu schreiben.

---

## Test 1 – Bild: Kater-Selfie (Nano Banana Pro, 9:16)

Anhängen: Sheet Dougie, Sheet Kamel mit Johnnys Sachen, Location `@DesertStage` (falls schon da, sonst weglassen).
Prüft: Dougies Gesicht, Kamel mit lila Bandana, Handy-Look.

```text
Vertical 9:16 smartphone front-camera selfie, photorealistic, slightly soft and over-sharpened like a real phone photo, wide-angle lens distortion.
Extreme close-up of the man from the first reference image lying on his back in pale desert sand: around 30, heavy-set, wavy brown hair, full brown beard with sand in it, black paisley bandana, eyes half open and bloodshot, face filling the lower two thirds of the frame.
From the right edge, the huge pink tongue and furry muzzle of the camel from the second reference image touch his right cheek; its red tassel bridle and a purple bandana tied on top of its head are visible.
Above him, out of focus: low golden morning sun and a wall of stacked black guitar amplifiers with a thin column of grey smoke.
```

## Test 2 – Bild: Band auf dem Teppich in Ketsch (Nano Banana Pro, 9:16)

Anhängen: Sheets Tobi, Johnny, Dougie, Markus (in dieser Reihenfolge).
Prüft: alle vier gleichzeitig in einem Bild. Das ist der schwierigste Test, weil die KI bei vier Gesichtern gern mischt.

```text
Vertical 9:16 photorealistic film still, grey drizzly morning in a small German town.
Four rock musicians sit cross-legged side by side on a deep red and gold Persian carpet lying on a wet front lawn, facing the camera, instruments on their laps, serious faces.
From left to right: the man from reference image 1 with long dark-brown curly hair and a silver Flying V guitar; the man from reference image 2 with long dirty-blond hair, long chin beard, purple bandana and purple wristbands, holding a dark bass guitar; the man from reference image 3, heavy-set with wavy brown hair and full beard, holding a microphone; the man from reference image 4, slim with short dark hair and tattoo sleeves, holding a snare drum and sticks. Each face and outfit 100% matches its reference.
Behind them: beige terraced house with closed white roller shutters, a garden gnome, a privet hedge on the left. Over the hedge, an old man in a brown bathrobe holds a dripping green garden hose. Low camera, 40 cm above the grass, drizzle visible, flat overcast light, desaturated colors, only the carpet is saturated.
```

---

## Test 3 – Video 5 s: Kamel leckt Dougie (Seedance 2.5, aus Test 1)

Anhängen: @image1 = Ergebnis Test 1, @image2 = Sheet Dougie, @image3 = Sheet Kamel.
Prüft: ob Bewegung, Zunge und Handy-Wackeln echt wirken.

```text
SCENE CONTEXT
Morning in the desert. A hungover man films a selfie while lying in the sand; a camel licks his cheek. The video starts exactly on @image1.

ACTIVE REFERENCES
@image1: start frame. 100% matches the reference.
@image2: the man, heavy-set, wavy brown hair, full beard, black paisley bandana, lying on his back, holds the phone. 100% matches the reference.
@image3: the camel, red tassel bridle, purple bandana tied on top of its head. 100% matches the reference.

FORMAT MODE
One continuous handheld phone shot, 5 seconds, real time, the camera does not cut on its own.

CAMERA
Phone front camera at arm's length, 40 cm above his face, constant small wobble of 2 cm.

ACTION
0.0s to 3.0s — The camel's wide wet tongue licks slowly up his right cheek from jaw to temple, pushing the skin up and leaving a shine.
3.0s to 5.0s — He stays completely still; only his eyes slide slowly right toward the camel. He blinks once.

PERFORMANCE
Total deadpan, slack face, bloodshot eyes, sand grains in the beard.

LIGHTING
Low golden morning sun from behind, 4000K, soft sand bounce on his face.

AUDIO
Desert wind, a wet lick, the camel snorting. No music, no speech.

POSITIVE LOCKS
Face, beard and bandana stay identical to @image2 throughout. The camel keeps the purple bandana on its head. Clean picture without on-screen text.
```

## Test 4 – Video 5 s: Teppich hebt ab (Seedance 2.5, aus Test 2)

Anhängen: @image1 = Ergebnis Test 2, dann @image2 bis @image5 = Sheets Tobi, Johnny, Dougie, Markus.
Prüft: ob alle vier Gesichter beim Bewegen gleich bleiben und ob der Teppich-Effekt glaubwürdig ist.

```text
SCENE CONTEXT
Grey drizzly morning on a front lawn in a small German town. Four musicians sit on a Persian carpet that slowly lifts off the wet grass while the neighbor watches over the hedge. The video starts exactly on @image1.

ACTIVE REFERENCES
@image1: start frame. 100% matches the reference.
@image2: guitarist, far left, long dark-brown curly hair, silver Flying V. 100% matches the reference.
@image3: bassist, second from left, long dirty-blond hair, purple bandana, dark bass. 100% matches the reference.
@image4: singer, second from right, heavy-set, wavy brown hair, full beard, microphone. 100% matches the reference.
@image5: drummer, far right, short dark hair, tattoo sleeves, snare drum. 100% matches the reference.

FORMAT MODE
One continuous shot, 5 seconds, real time, the camera does not cut on its own.

CAMERA
Locked off, low angle, 40 cm above the lawn, 63° wide. Static, no movement.

ACTION
0.0s to 1.5s — The carpet fringe ripples in a sudden breeze.
1.5s to 5.0s — The carpet stiffens flat and rises steadily to one meter above the lawn at 1 km/h, water dripping from its edges onto the grass. The bassist slowly pulls his purple bandana tighter with both hands. Behind the hedge the neighbor's jaw drops slowly.

PERFORMANCE
The four musicians stay completely deadpan, steady eyes, as if this is their daily commute.

PHYSICS
The heavy wool carpet sags under four people, then tightens flat as it lifts. Water runs off the fringe in thin strings. Drizzle falls at a slight angle.

LIGHTING
Flat overcast sky, soft even light from above, 8500K, low contrast; the red and gold carpet is the only saturated color.

AUDIO
Drizzle on leaves, a deep soft whoosh as the carpet lifts. No music, no speech.

POSITIVE LOCKS
Exactly four musicians, seated in the same order left to right throughout, each identical to their reference. Clean picture without on-screen text.
```

---

## Auswertung (kurz notieren)

| Test | Hält das Gesicht? | Hält das Outfit? | Wirkt es echt? | Was ändern? |
|---|---|---|---|---|
| 1 Selfie | | | | |
| 2 Teppich-Bild | | | | |
| 3 Kamel-Lecken | | | | |
| 4 Teppich hebt ab | | | | |

Wenn Test 2 bei vier Gesichtern mischt: Gruppenbild aufteilen (je zwei Musiker pro Bild) oder in Cinema Studio mit einzelnen Shots arbeiten.
