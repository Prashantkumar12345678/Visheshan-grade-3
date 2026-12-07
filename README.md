# HI03H05_L02_S03 · विशेषता बताने वाले शब्द (SwiftPAL FLN game)

Built in the **बिन्दु और चंद्र बिन्दु** (HI03H11_L01_S01) structure: same engine, blue tutorial frame,
sky for guided / practice, three phase gates, lip-synced celebration. The content is unchanged from the SME-reviewed
moti build (kept in `_backup/old_moti_build/`).

```
HI03H05_L02_S03/      the game - the only folder that is deployed (vercel.json outputDirectory)
  index.html          page + engine + lesson data (card JSON inlined) - ONE html
  card.json           the same lesson data
  assets/Images       pictures (WebP)          assets/Audio   voice + sounds
  assets/UI           Swiftee, buttons, celebration
  Swiftee_Pahadi_Daak/  the jeep game (its own index.html + assets/Audio, assets/Art, and assets/Title), played inside MG1
_tools/   _masters/   _backup/          dev-side only (not deployed)
VO_Manifest_HI03H05_L02_S03.xlsx        every spoken line, its clip id, duration, placeholder or recorded
VO_Prompts_HI03H05_L02_S03.xlsx (+.md)  every spoken line with its voice prompt (lesson + jeep game) + SFX & music
Asset_Prompts_HI03H05_L02_S03.xlsx (+.md)  images + GIFs only: every picture, GIF animation, jeep-game art and UI, with its prompt
```

## Flow (15 screens)
| Phase | Screens |
|---|---|
| landing | 4 picture tiles: लाल · बड़ा · मीठा · सुंदर (no balloons) |
| «चलिए, शुरू करें!» | T1 हाथी · T1B आम · T1C सेब · T1D फूल + rule (VISH_LIST) · T2 · T3 (WORD_HUNT demo, arrow to the noun) |
| «चलिए, साथ में करें!» | G1 · G2 (WORD_CARDS: three cards, word on top, picture below) · G3 (WORD_HUNT) · G4 (ADJ_MATCH) |
| «अब आपकी बारी!» | P1 story (WORD_HUNT) · P2 · P3 (SENTENCE_COMPLETE) · MG1 jeep game (full screen) · CEL |

## Commands
- **Run:** `cd HI03H05_L02_S03 && python3 -m http.server 8768`, open http://127.0.0.1:8768/ (`?slide=N` jumps to a screen). Open over http, not by double-clicking.
- **Change content / any spoken line:** edit `_tools/content_HI03H05_L02_S03.json`, then run `_tools/rebuild.sh`.
- **Engine:** `_tools/engine/` = the बिन्दु engine. This lesson's own screens are `vish_modules.js` + `vish_styles.css`
  (injected by `inject_train.py`).
- **Recording VO:** copy the studio file to `HI03H05_L02_S03/assets/Audio/<clip id>.ogg`, delete that id from
  `_tools/_placeholder_vo.txt`, run `_tools/rebuild.sh`, then `python3 _tools/make_vo_manifest.py` for a fresh manifest.
  Line list: `_masters/docs/VO_RECORDING_LIST.md`. The jeep game's own lines: `_tools/game/_vo_script.json`.
- **New art:** `Asset_Prompts_HI03H05_L02_S03.xlsx` (same as `.md`, project root) - every picture, animation (GIF / sprite
  sheet), jeep-game (hill-climb style) art and UI, one by one with its prompt. Voice, SFX and music prompts: `VO_Prompts_HI03H05_L02_S03.xlsx`.
  Both are regenerated with `python3 _tools/make_asset_prompts.py`. Drop a file in under the same name and rebuild.

## Status
- **VO:** studio recordings (2026-12-07) for all 117 lines the lesson plays, plus the 3 phase-gate lines. The source MP3s are in `_masters/voiceovers_studio_20261207/`, converted to the engine's 24 kHz mono WAV-in-`.ogg`. 19 clips stay placeholders on purpose: no screen plays them any more (sheet «Not played» in `VO_Manifest_HI03H05_L02_S03.xlsx`). The jeep game keeps its own 28 lines.
- **Art:** `obj_suraj.webp` is used on P2. The jeep game loads its layered Himalayan valley, rock cave, and road textures from `Swiftee_Pahadi_Daak/assets/Art/`. The folder keeps the PNG artwork alongside the smaller WebP files used during play.
- **Tutorial animations:** T1–T1D use one-shot animated WebP versions of the elephant walk, mango leaf, apple leaf, and sunflower bloom. The GIFs and PNG sprite sheets are in `_masters/images/t1_animations/`. The lesson shows the existing stills when reduced motion is enabled.
- **T2–P3 images:** The six sentence scenes and 16 option illustrations in `assets/Images` use 16:9 WebP. Scenes are 1600×900 and the transparent option illustrations are 1024×576.
- **Jeep title screen:** `Swiftee_Pahadi_Daak/assets/Title/` contains the cover landscape, parked jeep, and the waving Swiftee and fluttering mail flag in GIF and WebP. The PNG artwork and animation sheets are in `_masters/images/title_screen/`.
- **Jeep gameplay:** The course has steep climbs, braking descents, a drivable cave interior with a working headlight, and three level delivery stops. The camera follows changes in elevation and the wheels follow the road while the chassis responds to pedals and bumps. Roadblock questions appear above the scene with choices on the right.
- **Removed:** the बिन्दु lesson's balloons, backdrop (`bg_sky`, `bg_hills`), title and train art - the lesson has no balloons now.
- **Art still to come** (prompts in `Asset_Prompts_HI03H05_L02_S03.xlsx`): this lesson's own `bg_sky` (until then the screens are
  plain light blue), the landing illustrations, and the remaining lesson and jeep animations.
- Old docs (SME changes, status) are in `_masters/docs/`.
