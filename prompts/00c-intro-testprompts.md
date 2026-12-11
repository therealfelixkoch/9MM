# 00c – Test-Prompts Intro: Cinema Studio, 16:9, 5 Shots am Stück

Zwei Generierungen für das ganze Intro (0:00 bis 0:35), jeweils 15 s mit 5 Shots und harten Schnitten:
- **Test A** – Wüste, der Morgen danach (Song 0:00–0:12)
- **Test B** – Ketsch, Teppichstart (Song 0:12–0:35)

Credits sparen:
- Erst den **Startframe als Bild** (Nano Banana Pro, 16:9). Nur wenn der passt, das Video.
- Video: **1 Variante**, 15 s. Auflösung in drei Stufen: **480p**, bis Schnitte und Handlung sitzen → **einmal 720p** für die Gesichter → **1080p** erst final.
- Höhere Auflösung erzeugt einen neuen Take, kein Hochrechnen. Einen guten 480p-Take lieber per Upscale in Higgsfield hochziehen.
- Scheitert ein einzelner Shot, nur diesen Shot im Prompt ändern.

**Einstellungen in Cinema Studio 4.0:** Charaktere einmal über @ als Element anlegen (in Higgsfield heißen sie dann `@char_Dougie`, `@char_Tobi`, `@char_Johnny`, `@char_Markus`, `@char_Guenther`), dann im Prompt per @ einfügen. Film-Setup, Kamera, Farbpalette, Beleuchtung auf **Auto** lassen (steht alles im Prompt). Zum Testen: 720p, 15 s, Anzahl 1, Ton aus.

Wenn die Varianten-Sheets (Markus im Bauchtanzkostüm, Kamel mit Johnnys Sachen) noch fehlen: die normalen Sheets anhängen, der Text beschreibt die Änderungen mit.

---

## Test A – Wüste, der Morgen danach

Referenzen in dieser Reihenfolge:
- @char_Dougie = Sheet Dougie
- @char_Tobi = Sheet Tobi
- @char_Markus = Sheet Markus (im Bauchtanzkostüm)
- @char_Guenther = Sheet Kamel Günther (mit Johnnys Sachen)

### Startframe (Bild-Modus Cinema Studio oder Nano Banana Pro, 16:9)

Charaktere per @ einbinden, damit Outfits schon im ersten Bild stimmen. Im Video danach trotzdem wieder per @ einbinden (ab Shot 2 braucht es die Sheets für die Nahaufnahmen).

```text
Cinematic 16:9 film still, anamorphic widescreen, photorealistic. Dawn in a flat stone desert near Marrakech. Extreme wide shot from low height: in the center, a makeshift pallet stage with a wall of twelve stacked black guitar amplifiers, two tipped over, a thin column of grey smoke rising from one. Scattered in the sand: empty beer cans, a toppled drum kit, cables, a half-buried Persian carpet, a dark bass guitar half-buried with its neck pointing up.
Camera left of the stage: @char_Markus asleep sitting upright against a tipped amplifier, wearing a turquoise belly-dance costume with gold coins over his black tank top.
Two meters right of the stage: @char_Tobi lying face-down in the sand, open leather vest, leather trousers with rows of buckles, a silver Flying V guitar beside him.
Foreground right: @char_Dougie lying on his back, arms spread, sand in his beard.
Far right: @char_Guenther the camel standing still, red tassel bridle, a purple bandana tied on top of its head, purple wristbands on both front legs.
Each character 100% matches their reference. Low sun rising behind the stage, long shadows toward the camera, dust haze, warm amber light, soft oval bokeh.
```

### Video (Cinema Studio / Seedance 2.5)

```text
SCENE CONTEXT
Dawn after a wild night in the stone desert near Marrakech. Three hungover rock musicians wake up scattered around a smoking open-air stage. A camel licks the singer awake. He finds the drummer in a belly-dance costume, the guitarist hugging his guitar like a teddy bear, and the camel wearing the purple bandana and purple wristbands of their missing bassist. The bassist's bass guitar lies half-buried in the sand. He is gone.

ACTIVE REFERENCES
@char_Dougie: the singer, around 30, heavy-set, wavy brown hair, full beard, black paisley bandana, open leather vest over a tattooed chest, sand in his beard. 100% matches the reference.
@char_Tobi: the guitarist, slim, long dark-brown curly hair, open black leather vest over a bare chest, black leather trousers with rows of buckles, a silver Flying V guitar lying beside him. 100% matches the reference.
@char_Markus: the drummer, slim, short dark hair, reddish-brown beard, tattoo sleeves, wears a turquoise belly-dance costume with rows of small gold coins over his black tank top. 100% matches the reference.
@char_Guenther: the camel, sandy coat, red tassel bridle with three brass bells, a purple bandana tied on top of its head, a purple wristband around each front leg. 100% matches the reference.

LOCATION MAP
Center: a pallet stage with a wall of stacked black amplifiers, two tipped over, thin smoke rising from one. Camera left of the stage: the drummer asleep sitting against a tipped amplifier. Foreground right: the singer lying on his back. Two meters right of the stage: the guitarist face-down. Far right: the camel. In the sand between singer and camel: a dark bass guitar half-buried, neck pointing up. Background: flat stone desert, faint Atlas mountains. The low sun rises behind the stage.

FIRST FRAME / BLOCKING
Extreme wide establishing shot matching the start frame: stage centered, small figures scattered in the sand, the camel in silhouette on camera right, smoke column rising straight.

FORMAT MODE
Timed multishot, total length 15 seconds, five shots. Cuts only at the specified points, the camera does not cut on its own.

OPTICS
Shot 1: extreme wide, 84°. Shot 2: close-up, 29°. Shot 3: wide, 47°. Shot 4: medium, 29°. Shot 5: medium close-up, 18°. Anamorphic widescreen character with soft oval bokeh and horizontal flares, no drift mid-segment.

CAMERA
Cinematic camera with wide tonal latitude and soft highlight roll-off. Operator on the shadow side, axis facing the rising sun. Slow, motivated movements: slow push, locked off, lateral track, low angle.

ACTION
0.0s to 3.0s — Slow push-in at 2 km/h, 1.5 m above the sand, on the smoking stage and the scattered figures. A light gust drags sand across the foreground.
3.0s HARD CUT
3.0s to 6.0s — Locked-off close-up from above on @char_Dougie lying on his back. The camel's wide wet tongue enters from the right and licks slowly up his cheek from jaw to temple. His eyes open; only his eyes slide right.
6.0s HARD CUT
6.0s to 9.0s — Lateral track left to right at 3 km/h at seated eye height: @char_Markus asleep upright against the tipped amplifier, the gold coins on his hip scarf rising and falling with each breath; then @char_Tobi slowly rolls from his stomach onto his back, pulls the silver Flying V onto his chest and hugs it like a teddy bear, eyes still closed.
9.0s HARD CUT
9.0s to 12.0s — Low angle from the sand, 30 cm high: @char_Dougie sits up slowly, sand falling off his vest, and looks up at @char_Guenther. The camel stands two meters away, chewing on the loose end of the purple bandana on its head; the purple wristbands sit on its front legs. In the foreground the half-buried bass guitar fills the left edge of frame.
12.0s HARD CUT
12.0s to 15.0s — Medium close-up on @char_Dougie. He raises one hand and counts toward the camera with his fingers: one, two, three. His hand stays at three. His eyes drop slowly to the half-buried bass guitar beside him.

PERFORMANCE
Total deadpan from everyone, as if this is a normal Tuesday. Slack faces, slow blinks, dry lips, reddened eyes with morning crust, sunburn on noses, sand grains in beards and hair. The camel chews with a bored half-lidded gaze and blinks once in shot 4.

PHYSICS
The camel's tongue is heavy and wet and pushes the cheek skin up as it moves. Sand trickles off backs and vests as the men move. Gold coins clink and swing. The smoke column bends right in a light breeze. The bandana end stretches as the camel chews.

LIGHTING
Low golden sun rising behind the stage, white balance 4000K, long shadows toward the camera, warm rim light on hair and beards, soft bounce from the pale sand onto faces. Dust haze visible at 40 meters depth, 20% in shot 1, 10% in the close shots.

COLOR GRADE
Warm amber and dusty ochre desert, deep black amplifiers and leather. The turquoise belly-dance costume and the purple bandana on the camel are the two saturated accents that pull the eye.

AUDIO
Desert wind, the camel chewing and snorting, faint electric hum from the amplifiers, coins clinking. No music, no speech.

STYLE
Photoreal cinematic feature-film look, anamorphic, fine film grain.

OUTPUT SETTINGS
16:9 widescreen, real time, 24 fps.

POSITIVE LOCKS
Exactly three musicians in the scene: singer, guitarist, drummer; each identical to their reference in every shot. The camel wears the purple bandana and purple wristbands in every shot it appears. The drummer wears the belly-dance costume throughout. Clean picture without on-screen text.
```

---

## Test B – Ketsch, Teppichstart

Referenzen in dieser Reihenfolge:
- @char_Tobi = Sheet Tobi
- @char_Johnny = Sheet Johnny
- @char_Dougie = Sheet Dougie
- @char_Markus = Sheet Markus

### Startframe (Nano Banana Pro, 16:9) – ohne Charaktere, nur das Ortsschild (optional, kann weg)

```text
Cinematic 16:9 film still, anamorphic widescreen, photorealistic. Grey drizzly morning in a small German town. A yellow German town-entrance sign with black letters reading "Ketsch" stands at the roadside and fills the right half of the frame; wet asphalt runs along the left half; drizzle streaks visible against a dark hedge behind the sign. Flat overcast light, desaturated grey-green colors, raindrops running down the sign.
```

### Video (Cinema Studio / Seedance 2.5)

```text
SCENE CONTEXT
Grey drizzly morning in Ketsch, a small German town. Four rock musicians unroll a Persian carpet on the wet front lawn of a terraced house, sit down on it with their instruments, and the carpet lifts off into the sky while the elderly neighbor watches over the hedge holding a garden hose.

ACTIVE REFERENCES
@char_Tobi: Tobi, guitarist, slim, long dark-brown curly hair, black bandana, open black leather vest over a bare chest, black leather trousers with rows of buckles, carries a silver Flying V guitar. 100% matches the reference.
@char_Johnny: Johnny, bassist, long straight dirty-blond hair, long chin beard, purple bandana, black leather vest with a white skull patch on the left chest over a black shirt, purple wristbands, carries a dark bass guitar. 100% matches the reference.
@char_Dougie: Dougie, singer, around 30, heavy-set, wavy brown hair, full beard, black paisley bandana, open leather vest over a tattooed chest, holds a microphone with a coiled cable. 100% matches the reference.
@char_Markus: Markus, drummer, slim, short dark hair, reddish-brown beard, black bandana, black sleeveless tank top, tattoo sleeves, ripped grey jeans, carries a snare drum and sticks. 100% matches the reference.

LOCATION MAP
Foreground: wet lawn with shallow puddles and a weathered garden gnome. Midground: front garden of a beige terraced house with closed white roller shutters; the carpet lies in the center of the lawn. Background camera left: a waist-high privet hedge; behind it stands the neighbor, an old man around 70 with a grey comb-over, in a faded brown bathrobe and checked slippers, holding a dripping green garden hose. Background: a row of identical terraced houses under a flat grey sky. Light falls evenly from the overcast sky.

FIRST FRAME / BLOCKING
A yellow town-entrance sign reading "Ketsch" fills the right half of the frame; wet asphalt on the left half; drizzle against a dark hedge behind it.

FORMAT MODE
Timed multishot, total length 15 seconds, five shots. Cuts only at the specified points, the camera does not cut on its own.

OPTICS
Shot 1: wide, 47°. Shot 2: wide, 63°. Shot 3: low wide, 63°. Shot 4: medium close-up, 29°. Shot 5: extreme wide, 84°. Anamorphic widescreen character with soft oval bokeh, no drift mid-segment.

CAMERA
Cinematic camera with wide tonal latitude and soft highlight roll-off. Operator on the street side, axis facing the house, on the shadow side of the hedge. Slow, motivated movements: static, dolly, low angle, crane.

ACTION
0.0s to 2.5s — Static at 1.5 m height on the sign "Ketsch". A small grey hatchback passes left to right at 30 km/h, spray lifting off its tyres.
2.5s HARD CUT
2.5s to 6.0s — Dolly-in at 2 km/h from the garden gate. @char_Tobi and @char_Johnny kneel and roll the deep red and gold carpet open across the wet lawn from left to right; @char_Dougie and @char_Markus walk behind them carrying the microphone, the snare drum and the guitars. The neighbor watches over the hedge on camera left.
6.0s HARD CUT
6.0s to 9.5s — Low angle, camera 40 cm above the lawn, locked off. All four sit cross-legged on the carpet facing the camera, left to right @char_Tobi, @char_Johnny, @char_Dougie, @char_Markus, instruments on their laps. The fringe ripples, the carpet stiffens and rises steadily to one meter above the lawn, water dripping from its edges. @char_Johnny slowly pulls his purple bandana tighter with both hands and looks straight ahead.
9.5s HARD CUT
9.5s to 12.0s — Medium close-up on the neighbor behind the hedge, locked off. His jaw drops slowly, his eyes follow something rising out of frame, the hose dripping onto his slippers. He blinks once.
12.0s HARD CUT
12.0s to 15.0s — Crane rising from behind the hedge. The carpet climbs past the rooftops at 15 km/h toward the grey cloud ceiling, the four musicians small and upright on it. In the foreground camera left the neighbor raises the hose upward; the water arc rises as high as two people stacked head to toe and falls back onto his own head.

PERFORMANCE
The four musicians stay completely deadpan: steady eyes, relaxed jaws, slow deliberate movements, as if this is their daily commute. Rain droplets bead on skin and leather, wet hair strands cling to foreheads, breath visible in the cold air.

PHYSICS
The heavy wool carpet sags under four people, then tightens flat as it lifts. Water drips from the fringe in thin strings. Drizzle falls at a 10° angle and moves long hair and bandana ends. The hose water arc follows gravity and splashes on impact.

LIGHTING
Overcast sky as one giant soft box from above, low contrast, white balance 8500K. Wet asphalt, roof tiles and leather vests reflect the grey sky. Drizzle haze at 30 meters depth, fog 15% in shots 1 to 4, rising to 35% in shot 5 as the carpet enters the cloud.

COLOR GRADE
Desaturated suburban grey-green: olive wet lawn, flat beige facades, muted brown bathrobe. The carpet's deep red and gold weave is the only saturated color and the visual focus of every shot.

AUDIO
Drizzle on leaves, a car on wet asphalt, the hose trickling, a deep soft whoosh as the carpet lifts. No music, no speech.

STYLE
Photoreal cinematic feature-film look, anamorphic, fine film grain.

OUTPUT SETTINGS
16:9 widescreen, real time, 24 fps.

POSITIVE LOCKS
Exactly four musicians, always in the same order left to right on the carpet, each identical to their reference in every shot. The neighbor wears the brown bathrobe in every shot. Only the town sign shows text.
```

---

## Auswertung

| Test | Gesichter halten? | Outfits halten? | Schnitte sauber? | Was ändern? |
|---|---|---|---|---|
| A Wüste | | | | |
| B Ketsch | | | | |
