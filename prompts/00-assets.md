# 00 – Assets: Charaktere, Varianten, Kamel, Locations

Grundlage: `skript/drehbuch.md` (v2 „Wo ist Johnny?“).
Band: **Dougie** (Gesang + Gitarre), **Tobi** (Gitarre), **Johnny** (Bass), **Markus** (Drums).
Tool für alle Bilder: **Nano Banana Pro** in Higgsfield. Immer das Originalfoto der Person als Referenz mitgeben.
Regeln (aus `short-drama-screenwriter`): grauer Hintergrund, drei Ansichten, auf der Ganzkörper-Frontansicht bleibt das Gesicht leer. So nimmt das Videomodell das Gesicht nur aus der Nahaufnahme und die Person bleibt in jedem Clip gleich.

Wenn deine Ganzkörper-, Medium- und Gesichter-Sheets schon fertig sind: weiterverwenden. Neu sind vor allem die **Varianten** (Abschnitt B), das **Kamel** (C) und die **Locations** (E).

## Referenznamen

| Name | Was | Wo gebraucht |
|---|---|---|
| @char_Dougie | Gesang + Gitarre | überall |
| @char_Tobi | Gitarre, Standard | Tag 1, Performance |
| @char_TobiHenna | Tobi mit Henna „Mama“ | Gegenwart |
| @char_Markus | Drums, Standard | Tag 1, Performance |
| @char_MarkusBellydance | Markus im Bauchtanzkostüm | Gegenwart |
| @char_Johnny | Bass, Standard | Tag 1, Performance, Outro |
| @char_JohnnyParty | Johnny im Seidenmantel | Refrain 3 |
| @char_Guenther | das Kamel, mit Johnnys lila Bandana + Schweißbändern | fast überall |
| @OldMan | der Alte mit zwei Zähnen (Esel, Sebsi, goldene Kalaschnikow) | viele Szenen |
| @Neighbor, @CamelDealer, @TeaHost | Nebenfiguren | je eine Szene |
| @DesertStage, @Medina, @OldBar, @RoofTerrace, @HotelPool, @FrontYardKetsch, @Rehearsal | Locations | siehe E |

## A. Charaktersheet (Vorlage für alle vier Musiker)

Foto der Person anhängen, die eckige Klammer ersetzen. Speichern als `@char_Dougie`, `@char_Tobi`, `@char_Johnny`, `@char_Markus`.

Dein Workflow mit drei Einzelbildern (Gesicht nah, Front ohne Gesicht, Rückansicht) passt genauso. Die Vorlage unten macht alle drei auf einem Bild; für Einzelbilder einfach nur die jeweilige Ansicht anfordern.

```text
Character reference sheet of the man in the attached photo, 16:9, plain neutral mid-grey studio background, soft even front light, photorealistic.
Three views side by side: left, full-body front view; center, full-body back view; right, head-and-shoulders close-up of his face.
On the full-body front view, leave the face blank: a smooth, featureless oval, no eyes, nose or mouth. The close-up on the right is the only face in the image and matches the attached photo exactly: same face shape, skin, hair, beard and age.
Outfit exactly as in the photo: [OUTFIT].
Standing straight, arms relaxed, feet shoulder-width apart, same proportions in all three views. Clean picture without text, labels or logos except the patch described above.
```

Outfits zum Einsetzen (nach euren Sheets):
- **Dougie:** `around 30, heavy-set, shoulder-length wavy brown hair, full brown beard, black paisley bandana, black leather vest with silver clasps worn open over a hairy chest covered in colorful tattoos, full color tattoo sleeves on both arms, silver chain with a skull pendant, silver chain bracelets, black leather trousers with lacing down the outer seams, wallet chain, black leather boots`
- **Tobi:** `early 40s, slim, long dark-brown curly hair, stubble, black bandana with a white emblem, open black leather vest with silver clasps over a bare hairy chest, silver chain with a pendant, skull tattoo on the left upper arm, black sweatbands on both wrists, studded belt, black leather trousers with rows of buckles down the sides, wallet chains, black lace-up boots, a silver Flying V guitar on a strap over his back`
- **Johnny:** `mid 40s, long straight dirty-blond hair, long chin beard with mustache, purple bandana with a small white pattern, black leather vest with silver clasps, a white skull patch on the left chest and a small yellow patch on the right, black shirt, silver skull pendant, small tattoos on both upper arms, purple wristbands on both wrists, black skinny jeans, black Chelsea boots`
- **Markus:** `late 30s, slim, short dark-brown hair, reddish-brown beard with mustache, black paisley bandana tied at the back of the head, black ear tunnels, black sleeveless tank top with a skull print reading "9mm Headshot", full tattoo sleeves on both arms, small anchor tattoo on the back of the neck, silver chain, turquoise western belt buckle, red lanyard with keys, wallet chain, dark-grey ripped biker jeans, black Chelsea boots`

Hinweis Markus: Auf dem Sheet trägt er das Shirt einer anderen Band. Fremde Logos bekommt die KI selten sauber hin, deshalb steht im Prompt ein 9mm-Tanktop. Wenn er sein Shirt behalten soll, die Stelle einfach durch `black sleeveless band tank top with a colorful print` ersetzen.

## B. Varianten (Edit des fertigen Sheets, Nano Banana Pro)

Das fertige Sheet anhängen. Gesicht, Körper, Hintergrund und Layout bleiben gleich, nur das Genannte ändert sich.

**@char_TobiHenna**
```text
Edit the attached character sheet. Keep the face, hair, body proportions, outfit, grey background and three-view layout exactly the same. Change only this: across his bare chest, between the open vest panels, a fresh dark-brown henna drawing of ornate swirls and leaves with the word "Mama" in large curly letters in the center. The henna also shows on the back view across the shoulder blades as a matching swirl pattern. Add light sand dust on the leather trousers with the buckles.
```

**@char_MarkusBellydance**
```text
Edit the attached character sheet. Keep the face, hair, body proportions, grey background and three-view layout exactly the same. Change only the outfit: over his black tank top he now wears a turquoise belly-dance costume, a sequined bra top stretched over the shirt, a low-slung hip scarf with rows of small gold coins, and a long sheer turquoise skirt over his ripped jeans. His own boots and tattoo sleeves stay visible. The costume is slightly too small and sits crooked. He stands straight and serious, like in a passport photo.
```

**@char_JohnnyParty**
```text
Edit the attached character sheet. Keep the face, hair, chin beard, purple bandana, purple wristbands, body proportions, grey background and three-view layout exactly the same. Change only the outfit: a loose wine-red silk dressing gown with gold embroidery, worn open over his black shirt and skull pendant, soft leather babouche slippers in yellow, a garland of white jasmine flowers around his neck. He looks relaxed and pleased.
```

## C. Günther, das Kamel

Zuerst das Standard-Sheet, dann die Variante mit Johnnys Sachen (die braucht man in fast jeder Gegenwart-Szene).

**@char_Guenther (Basis)**
```text
Animal reference sheet of one adult dromedary camel, 16:9, plain neutral mid-grey studio background, soft even front light, photorealistic.
Three views side by side: left, full-body side view facing left; center, full-body front view; right, close-up of the head in three-quarter view.
Distinctive features, identical in all views: sandy light-brown coat, slightly darker shaggy hump, long eyelashes, a chipped front tooth visible when the mouth is a little open, a red woven bridle with red wool tassels and three small brass bells under the chin, a small yellow ear tag in the left ear.
He stands calm, chewing, with a bored half-lidded look. Same proportions in every view. Clean picture without text.
```

**@char_Guenther mit Johnnys Sachen (Variante)**
```text
Edit the attached camel sheet. Keep the camel, coat, bridle, bells, ear tag, grey background and layout exactly the same. Add only this: a purple bandana with a small white pattern tied on top of his head between the ears like a biker, and a purple terry-cloth wristband around each front leg just above the knee.
```

## D. Nebenfiguren

Ein Bild pro Figur, Ganzkörper + Gesicht nebeneinander, grauer Hintergrund.

**@Neighbor**
```text
Character reference sheet, 16:9, plain mid-grey background, photorealistic. Left: full-body front view with a blank featureless face. Right: head-and-shoulders close-up with the face.
A German man around 70, thin grey comb-over, reading glasses on a cord, faded brown terry-cloth bathrobe tied with a belt, white undershirt, beige checked house slippers, holding a green garden hose with a spray nozzle. Stiff posture, suspicious squint.
```

**@OldMan**
```text
Character reference sheet, 16:9, plain mid-grey background, photorealistic. Left: full-body front view with a blank featureless face. Right: head-and-shoulders close-up with the face.
A very old Moroccan man around 90, thin and small, deeply lined sun-dark skin, white stubble, only two teeth left in a wide happy grin, brown wool djellaba with pointed hood down, yellow babouche slippers, holding a long thin wooden pipe with a small clay bowl. Twinkling eyes.
Second pose on the right edge: the same man riding a small grey donkey, holding a gold-plated rifle with engraved arabesques upright like a parade flag.
```

**@CamelDealer**
```text
Character reference sheet, 16:9, plain mid-grey background, photorealistic. Left: full-body front view with a blank featureless face. Right: head-and-shoulders close-up with the face.
A Moroccan man in his 30s with the energy of a used-car salesman: slicked-back black hair, thin mustache, shiny teal short-sleeve shirt open at the collar, thick gold chain, white trousers, a clipboard under one arm, a pen behind his ear, giving a big thumbs-up and a wide salesman smile.
```

**@TeaHost**
```text
Character reference sheet, 16:9, plain mid-grey background, photorealistic. Left: full-body front view with a blank featureless face. Right: head-and-shoulders close-up with the face.
A Moroccan tea-house owner in his 60s, calm and dignified, white knitted skullcap, grey beard, cream-colored djellaba, holding a silver teapot in one hand and a smartphone in the other. Gentle, knowing expression.
```

## E. Locations (keine Personen)

9:16 für die Gegenwart- und Handy-Szenen, bei Kino-Sets zusätzlich 16:9 generieren.

**@DesertStage** – Wüstenbühne am Morgen danach
```text
Location reference, 9:16, photorealistic, no people. Early morning in the Agafay stone desert near Marrakech, low golden sun from camera right, long shadows. A makeshift open-air rock stage on wooden pallets: a wall of twelve stacked black guitar amplifier cabinets, two of them tipped over, thin grey smoke rising from one. Empty beer cans, a toppled drum kit, cables snaking through pale sand, a deflated inflatable palm tree, a Persian carpet half buried in the sand. Atlas mountains faint on the horizon, haze at 40 meters depth.
```

**@Medina** – Gasse der Medina
```text
Location reference, 9:16, photorealistic, no people. A narrow winding alley in the Marrakech medina in late afternoon, terracotta-red walls, carved wooden doors, hanging brass lanterns, a stray cat on a doorstep, colorful carpets and leather bags hanging outside small shops, a slice of bright sky above, warm light bouncing off the walls, the alley forks into two identical paths in the background.
```

**@OldBar** – alte Bar
```text
Location reference, 9:16, photorealistic, no people. A small old bar in Marrakech at night, dark wood counter worn smooth, a row of tall wooden bar stools, green zellige tiles behind the shelves, warm amber bulbs, faded posters, a ceiling fan, an old fridge with beer bottles, cigarette haze in the air. The camera sits at the end of the counter looking along it.
```

**@RoofTerrace** – Dachterrasse des Alten
```text
Location reference, 9:16, photorealistic, no people. A rooftop terrace in the Marrakech medina at dusk, low walls of ochre clay, a faded wooden door leading out from a stairwell on camera left, thick floor cushions and worn carpets, a low brass table with a teapot, grapes and a long thin wooden pipe, a string of colored bulbs, potted geraniums, a caged canary, satellite dishes and other rooftops stretching to the horizon, a thin haze of smoke in the air.
```

**@HotelPool** – Hotelpool (wird mit einem Standbild aus eurem echten Pool-Clip abgeglichen)
```text
Location reference, 9:16, photorealistic, no people. A hotel pool in Marrakech in the afternoon, turquoise water, white loungers, palm trees, terracotta walls with arches, a bar counter at the far end, an old battered tour bus visible behind the low wall at the back. Harsh sun from above, sparkling reflections on the water.
```
Tipp: Besser ein Standbild aus dem echten Pool-Clip als Location nehmen, dann passt die KI-Arschbombe direkt dazu.

**@FrontYardKetsch** – Vorgarten in Ketsch (für Intro und Landung)
```text
Location reference, 16:9, photorealistic, no people. A grey drizzly morning in a small German town: the wet front lawn of a beige terraced house with white roller shutters closed, a weathered garden gnome, a waist-high privet hedge on camera left, a green garden hose coiled by the hedge, a row of identical terraced houses behind under a flat grey sky.
```

**@Rehearsal** – Proberaum Ketsch
```text
Location reference, 9:16, photorealistic, no people. A cramped band rehearsal room in a German basement: egg-carton foam on the walls, a worn Persian rug, a drum kit, a bass amplifier with a dark bass guitar leaning on it, band posters, a brown leather sofa, an overflowing ashtray, a crate of beer, a single bare bulb and a string of fairy lights.
```

Weitere Locations (Teehaus, Kamelhändler-Hof, Dächer, Ruine El-Badi, Bazar) schreibe ich zusammen mit den jeweiligen Clip-Prompts.
