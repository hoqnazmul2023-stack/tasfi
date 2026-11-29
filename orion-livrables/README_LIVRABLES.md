# ORION AI — GOLDEN EDITION · Livrables vidéo

Production réalisée intégralement à partir du site HTML fourni : toutes les interfaces
montées dans les vidéos sont des captures réelles du site (rendu headless haute
résolution), recomposées avec caméra virtuelle, animations et habillage sonore.
Identité visuelle respectée : fond noir profond (#0a0805), or (rgb 222,187,113),
typographies Michroma / Inter / JetBrains Mono.

## 1. Vidéos finales (MP4 · H.264 · 30 fps · audio AAC 320 kbps)

| Fichier | Version | Format | Durée | Voix off | Sous-titres |
|---|---|---|---|---|---|
| `ORION_A_PRESENTATION_2MIN.mp4` | A — Présentation principale | 16:9 · 1920×1080 | 2:14 | ✔ (Henri, TTS) | ✔ incrustés |
| `ORION_B_TRAILER_45S.mp4` | B — Bande-annonce | 16:9 · 1920×1080 | 0:45 | ✔ (Henri, TTS) | ✘ (textes à l'écran) |
| `ORION_C_PUB_VERTICAL_30S.mp4` | C — Publicité verticale | 9:16 · 1080×1920 | 0:30 | ✔ (Henri, TTS) | ✘ (textes à l'écran) |
| `ORION_D_TEASER_15S.mp4` | D — Teaser court | 9:16 · 1080×1920 | 0:15 | ✔ (Henri, TTS) | ✘ (textes à l'écran) |
| `ORION_E_SANS_VOIX_2MIN.mp4` | E — Version sans voix | 16:9 · 1920×1080 | 2:14 | ✘ | ✘ |

Sous-titres incrustés sur la version A (17 cues, synchronisés au SRT). Les versions
B/C/D communiquent par textes à l'écran propres à chaque format ; le SRT fourni
correspond à la version A.

## 2. Sous-titres

- `orion_soustitres.srt` — 17 cues, synchronisés sur la version A (réutilisables en B).

## 3. Visuels d'accroche

- `orion_miniature_16x9.png` — miniature YouTube 1280×720.
- `orion_couverture_9x16.png` — couverture verticale 1080×1920.

## 4. Documents de production

- `script_voix_off.md` — script final de la voix off, timings scène par scène.
- `storyboard.md` — storyboard complet (9 scènes, plans, mouvements caméra, transitions).
- `prompts_video.md` — prompts vidéo plan par plan (HeyGen / Runway / Kling / etc.).
- `guide_montage.md` — instructions exactes CapCut / DaVinci Resolve / Premiere / AE
  (rythme, SFX, ducking, réglages d'export).

## 5. Notes de production

- **Voix off** : voix masculine française `fr-FR-HenriNeural` (synthèse TTS, débit
  réduit −10 %, pitch −3 Hz ≈ 130 mots/min). Rendue localement — aucun envoi du
  script vers un service tiers de doublage.
- **Musique & sound design** : 100 % synthèse originale (96 BPM, ré mineur, nappes +
  sous-basse + arpège + percussion), ducking automatique sous la voix (−72 %).
  Aucune musique tierce : aucun droit à gérer.
- **SFX** : clics d'interface, impacts graves discrets, risers de transition,
  son d'initialisation / extinction.
- **Fidélité au site** : assets capturés via Chromium headless sur le fichier HTML
  réel (jusqu'à 3840×2160), y compris séquences d'animation du site (frappe de texte,
  états de conversation, toggles du Control Panel, 8 vues officielles d'Orion Core).
- Limites connues : rendu en 1080p (pas 4K) ; le viewer 3D du site ne tournant pas en
  headless, la rotation d'Orion Core est un enchaînement de fondus entre les 8 vues
  officielles ; le SRT est fourni pour la version A.

## 6. Export

Paramètres : MP4 · H.264 (CRF 17) · yuv420p · 30 fps · AAC 320 kbps · sans bordure noire.
Pour un export 4K, relancer le pipeline avec les captures device_scale_factor=2 en
sortie 3840×2160 (fichiers projets disponibles sur demande).
