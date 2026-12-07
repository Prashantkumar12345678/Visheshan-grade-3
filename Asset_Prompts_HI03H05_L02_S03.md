# Image + GIF prompts — HI03H05_L02_S03 · विशेषता बताने वाले शब्द (बिन्दु और चंद्र बिन्दु structure)

1. Har row ek file hai. 'PROMPT' column poora copy karke image tool (Gemini / ChatGPT / Midjourney) mein daalein.
2. Jahan likha hai 'the SAME … (attach it)', wahan us picture ko reference image ki tarah saath mein attach karein — taaki character same rahe.
3. Swiftee wali rows mein HI03H05_L02_S03/assets/UI/start_mascot.webp attach karein.
4. Bani hui file ka naam BILKUL wahi rakhein jo 'File name' mein hai, aur 'Folder' wale folder mein daalein.
5. Phir _tools/rebuild.sh chalayein — build PNG ko WebP bana deta hai aur lesson mein laga deta hai.
6. Kit ka niyam: koi bhi cut-out mein PINK rang nahi. Picture par koi akshar / likhawat nahi.
7. Sprite sheet = ek hi line mein frames, har frame 512x512, safed background. GIF chahiye to isi sheet se ban jayega.
8. Jeep game (Swiftee_Pahadi_Daak) abhi code se bani shapes se chalta hai; 'Jeep Game' sheets ki art aane ke baad
   game ko in sprites par chalaya jayega (parallax pahad, ghoomte pahiye, Swiftee driver) — hill-climb jaisa look.
9. Pehle yeh banayein (sabse zaroori): bg_sky (lesson ka background — abhi koi nahi hai), landing ke 4 tiles, phir baaki lesson pictures.
   बिन्दु lesson ke gubbare, background, title aur train art hata diye gaye hain — lesson mein ab koi gubbara nahi hai.
   Jeep game ke bg_* layers, jeep, pahiya, Swiftee driver, parcel aur obj_suraj aa chuke hain (lag gaye hain).
10. Awaaz (VO + SFX + music) ke prompts alag file mein hain: VO_Prompts_HI03H05_L02_S03.xlsx

Ginti: 8 background + landing · 26 lesson pictures · 13 lesson GIF/animations · 20 game art · 12 game GIF/animations · 10 game UI


## Background + Landing

Lesson ka apna background aur landing — बिन्दु wale background, gubbare, title aur train art hata diye gaye hain.

### 1. `bg_sky.png` — Lesson ka apna background (pahadi gaon) — बिन्दु wala hata diya
- **Kahan:** Guided + practice screens (G1-G4, P1-P3) — pichhe ka background  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1920x1080  ·  **Background:** Full
- **Note:** SABSE ZAROORI. Is file ke bina guided/practice screens par saada halka-neela page dikhta hai. Engine ise in sab screens ke pichhe lagata hai — naam bilkul 'bg_sky' hi rakhein.

```
A wide, calm, sunny Himalayan hill-village backdrop for a children's learning game, side view, the SAME world as the lesson's jeep game: a clear soft light-blue sky filling the top three quarters, two or three fluffy white clouds only near the top-left and top-right corners, a gentle warm sun glow in the top-right corner, far snow-capped mountains very faint on the horizon; along the bottom 18%: soft rolling green meadow hills with a few deodar pine trees, small yellow and orange wildflowers, a winding light-brown dirt path, and one or two tiny colourful hill houses at the far left and far right edges. The whole CENTRE of the picture must be plain, calm sky with nothing in it - white cards, pictures and words are placed on top. Style: bright, friendly flat 2D cartoon background for a children's learning app (age 6-8), clean soft outlines, gentle gradients, warm saturated colours, calm and uncluttered. No pink. No text, no letters, no numbers, no watermark, no logo, no characters. Wide 16:9, 1920x1080, fills the frame edge to edge.
```

### 2. `bg_cover.png` — Landing ka background
- **Kahan:** Landing (pehli screen) — title ke pichhe  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1920x1080  ·  **Background:** Full
- **Note:** Optional — abhi landing par bhi bg_sky hi lagta hai; yeh aaya to landing ka alag look ho jayega (code jodna padega).

```
A cheerful title-screen backdrop: a bright morning Himalayan valley seen from a hill top - big soft blue sky with a few clouds, a gentle sunburst glow at the top centre, colourful prayer-flag bunting strung across the very top edge, green terraced hills and pine trees along the bottom quarter, a tiny yellow jeep on a far winding road (small, at the bottom right). The middle 60% of the picture stays plain and soft (the title, four picture tiles and the play button sit there). Style: bright, friendly flat 2D cartoon background for a children's learning app (age 6-8), clean soft outlines, gentle gradients, warm saturated colours, calm and uncluttered. No pink. No text, no letters, no numbers, no watermark, no logo, no characters. Wide 16:9, 1920x1080.
```

### 3. `obj_ld_laal.png` — लाल — tile picture
- **Kahan:** Landing tile 1  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Abhi mockup se kaata hua chhota sa cut-out hai.

```
One shiny bright RED apple with a green leaf, so clearly red that the colour is the first thing you notice. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, large, whole subject inside the frame with a small margin, on a plain flat pure white background (#FFFFFF), no shadow on the ground. Square 1:1, 1024x1024. It is shown as a landing-screen tile with its describing word written under it, so the picture alone must SHOW that word.
```

### 4. `obj_ld_bada.png` — बड़ा — tile picture
- **Kahan:** Landing tile 2  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white

```
One HUGE grey elephant standing next to a tiny mouse at its feet, so the elephant looks very BIG by comparison. Ears inside light tan, not pink. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, large, whole subject inside the frame with a small margin, on a plain flat pure white background (#FFFFFF), no shadow on the ground. Square 1:1, 1024x1024. It is shown as a landing-screen tile with its describing word written under it, so the picture alone must SHOW that word.
```

### 5. `obj_ld_meetha.png` — मीठा — tile picture
- **Kahan:** Landing tile 3  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white

```
A small clay pot of golden honey with a wooden honey dipper dripping a thick drop of honey, and one round Indian sweet (laddoo) beside it - clearly SWEET. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, large, whole subject inside the frame with a small margin, on a plain flat pure white background (#FFFFFF), no shadow on the ground. Square 1:1, 1024x1024. It is shown as a landing-screen tile with its describing word written under it, so the picture alone must SHOW that word.
```

### 6. `obj_ld_sundar.png` — सुंदर — tile picture
- **Kahan:** Landing tile 4  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Pink nahi — laal.

```
One beautiful fully-bloomed RED hibiscus flower with green leaves and a few sparkles around it, looking lovely and BEAUTIFUL. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, large, whole subject inside the frame with a small margin, on a plain flat pure white background (#FFFFFF), no shadow on the ground. Square 1:1, 1024x1024. It is shown as a landing-screen tile with its describing word written under it, so the picture alone must SHOW that word.
```

### 7. `startnew_bg.webp` — Neela sunburst background (Swiftee kit)
- **Kahan:** Shuruaati loading / start screen  ·  **Folder:** `HI03H05_L02_S03/assets/UI/`
- **Size:** 1942x809  ·  **Background:** Full
- **Note:** OPTIONAL — Swiftee kit (sab lessons mein same).

```
A soft sky-blue sunburst background: light rays spreading from a bright glow at the bottom centre, a few tiny white stars and sparkles near the edges, a gentle light-blue curved horizon at the bottom. Style: bright, friendly flat 2D cartoon background for a children's learning app (age 6-8), clean soft outlines, gentle gradients, warm saturated colours, calm and uncluttered. No pink. No text, no letters, no numbers, no watermark, no logo, no characters. Wide 2.4:1, 1942x809.
```

### 8. `end_screen.webp` — Peela sunburst background (Swiftee kit)
- **Kahan:** CEL (celebration)  ·  **Folder:** `HI03H05_L02_S03/assets/UI/`
- **Size:** 1942x809  ·  **Background:** Full
- **Note:** OPTIONAL — Swiftee kit.

```
A warm golden-yellow sunburst celebration background: bright light rays from a glow at the bottom centre, a few small white stars, sparkles and soft confetti dots near the edges. Style: bright, friendly flat 2D cartoon background for a children's learning app (age 6-8), clean soft outlines, gentle gradients, warm saturated colours, calm and uncluttered. No pink. No text, no letters, no numbers, no watermark, no logo, no characters. Wide 2.4:1, 1942x809.
```


## Lesson Images

Lesson ki har picture — 1024x1024, abhi wali low-quality cut-outs ki jagah.

### 1. `obj_t1_haathi.png` — हाथी — बड़ा, भारी, भूरा, ताकतवर
- **Kahan:** T1 (विशेषता बताने वाले शब्द)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Abhi mockup se kaata hua (~480 px). Chaaron shabd (बड़ा, भारी, भूरा, ताकतवर) picture mein dikhne chahiye.

```
One BIG, heavy, strong grey-brown Indian elephant standing side-on and turned a little towards the viewer, thick sturdy legs, long trunk curled up happily, large ears, small white tusks, a calm friendly smile. It must clearly look big, heavy, brown-grey and strong (the four words on this screen). Ears inside are light tan, not pink. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 2. `obj_t1_aam.png` — आम — पीला, मीठा, रसीला, पका
- **Kahan:** T1B  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** पीला + पका + रसीला dikhna chahiye; hara kaccha aam nahi.

```
One ripe, juicy golden-yellow Indian mango with a soft orange blush, a short stem and one green leaf, a shiny highlight showing it is ripe and full of juice, and one small drop of juice on its skin. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 3. `obj_t1_seb.png` — सेब — लाल, गोल, मीठा, रसीला
- **Kahan:** T1C  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Laal aur bilkul gol.

```
One perfectly round, bright red apple with a short brown stem and one green leaf, a big shiny highlight, fresh and juicy. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 4. `obj_t1_phool.png` — फूल — पीला, सुंदर, खिला, ताज़ा
- **Kahan:** T1D  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** खिला (poora khula) aur ताज़ा dikhe.

```
One beautiful fully-open bright yellow sunflower on a green stem with two leaves, petals wide open, a fresh dewdrop on one petal, looking fresh and newly bloomed. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 5. `scn_meena_gubbara.png` — मीना के पास लाल गुब्बारा है।
- **Kahan:** T2  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Full scene
- **Note:** Gubbara sirf LAAL ho (koi aur rang ka gubbara nahi).

```
A happy Indian girl, Meena (about 7, two plaits, yellow frock), standing in a sunny green park holding the string of ONE bright RED balloon floating above her. The red balloon is the most eye-catching thing in the picture. Soft blue sky, a few trees far behind. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole square picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out, main subject large and in the centre. Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Square 1:1, 1024x1024.
```

### 6. `scn_ped_aam.png` — बड़े पेड़ पर मीठे आम लगे हैं।
- **Kahan:** T3  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Full scene

```
One very BIG leafy mango tree with a thick trunk standing in an Indian village field, its branches full of ripe golden-yellow mangoes hanging in bunches. The tree fills most of the picture so it clearly looks big. Light blue sky, green grass. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole square picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out, main subject large and in the centre. Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Square 1:1, 1024x1024.
```

### 7. `scn_gaay_ghaas.png` — काली गाय हरी घास खाती है।
- **Kahan:** G3  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Full scene
- **Note:** Gaay KAALI honi chahiye (abhi wali mein safed dhabbe bahut hain).

```
One BLACK cow (completely black body, maybe a small white patch on the forehead only) bending down and eating bright GREEN grass in a sunny Indian meadow, a little bell on its neck, a few grass blades in its mouth. The black cow and the green grass are the two clearest things in the picture. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole square picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out, main subject large and in the centre. Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Square 1:1, 1024x1024.
```

### 8. `scn_sonu_kutta.png` — सोनू का भूरा कुत्ता छोटा है। कुत्ते की पूँछ लंबी है।
- **Kahan:** P1 (कहानी)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Full scene
- **Note:** Teeno: भूरा, छोटा, लंबी पूँछ saaf dikhein.

```
An Indian boy, Sonu (about 8, short black hair, orange t-shirt, blue shorts), standing in front of his small village house and smiling at his SMALL BROWN puppy-sized dog beside him. The dog is clearly small and brown, and its tail is noticeably LONG and wagging. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole square picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out, main subject large and in the centre. Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Square 1:1, 1024x1024.
```

### 9. `scn_kaale_badal.png` — आसमान में काले बादल हैं।
- **Kahan:** P2  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Full scene

```
An Indian village with two small houses with red-tiled roofs under a sky full of big dark BLACK rain clouds, light rain starting to fall, green fields. The black clouds take up the top half of the picture. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole square picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out, main subject large and in the centre. Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Square 1:1, 1024x1024.
```

### 10. `scn_hara_tota.png` — पेड़ पर हरा तोता बैठा है।
- **Kahan:** P3  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Full scene

```
One bright GREEN Indian parrot with a red curved beak and a thin dark ring on its neck, sitting on a branch of a tree with green leaves, soft light-blue sky behind. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole square picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out, main subject large and in the centre. Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Square 1:1, 1024x1024.
```

### 11. `obj_phool.png` — फूल (संज्ञा — गलत विकल्प)
- **Kahan:** G1 card (word upar, picture neeche)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Card mein shabd ke neeche bada dikhta hai — saaf, mota outline.

```
One simple bright RED-ORANGE flower (like a hibiscus) with green leaves on a short stem. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 12. `obj_peela.png` — पीला (विशेषण — सही उत्तर)
- **Kahan:** G1 card (word upar, picture neeche)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Sirf PEELA RANG dikhe, koi cheez nahi (warna bachcha use naam samjhega).

```
A single thick, glossy stroke of bright YELLOW paint, like a big brush swoosh, with a small yellow paint drop - showing only the colour yellow, no object. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 13. `obj_daudna.png` — दौड़ना (क्रिया — गलत विकल्प)
- **Kahan:** G1 card (word upar, picture neeche)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white

```
An Indian boy (about 7) RUNNING fast to the right in a sports pose, one leg forward, arms swinging, small speed lines behind him. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 14. `obj_kitab.png` — किताब (संज्ञा — गलत विकल्प)
- **Kahan:** G2 card (word upar, picture neeche)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Cover par koi likhawat nahi.

```
One closed blue school book with a plain cover, standing slightly tilted. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 15. `obj_likhna.png` — लिखना (क्रिया — गलत विकल्प)
- **Kahan:** G2 card (word upar, picture neeche)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Notebook par asli akshar nahi — sirf lehrati lines.

```
An Indian boy (about 7) sitting at a small wooden desk WRITING in a notebook with a pencil, concentrating, seen from the side. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 16. `obj_khatta_nimbu.png` — खट्टा (विशेषण — सही उत्तर)
- **Kahan:** G2 card (word upar, picture neeche)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** खट्टा = nimbu. Sour lagna chahiye.

```
One bright yellow-green lemon cut in half showing its juicy inside, with a little splash of juice, so it clearly looks SOUR. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 17. `obj_chooha.png` — चूहा — छोटा
- **Kahan:** G4 (मिलान)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white

```
One tiny cute grey mouse sitting, long thin tail, round ears (inside light tan, NOT pink), small whiskers. It should look very SMALL. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 18. `obj_gend.png` — गेंद — गोल
- **Kahan:** G4 (मिलान)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white

```
One perfectly ROUND colourful ball with red, yellow, blue and green segments, shiny highlight. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 19. `obj_haathi.png` — हाथी — बड़ा
- **Kahan:** G4 (मिलान)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** T1 wale haathi jaisa hi style.

```
One huge grey Indian elephant standing side-on, trunk raised happily. It should look very BIG and heavy. Ears inside light tan, not pink. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 20. `obj_chaay.png` — चाय — गरम
- **Kahan:** G4 (मिलान)  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Bhaap saaf dikhe.

```
One Indian cup of hot chai (light brown milky tea) in a white cup on a saucer, with clear curly steam rising from it so it looks HOT. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 21. `obj_suraj.png` — सूरज (संज्ञा — गलत विकल्प)
- **Kahan:** P2 option  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. ⚠ Abhi koi picture nahi hai — emoji ☀️ dikh raha hai. Pehle yahi banayein.

```
One bright smiling yellow-orange cartoon sun with short rays all around. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 22. `obj_kaala.png` — काले (विशेषण — सही उत्तर)
- **Kahan:** P2 option  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Sirf KAALA RANG, koi cheez nahi.

```
A single glossy round blob of pure BLACK paint, like a thick paint splash - showing only the colour black, no object. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 23. `obj_udna.png` — उड़ना (क्रिया — गलत विकल्प)
- **Kahan:** P2 option  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white

```
One white bird FLYING with both wings spread wide, seen from the side, small motion lines. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 24. `obj_khidki.png` — खिड़की (संज्ञा — गलत विकल्प)
- **Kahan:** P3 option  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Abhi computer se bana stand-in hai.

```
One wooden Indian house window with two blue shutters, brown frame, small round knobs, closed. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 25. `obj_padhna.png` — पढ़ना (क्रिया — गलत विकल्प)
- **Kahan:** P3 option  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Abhi computer se bana stand-in hai.

```
An Indian girl (about 7) sitting cross-legged READING an open picture book, happy and focused. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```

### 26. `obj_hara.png` — हरा (विशेषण — सही उत्तर)
- **Kahan:** P3 option  ·  **Folder:** `HI03H05_L02_S03/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Sirf HARA RANG. Abhi stand-in hai.

```
A single glossy round blob of bright GREEN paint, like a thick paint splash - showing only the colour green, no object. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: ONE subject only, centred, whole subject inside the frame with a wide empty margin on all sides, on a plain flat pure white background (#FFFFFF) with nothing else behind it, no shadow on the ground. Square 1:1, 1024x1024.
```


## Lesson GIF Animations

Sprite sheets (ek row mein frames) — build inhe chalti animation banata hai; GIF bhi bana sakte hain.

### 1. `t1_haathi_sheet.png` — हाथी: सूँड़ हिलाना + कान फड़फड़ाना (loop)
- **Kahan:** T1  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 3072x512 (6 frames)  ·  **Background:** Plain white
- **Note:** GIF/WebP loop, ~8 fps. Har 'हाथी' line bolte waqt chal sakta hai.

```
The SAME big grey-brown elephant as obj_t1_haathi (attach it). An idle loop: the trunk swings gently up and down and the big ears flap slowly, a happy blink in frame 4. Body and feet stay exactly in place. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 6 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 3072x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 2. `t1_aam_sheet.png` — आम: चमक + रस की बूँद (loop)
- **Kahan:** T1B  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white

```
The SAME ripe yellow mango as obj_t1_aam (attach it). A sparkle of light slides across its shiny skin and a drop of juice slowly rolls down. The mango does not move. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 3. `t1_seb_sheet.png` — सेब: हल्का उछलना + चमक (loop)
- **Kahan:** T1C  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white

```
The SAME round red apple as obj_t1_seb (attach it). A soft bounce: squash a little, rise, settle, with a twinkle on its highlight. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 4. `t1_phool_sheet.png` — फूल: खिलना + हवा में झूमना
- **Kahan:** T1D  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 3072x512 (6 frames)  ·  **Background:** Plain white
- **Note:** 'खिला' shabd ke saath khilta hua dikhe.

```
The SAME yellow sunflower as obj_t1_phool (attach it). Frames 1-3: the flower opens from a bud to fully open (खिला); frames 4-6: it sways gently in the breeze. Stem base stays fixed. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 6 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 3072x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 5. `scn_meena_gubbara_sheet.png` — लाल गुब्बारा हवा में डोलता
- **Kahan:** T2  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white
- **Note:** Scene ke upar overlay; ya poora scene loop.

```
Only the red balloon on its string (same as in scn_meena_gubbara) bobbing gently up and down and tilting left-right in the wind. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 6. `scn_gaay_sheet.png` — काली गाय घास चबाती
- **Kahan:** G3  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white

```
The SAME black cow as scn_gaay_ghaas, head down at the grass: jaw chewing, ears and tail twitching. Body stays in place. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 7. `scn_kutta_sheet.png` — भूरा कुत्ता लंबी पूँछ हिलाता
- **Kahan:** P1  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white
- **Note:** 'लंबी पूँछ' par dhyan khinche.

```
The SAME small brown dog as scn_sonu_kutta, sitting, wagging its LONG tail left and right, tongue out, happy. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 8. `scn_baadal_sheet.png` — काले बादल + बारिश
- **Kahan:** P2  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white

```
Big dark black rain clouds drifting slightly with rain drops falling below them in a loop. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 9. `scn_tota_sheet.png` — हरा तोता पलक + सिर घुमाना
- **Kahan:** P3  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white

```
The SAME green parrot as scn_hara_tota on its branch: blinks, tilts its head, ruffles its feathers. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 10. `obj_daudna_sheet.png` — दौड़ना: लड़के की दौड़ (run cycle)
- **Kahan:** G1  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 3072x512 (6 frames)  ·  **Background:** Plain white
- **Note:** Kriya (action) ko chalta hua dikhana — bachche ko samajh aaye ki yeh 'kaam' hai.

```
The SAME running boy as obj_daudna: a smooth 6-frame run cycle to the right, running in place. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 6 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 3072x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 11. `obj_likhna_sheet.png` — लिखना: पेंसिल चलना
- **Kahan:** G2  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white

```
The SAME boy at his desk as obj_likhna: his hand moves the pencil across the notebook, small wavy lines appear. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 12. `obj_udna_sheet.png` — उड़ना: पक्षी पंख फड़फड़ाता
- **Kahan:** P2  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white

```
The SAME white bird as obj_udna: a wing-flap flying cycle, flying in place to the right. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 13. `swiftee_link_point.gif` — Swiftee जोड़ने वाली रेखा की ओर इशारा
- **Kahan:** T2, T3  ·  **Folder:** `HI03H05_L02_S03/assets/Anim/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white
- **Note:** Optional. Teer (arrow) banne ke waqt.

```
Swiftee, the app's mascot: a cute white baby eagle with big round blue eyes, a small orange beak, a bright yellow hooded jacket with a small smiley badge on the chest, a brown satchel bag across the body and short blue shorts (use the attached Swiftee picture as the reference and keep him exactly the same). Standing and pointing with one wing to the right, then nodding happily, as if showing 'this word goes with that word'. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```


## Jeep Game Art

Hill-climb style jeep game ki saari art — abhi game mein sab code se bani simple shapes hain.

### 1. `bg_sky.png` — आसमान (सबसे पीछे)
- **Kahan:** Game — background layer 0  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x1024  ·  **Background:** Full
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Sabse peeche, sabse dheere chalega (parallax 0.1).

```
A bright morning Himalayan sky: soft blue gradient from deep at the top to pale near the horizon, a few big fluffy white clouds, a warm sun glow at the top right. Nothing else. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Fills the whole frame edge to edge. Wide 2:1.
```

### 2. `bg_mountains_far.png` — दूर के बर्फ़ीले पहाड़
- **Kahan:** Game — layer 1  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 4096x1024  ·  **Background:** White above the line
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Parallax 0.25.

```
A long range of far-away snow-capped Himalayan mountains in soft blue-violet tones with light haze, gentle peaks of different heights. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Seamless horizontally TILEABLE layer (the left edge continues exactly into the right edge), transparent-ready: everything above the hill line is plain flat pure white (#FFFFFF) so it can be cut out. Wide 4:1.
```

### 3. `bg_hills_mid.png` — बीच के हरे पहाड़ + देवदार
- **Kahan:** Game — layer 2  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 4096x1024  ·  **Background:** White above the line
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Parallax 0.5.

```
Rolling green hills with dark-green pine (deodar) trees, tiny terraced fields and a few far-away small white hill houses. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Seamless horizontally TILEABLE layer (the left edge continues exactly into the right edge), transparent-ready: everything above the hill line is plain flat pure white (#FFFFFF) so it can be cut out. Wide 4:1.
```

### 4. `bg_hills_near.png` — पास की घास, झाड़ियाँ, फूल
- **Kahan:** Game — layer 3  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 4096x1024  ·  **Background:** White above the line
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Parallax 0.75 — road ke theek peeche.

```
Near hill slopes with bright grass, bushes, yellow and orange wildflowers and small rocks. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Seamless horizontally TILEABLE layer (the left edge continues exactly into the right edge), transparent-ready: everything above the hill line is plain flat pure white (#FFFFFF) so it can be cut out. Wide 4:1.
```

### 5. `ground_tile.png` — पहाड़ी कच्ची सड़क (tile)
- **Kahan:** Game — the road  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 1024x512  ·  **Background:** Transparent-ready
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Hill-climb jaisa: upar ghaas ki patti, neeche mitti. Ise sadak ke curve par khincha jayega.

```
A cross-section strip of a hill dirt road for a side-scrolling game: a grassy green top edge with little tufts, under it packed brown earth with small pebbles and roots, darker deeper down. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Seamless horizontally TILEABLE texture, 2:1. The game bends it along the hill curve.
```

### 6. `mud_pit.png` — गंदा कीचड़ का गड्ढा
- **Kahan:** Game — रुकावट 1 (कीचड़)  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 1024x512  ·  **Background:** Plain white
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Question: «कीचड़ ___ है।» → गंदा.

```
A wide, deep puddle of thick dark-brown sticky MUD sunk into the road, with bubbles, splashes and dirty water patches. It must look clearly dirty (गंदा). Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow.
```

### 7. `goat_white.png` — सफ़ेद बकरी
- **Kahan:** Game — रुकावट 2 (बकरियाँ)  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. 8 bakriyon ka jhund isi se banega (alag size/mirror).

```
One cute fluffy pure WHITE mountain goat with small curved horns, a little beard, grey hooves, standing side-on, friendly face. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow.
```

### 8. `cave_front.png` — गुफा का मुँह (आगे वाली परत)
- **Kahan:** Game — रुकावट 3 (गुफा)  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x1024  ·  **Background:** Plain white
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Gufa ka andar wala hissa code se andhera hota hai.

```
The entrance arch of a big rocky mountain tunnel/cave on a hill road, grey-brown rocks with moss, very dark inside. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow. Wide 2:1. The jeep drives INTO it, so the inside is a solid dark area.
```

### 9. `cave_inside_tile.png` — गुफा की अंदर की दीवार (tile)
- **Kahan:** Game — गुफा के अंदर  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x1024  ·  **Background:** Full
- **Note:** Question: «यहाँ पर सब ___ दिख रहा है।» → काला.

```
The inside of a dark rock cave seen from the side: rough black-blue rock walls and ceiling, a few glittering stones. Everything should look BLACK (काला) until a headlight beam lights it. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Seamless horizontally TILEABLE, 2:1.
```

### 10. `headlight_beam.png` — जीप की हेडलाइट की रोशनी
- **Kahan:** Game — गुफा  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 1024x512  ·  **Background:** Black background
- **Note:** Light on hone par.

```
A soft cone of warm yellow-white headlight light spreading to the right, bright near the left point and fading out to the right, on a plain pure BLACK background (it will be blended with 'screen' mode). Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. 
```

### 11. `tree_fallen.png` — सड़क पर गिरा बड़ा पेड़
- **Kahan:** Game — रुकावट 4 (पेड़)  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x1024  ·  **Background:** Plain white
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Question: «गाड़ी के आगे ___ पेड़ गिरा है।» → बड़ा.

```
One BIG fallen deodar/oak tree lying across the road: thick brown trunk with bark texture, broken roots on one end, leafy green branches on the other. It must look very big compared to a jeep. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow. Wide 2:1, lying horizontally.
```

### 12. `house_1.png` — पहाड़ी घर (नीला)
- **Kahan:** Game — घर 1  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Parcel darwaze par rakha jata hai.

```
A cosy Himalayan village house: stone base, blue-painted wooden walls, slanted grey slate roof, a wooden door with a small step, a window box with flowers. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow.
```

### 13. `house_2.png` — पहाड़ी घर (पीला)
- **Kahan:** Game — घर 2  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 1024x1024  ·  **Background:** Plain white

```
A cosy Himalayan village house in yellow with a red tin roof, wooden balcony and a door with a step. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow.
```

### 14. `house_3.png` — पहाड़ी घर (हरा)
- **Kahan:** Game — घर 3  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 1024x1024  ·  **Background:** Plain white

```
A cosy Himalayan village house in light green with a brown wooden roof, chimney with a little smoke, and a door with a step. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow.
```

### 15. `jeep_body.png` — Swiftee की जीप (बिना पहियों के)
- **Kahan:** Game — गाड़ी  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x1024  ·  **Background:** Plain white
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Sabse zaroori asset. Pahiye aur Swiftee alag files mein.

```
A chunky, cute open-top off-road jeep for a hill-climb style game, painted bright yellow with a blue stripe, big roll bar, a spare tyre on the back, a cargo rack at the back holding a stack of 3 brown parcel boxes tied with string, round headlight at the front. Draw the jeep WITHOUT its two wheels - leave the two round wheel arches empty - and with the driver's seat EMPTY. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow. Wide 2:1. Wheels and driver are separate sprites so the game can spin and bounce them.
```

### 16. `jeep_wheel.png` — जीप का पहिया
- **Kahan:** Game — गाड़ी  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 512x512  ·  **Background:** Plain white
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Ek hi file — dono pahiyon ke liye.

```
One big chunky off-road tyre with deep tread blocks and a yellow 5-spoke rim, seen exactly from the side as a perfect circle. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow. Square, wheel exactly centred so it can rotate.
```

### 17. `swiftee_driver.png` — जीप चलाता Swiftee (ऊपरी हिस्सा)
- **Kahan:** Game — गाड़ी  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Jeep ki seat par rakha jayega.

```
Swiftee, the app's mascot: a cute white baby eagle with big round blue eyes, a small orange beak, a bright yellow hooded jacket with a small smiley badge on the chest, a brown satchel bag across the body and short blue shorts (use the attached Swiftee picture as the reference and keep him exactly the same). Seen from the side facing right, sitting and holding a steering wheel with both wings, wearing small driving goggles on his head, excited smile. Only the upper body (waist up) and the steering wheel. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow.
```

### 18. `parcel.png` — डाक का पार्सल
- **Kahan:** Game — पार्सल  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 512x512  ·  **Background:** Plain white
- **Note:** ✅ MIL GAYA — game/lesson mein lag gaya. Gaadi par 3, ghar par rakhne ke liye 1.

```
One brown cardboard parcel box tied with a cross of white string, a small red postal stamp shape (no letters) on the side. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow. Square.
```

### 19. `signpost.png` — लकड़ी का रास्ते का बोर्ड
- **Kahan:** Game — सवाल का बोर्ड  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Sawal isi board par dikhega (text code se).

```
A wooden roadside signboard on two posts with an EMPTY blank light-wood panel (no writing at all), nails at the corners. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow.
```

### 20. `finish_flag.png` — गाँव का स्वागत द्वार + झंडियाँ
- **Kahan:** Game — अंत  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x1024  ·  **Background:** Plain white
- **Note:** Teesre ghar ke baad.

```
A festive village welcome arch made of two wooden poles with colourful triangle bunting flags (yellow, orange, green, blue) strung between them, blank wooden board on top (no writing). Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: seen exactly from the SIDE (profile), facing RIGHT, whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out - no ground, no shadow. Wide 2:1.
```


## Jeep Game GIF Animations

Game ke sprite sheets (Swiftee, bakri, kichad, ped, parcel).

### 1. `swiftee_walk_sheet.png` — Swiftee पार्सल लेकर चलता (walk cycle)
- **Kahan:** Game — घर पर  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 3072x512 (6 frames)  ·  **Background:** Plain white
- **Note:** Jeep se ghar ke darwaze tak.

```
Swiftee, the app's mascot: a cute white baby eagle with big round blue eyes, a small orange beak, a bright yellow hooded jacket with a small smiley badge on the chest, a brown satchel bag across the body and short blue shorts (use the attached Swiftee picture as the reference and keep him exactly the same). Walking to the RIGHT, holding one brown parcel box in both wings in front of his chest, a happy bouncy 6-frame walk cycle, walking in place. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 6 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 3072x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 2. `swiftee_walkback_sheet.png` — Swiftee खाली हाथ वापस
- **Kahan:** Game — घर पर  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 3072x512 (6 frames)  ·  **Background:** Plain white

```
Swiftee, the app's mascot: a cute white baby eagle with big round blue eyes, a small orange beak, a bright yellow hooded jacket with a small smiley badge on the chest, a brown satchel bag across the body and short blue shorts (use the attached Swiftee picture as the reference and keep him exactly the same). Walking to the LEFT with empty wings, waving happily, 6-frame walk cycle in place. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 6 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 3072x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 3. `swiftee_deliver_sheet.png` — पार्सल दरवाज़े पर रखना + हाथ हिलाना
- **Kahan:** Game — घर पर  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2560x512 (5 frames)  ·  **Background:** Plain white

```
Swiftee, the app's mascot: a cute white baby eagle with big round blue eyes, a small orange beak, a bright yellow hooded jacket with a small smiley badge on the chest, a brown satchel bag across the body and short blue shorts (use the attached Swiftee picture as the reference and keep him exactly the same). (1) holding the parcel, (2) bending down, (3) placing the parcel on the ground, (4) standing up, (5) waving goodbye with a big smile. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 5 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2560x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 4. `swiftee_climb_sheet.png` — जीप से उतरना / चढ़ना
- **Kahan:** Game — घर पर  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white

```
Swiftee, the app's mascot: a cute white baby eagle with big round blue eyes, a small orange beak, a bright yellow hooded jacket with a small smiley badge on the chest, a brown satchel bag across the body and short blue shorts (use the attached Swiftee picture as the reference and keep him exactly the same). Seen from the side: (1) sitting, (2) one leg over the side, (3) jumping down, (4) landing standing. Played backwards for climbing in. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 5. `swiftee_cheer_sheet.png` — Swiftee खुशी से उछलता
- **Kahan:** Game — सही उत्तर / अंत  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white

```
Swiftee, the app's mascot: a cute white baby eagle with big round blue eyes, a small orange beak, a bright yellow hooded jacket with a small smiley badge on the chest, a brown satchel bag across the body and short blue shorts (use the attached Swiftee picture as the reference and keep him exactly the same). Sitting in the driver's seat throwing both wings up and cheering, a little bounce. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 6. `swiftee_oops_sheet.png` — पार्सल गिरने पर 'अरे!'
- **Kahan:** Game — आउट  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white
- **Note:** «आउट!» par.

```
Swiftee, the app's mascot: a cute white baby eagle with big round blue eyes, a small orange beak, a bright yellow hooded jacket with a small smiley badge on the chest, a brown satchel bag across the body and short blue shorts (use the attached Swiftee picture as the reference and keep him exactly the same). Surprised 'oops' face, holding his head with both wings, then a sheepish smile (not scared, not sad). Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 7. `goat_walk_sheet.png` — सफ़ेद बकरी चलती (walk cycle)
- **Kahan:** Game — बकरियाँ  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 3072x512 (6 frames)  ·  **Background:** Plain white
- **Note:** Sahi jawab par bakriyan sadak se hat jaati hain.

```
The SAME fluffy white goat as goat_white: a 6-frame walk cycle to the right, walking in place. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 6 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 3072x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 8. `goat_bleat_sheet.png` — बकरी 'मैं-मैं' (idle)
- **Kahan:** Game — बकरियाँ  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white

```
The SAME white goat standing: chews, lifts its head and bleats with mouth open, ears twitch. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 9. `mud_splash_sheet.png` — पहिये से उड़ता कीचड़
- **Kahan:** Game — कीचड़  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white
- **Note:** Jeep phansne par pahiye ghoomte hain.

```
A burst of thick dark-brown mud blobs and drops flying up and backwards from a spinning tyre, growing then scattering. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 10. `dust_puff_sheet.png` — धूल का गुबार / exhaust
- **Kahan:** Game — सड़क  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white
- **Note:** Gas dene par peeche se.

```
A small soft cloud puff of light-brown dust (or light-grey exhaust smoke) appearing, growing and fading away. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 11. `tree_lift_sheet.png` — पेड़ हटना (ऊपर उठकर किनारे)
- **Kahan:** Game — पेड़  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 3072x512 (6 frames)  ·  **Background:** Plain white
- **Note:** Sahi jawab 'बड़ा' par.

```
The SAME big fallen tree as tree_fallen: it rises off the road with a glowing sparkle and swings away to the side, leaves trailing. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 6 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 3072x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```

### 12. `parcel_fall_sheet.png` — पार्सल गाड़ी से गिरता
- **Kahan:** Game — आउट  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x512 (4 frames)  ·  **Background:** Plain white
- **Note:** Bahut tez chalane par.

```
The SAME brown parcel as parcel.png tumbling through the air, bouncing once on the ground and landing tilted with a small dust puff. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. SPRITE SHEET LAYOUT: ONE single horizontal row of 4 equal square frames, side by side, left to right in time order, each frame 512x512 px (whole image 2048x512 px). The subject is the same size and on the same baseline in every frame, centred in its frame, nothing crossing into the next frame. Plain flat pure white background (#FFFFFF), no grid lines, no frame borders, no numbers.
```


## Jeep Game UI

Game ke buttons, panel, HUD — bina text ke (text code se aata hai).

### 1. `ui_question_card.png` — सवाल का पैनल (लकड़ी का)
- **Kahan:** Game — सवाल  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x1024  ·  **Background:** Plain white
- **Note:** Blur ke upar zoom hokar aata hai.

```
A big friendly game dialog panel shaped like a light wooden signboard with rounded corners, a soft cream inner area that is completely EMPTY (no text), small nails and rope at the corners. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Flat front view, wide 2:1, plain white around it.
```

### 2. `ui_option_btn.png` — विकल्प बटन (3 हालत)
- **Kahan:** Game — सवाल  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 1536x512 (3 states)  ·  **Background:** Plain white

```
Three chunky rounded game buttons side by side, all EMPTY (no text): (1) normal - sky blue; (2) correct - green with a soft glow; (3) wrong - orange-red. Glossy top highlight, thick dark outline. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Flat front view, one row of 3 equal 512x512 cells.
```

### 3. `ui_pedal_gas.png` — गैस पैडल बटन
- **Kahan:** Game — नियंत्रण  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 512x512  ·  **Background:** Plain white
- **Note:** Hill-climb jaisa neeche daayein kone mein.

```
A big round green game control button showing a car accelerator pedal icon with a right-pointing arrow (no letters). Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Flat front view, square.
```

### 4. `ui_pedal_brake.png` — ब्रेक पैडल बटन
- **Kahan:** Game — नियंत्रण  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 512x512  ·  **Background:** Plain white
- **Note:** Neeche baayein kone mein.

```
A big round red game control button showing a brake pedal icon with a left-pointing arrow (no letters). Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Flat front view, square.
```

### 5. `ui_speedometer.png` — स्पीडोमीटर (सुई अलग)
- **Kahan:** Game — HUD  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Laal hisse mein = parcel gir sakta hai.

```
A round cartoon speedometer dial: green zone on the left, yellow in the middle, red zone on the right, tick marks but NO numbers, and NO needle (the needle is a separate file). Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Flat front view.
```

### 6. `ui_speed_needle.png` — स्पीडोमीटर की सुई
- **Kahan:** Game — HUD  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 512x512  ·  **Background:** Plain white

```
One red speedometer needle pointing straight UP, with its round pivot at the exact centre of the image. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Square; pivot exactly centred.
```

### 7. `ui_progress_road.png` — रास्ते की प्रगति पट्टी
- **Kahan:** Game — HUD  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x256  ·  **Background:** Plain white
- **Note:** 4 rukawat + 3 ghar.

```
A long thin progress bar shaped like a little road ribbon with 4 small empty round checkpoints and 3 small house icons along it and a flag at the right end. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Flat, 8:1.
```

### 8. `ui_parcel_counter.png` — पार्सल गिनती का बैज
- **Kahan:** Game — HUD  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 512x512  ·  **Background:** Plain white

```
A rounded game HUD badge with a brown parcel box icon on the left and an empty space on the right for a number (no numbers drawn). Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Flat front view.
```

### 9. `ui_out_banner.png` — «आउट!» बैनर (बिना अक्षर)
- **Kahan:** Game — आउट  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x768  ·  **Background:** Plain white
- **Note:** Text «आउट!» code se likha jayega.

```
A bold bouncy game banner ribbon in orange-red with stars around it, the centre area EMPTY for text. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Flat front view.
```

### 10. `ui_finish_panel.png` — जीत का पैनल
- **Kahan:** Game — अंत  ·  **Folder:** `HI03H05_L02_S03/Swiftee_Pahadi_Daak/assets/Art/`
- **Size:** 2048x1024  ·  **Background:** Plain white
- **Note:** «डाक पहुँच गई!»

```
A celebration game panel: golden frame, three big shining parcel-box icons on top, confetti and stars, the centre EMPTY for text. Style: polished 2D side-scrolling mobile driving-game art in the hill-climb genre (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges for a game sprite, Indian Himalayan hill-village setting. No pink. No text, no letters, no numbers, no watermark, no logo.  Flat front view, wide 2:1.
```
