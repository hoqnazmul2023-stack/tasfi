# ORION AI — GOLDEN EDITION · Guide de montage & export

Ce guide permet de reproduire exactement la vidéo livrée dans CapCut, DaVinci Resolve,
Premiere Pro ou After Effects, à partir des fichiers du projet.

## 1. Fichiers sources
| Dossier | Contenu |
|---|---|
| `shots/` | Captures 4K (3840×2160) de toutes les pages et états du site |
| `frames/boot2x, type2x, views2x` | Séquences réelles : démarrage, frappe clavier, états de la conversation |
| `frames/panel` | Bascules réelles des appareils du Control Panel |
| `frames/coreviews` | 8 vues officielles d'Orion Core (face → dessous) |
| `audio/vo_wav` | Voix off française (segments s1…s9 + b2, c1-c3, d1-d2) |
| `out/orion_*_audio.wav` | Mixages finus (musique + VO + SFX, ducking automatique) |

## 2. Structure narrative (Version A — 2:14)
1. 0:00 Boot « PROJECT ORION / INITIALISATION DES SYSTÈMES » (ring + frappe)
2. 0:08 Accueil : hero + hover bouton « Créer un compte gratuit »
3. 0:11.5 Écosystème (pan) → cartes Orion IA / Control Panel / Local
4. 0:23.5 Orion IA : écoute → frappe réelle → analyse/exécution → 3 confirmations ✓
5. 0:43 Control Panel : scène + 4 toggles réels
6. 0:59.5 Orion Core : turntable 360° (8 vues) + détails + chips
7. 1:17 Parole→Action : 01 pont · 02 parlez · 03 exécution (trajet lumineux)
8. 1:34 Confidentialité : « Local par défaut » + convergence des données
9. 1:46 Compte / Abonnements / Aide / SAV / Paramètres (panneaux glissants)
10. 1:58 Conclusion : 3 panneaux flottants + commandes simultanées → logo → CTA → fondu

## 3. Caméra virtuelle (règle Ken Burns)
- Jamais de mouvement linéaire : easing smoothstep (accélération + décélération).
- Zooms : 1.02→1.12 (plans larges), 1.9→2.6 (gros plans), 1.22→1.02 (révélations).
- Pans : ≤ 0.1 de largeur d'image par plan, sens cohérent avec la transition suivante.
- Durée des mouvements : 60–125 frames à 30 fps.

## 4. Transitions (18 frames chacune)
- `iris_or` : rectangle arrondi (rayon 46→246 px) qui grandit depuis le centre, liseré doré pulsé,
  fond assombri à 35 % hors de l'iris. Utilisée entre scènes « UI ».
- `dip_noir` : fondu au noir 0.5 s + flash doré 8 % au croisement. Utilisée vers les scènes « produit ».
- `ligne_lumière` : lame verticale dorée (flou 6 px) qui balaie l'écran et révèle le plan suivant
  (intro → accueil uniquement).

## 5. Textes à l'écran
- Kickers : Michroma, 22–26 px (1080p), interlettrage +8 à +12, couleur #DEBB71, centré ou 8 % du haut.
- Chips d'étiquettes : Inter SemiBold 34 px, fond #100D08 (210/255), bordure dorée 1 px.
- Confirmations : Inter Medium 30 px, blanches #F2F1F0 + pastille de validation dorée.
- Apparition : montée de 30 px + fondu 16 frames, easing ease-out cubic.

## 6. Sous-titres
- Importer `orion_soustitres.srt` (déjà calé sur la voix off).
- Style : Inter Medium 40 px, 2 lignes max, fond arrondi noir 43 %, bord bas 96 px,
  mots « Orion / Control Panel / Core / Golden » en doré #EFE3C8.

## 7. Audio
- Utiliser directement `out/orion_A_audio.wav` (ou `..._E_audio.wav` pour la version sans voix).
- Musique : 96 BPM, Ré mineur, synthèse originale (aucun droit tiers) — sections : intro/build/main/
  break/climax/outro ; ducking −72 % sous la voix.
- SFX placés : blips boot (0:00.6, 0:02.3), ticks UI (transitions), chimes (actions validées),
  booms (0:08, 0:59.5, 1:58), risers (0:57.3, 1:56), power-down (2:12.4).
- Mix final : crête −1 dBFS, tanh soft-clip léger.

## 8. Exports recommandés
| Version | Format | Durée | Réglages |
|---|---|---|---|
| A — Présentation | MP4 H.264 1920×1080 | 2:14 | 30 fps, CRF 17 (≈ 20 Mb/s), AAC 320 |
| B — Bande-annonce | MP4 H.264 1920×1080 | 0:45 | 30 fps, CRF 17 |
| C — Pub verticale | MP4 H.264 1080×1920 | 0:30 | 30 fps, CRF 17, textes +30 % |
| D — Teaser vertical | MP4 H.264 1080×1920 | 0:15 | 30 fps, CRF 17 |
| E — Sans voix | MP4 H.264 1920×1080 | 2:14 | identique A, audio musique+SFX uniquement |

- Aucune bordure noire : toutes les sources sont recadrées avec la même ratio que la sortie.
- 4K : refaire le rendu avec les sources 3840×2160 (mêmes proportions, CRF 18).

## 9. Checklist qualité (à rejouer avant export)
- [ ] Tous les textes français vérifiés (aucune faute).
- [ ] Interfaces nettes : jamais upscale au-delà de la taille source.
- [ ] Voix intelligible : musique duckée, SFX < −12 dB sous la voix.
- [ ] Aucune donnée personnelle (fictif uniquement).
- [ ] Aucun filigrane tiers.
- [ ] CTA visible ≥ 2 s.
- [ ] Recadrages verticaux recomposés (pas de simple crop du 16:9).
