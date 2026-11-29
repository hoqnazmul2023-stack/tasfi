# ORION AI — GOLDEN EDITION · Prompts vidéo par plan

À utiliser dans un générateur texte-vidéo (Runway Gen-3, Kling, Luma, Veo, Pika, Sora) **uniquement
pour les plans d'ambiance** (scène 1, halo, particules, révélation du Core). Tous les plans
d'interface doivent rester des captures réelles du site (fidélité absolue) — ne jamais demander à un
générateur d'IA de « dessiner » l'UI d'Orion.

Palette à coller dans chaque prompt : `deep black #0a0805 background, warm gold accents rgb(222,187,113),
soft golden rim light, off-white #f2f1f0 text, minimalist futuristic premium, high-end tech keynote,
subtle volumetric glow, shallow depth of field, 35mm anamorphic, slow camera move, elegant, dark cinematic`.

**Prompt négatif global :** `no text artifacts, no distorted hands, no faces, no watermark, no logo of other brands,
no shaky cam, no glitch, no oversaturation, no cartoon, no clutter`.

---

## Scène 1 — Introduction
**P1.1 « Naissance de la lumière »**
```
Pure black void. A single thin golden light line ignites at screen center and expands into a delicate
glowing ring, like a device booting up. Slow push-in, dust particles floating in golden light.
Ultra-minimal, premium tech keynote style. 1.5s, 30fps.
```
**P1.2 « Système qui s'initialise »**
```
Dark void with a faint golden circular progress ring rotating slowly around an off-screen center,
fine golden dust drifting upward, extremely subtle volumetric haze. Minimalist, elegant, cinematic.
Static camera with imperceptible zoom. 4.5s.
```
**P1.3 « Révélation »** (transition)
```
A vertical blade of warm golden light sweeps from left to right across a black screen, revealing
darkness behind it with soft volumetric glow and floating dust. Elegant, fast but smooth. 1.8s.
```

## Scène 2 — Site (à faire au screen-record + After Effects, pas en IA)
Rien à générer : utiliser les captures réelles (mouvements de caméra indiqués dans le storyboard).

## Scène 3 — Orion IA
**P3.A « Onde vocale »** (élément overlay, fond alpha)
```
Abstract golden audio waveform made of thin vertical bars pulsing gently on pure black background,
seamless loop, elegant, minimal, premium. Alpha channel, 4s loop.
```
**P3.B « Ligne d'action »** (overlay)
```
A thin golden light thread travels horizontally across a dark void and lands on a small glowing dot,
which blooms softly. Minimal, precise, premium tech style. 1.2s, alpha channel.
```

## Scène 4 — Control Panel
**P4.A « Maison sous la lumière »**
```
Stylized modern house at night made of thin golden light outlines on deep black, warm light turning on
room by room, soft golden particles rising, elegant architectural wireframe aesthetic, slow orbit.
5s, loop-friendly.
```

## Scène 5 — Orion Core
**P5.A « Turntable premium »**
```
Elegant smart display device with rounded triangular body, 8-inch glass screen showing a golden ring
logo, dark acoustic fabric base, rotating slowly 360 degrees on a black seamless background,
golden rim lighting, soft reflections on glass, floating golden dust, premium product film,
shallow depth of field, slow turntable, 8s.
```
**P5.B « Détail écran »**
```
Extreme close-up of a dark glass screen edge with a thin golden light reflection sweeping across it,
micro dust particles, black background, macro lens, elegant. 3s.
```
**P5.C « Détail tissu »**
```
Macro shot of dark recycled acoustic fabric texture with warm golden side light raking across the
weave, very shallow depth of field, premium product detail. 3.5s.
```

## Scène 6 — Parole → Action
**P6.A « Trajet lumineux »**
```
A thin golden light pulse travels along an elegant curved path connecting three glowing nodes on a
dark void, each node blooming softly as the pulse passes. Minimal, premium, tech. 6s, seamless.
```

## Scène 7 — Confidentialité
**P7.A « Données qui restent »**
```
Small golden light particles converge inward and are absorbed inside a glowing circular boundary on a
black background, a calm protective ring of light, no cloud, no internet imagery, serene and premium.
8s.
```

## Scène 8 — Espaces du compte
Rien à générer : captures réelles des pages (Connexion, Abonnements, Aide, SAV, Paramètres).

## Scène 9 — Conclusion
**P9.A « Écosystème réuni »**
```
Three dark glass UI panels float in a black void lit by warm golden rim light, arranged in elegant
depth, thin golden light threads connecting them, slow pull-back camera, golden dust, premium tech
keynote finale. 6s.
```
**P9.B « Logo final »**
```
Minimal golden ring emblem with a small star glows at the center of a black void, soft halo breathing,
fine golden dust, slow fade-in, extremely elegant. 4s.
```

---

## HeyGen (si voix off par avatar interdit ici — voix seule)
- Utiliser HeyGen **uniquement** pour la voix : `Create Video → Audio only`, coller le script
  `script_voix_off.md`, voix FR masculine («Henri» ou équivalent), vitesse −10 %.
- Exporter l'audio, puis l'importer dans CapCut/Premiere à la place du fichier `vo/orion_A_audio.mp3`.

## CapCut (mobile/desktop) — réglages exacts
1. Nouveau projet 16:9 → importer `orion_A_video.mp4` (déjà monté) **ou** reconstruire : importer les
   captures du dossier `shots/`, régler chaque plan sur 1080p/30.
2. Sous-titres : `Texte → Sous-titres auto → Importer` le fichier `orion_soustitres.srt`.
   Style : Inter Medium 40 px, blanc #F2F1F0, mots-clés en doré #DEBB71, fond 45 % noir, marge basse 96 px.
3. Transitions : « Fondu enchaîné » 0.3 s ou « Flash » 0.25 s entre scènes.
4. Audio : importer `orion_A_audio.wav` (musique+VO+SFX déjà mixés et duckés).
5. Export : 1080p, 30 fps, bitrate recommandé 20 Mbps, AAC 320 kbps.

## DaVinci Resolve — reconstruction manuelle
1. Project settings : Timeline 1920×1080 · 30 fps · Rec.709.
2. Importer `shots/*.png` (3840×2160) ; pour chaque plan : clip dans la timeline +
   `Transform > Zoom` (Keyframes) + `Position` selon le storyboard ; easing `Smooth`.
3. Effets : `ResolveFX Light > Glow` (or, faible) sur les scènes sombres ; vignette `ResolveFX Blur > Vignette`.
4. Textes : `Titles > Text+` — Michroma/Orbitron, tracking +8, couleur #DEBB71.
5. Audio : `Fairlight` → importer `audio/orion_A_audio.wav` ; limiter −1 dBTP.
6. Livraison : MP4 · H.264 · 1080p30 · 20 000 kb/s · AAC 320.

## Premiere Pro — reconstruction manuelle
1. Séquence : 1920×1080, 30 ips, 48 kHz.
2. Plans = PNG 4K sur la timeline → `Échelle à la taille du cadre`, puis keyframes `Échelle/Position`
   (facile de mouvement : clic droit → Interpolation > Accélération douce).
3. `Lumetri` : Vignette 0.4 ; `Élémentaire` : contraste +8, ombres −10.
4. Textes : `Texte` Michroma 40 px, interlettrage 80, doré #DEBB71.
5. Audio : `orion_A_audio.wav` ; Essentiel : Voice → OK ; limiteur −1 dB.
6. Export H.264 1080p30 VBR 2 passes 20 Mbps, AAC 320 kbps.

## After Effects — version « caméra 3D » haut de gamme
1. Importer les captures ; les placer sur des calques 3D espacés en Z (−200/0/+200).
2. Caméra : keyframes Zoom (80→110 %) + position XY (pan) avec ease ; flou de profondeur léger.
3. Particules : `CC Particle World` doré, taille 1, gravité −0.05, opacité 15 %.
4. Ondes vocales : precomp `waveform` fournie ou générer via `Audio Spectrum` (or).
5. Textes : masque de révélation (wipe) sur chaque kicker.
6. Rendu : `File > Export > Add to Render Queue` → QuickTime ProRes 422 → encoder H.264 ensuite.
