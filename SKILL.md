---
name: image-lora-kb
description: >-
  Choose and stack text-to-image LoRAs for Illustrious/NoobAI, SDXL, Pony, Anima, Krea2 (detailed-krea2) and MOSS (kromoss)
  on Graydient. Goal-based chooser with recipes. Prefer LoRAs registered on Graydient; flag other HF-repo LoRAs; suggest ingesting strong CivitAI/HF
  LoRAs only under the suggest-ingest rule. Prompt matcher (scripts/suggest.py + data/semantic_catalog.jsonl) finds LoRAs from every
  Graydient LoRA that move a draft prompt closer to its subject, intent, clothing, expression, object, pose and style. Never invent triggers or strengths. Minor-coded LoRAs are SFW-only.
---

# Skill: choose text-to-image LoRAs (Illustrious · SDXL · Pony · Anima · Krea2 · MOSS)

Snapshot 2026-11-30. Describe NSFW factually, adults (18+) only. LoRAs flagged `minor_coded` (minor/school-age characters, age sliders) are for SFW renders only and never go in an NSFW stack.

## Inventory at a glance

| family | on Graydient | HF repo only (needs adding) | ingest candidates |
|---|---:|---:|---:|
| Illustrious / NoobAI (Illustrious-XL based) | 5609 | 922 | 5547 |
| SDXL | 502 | 54 | 1843 |
| Pony (Pony Diffusion XL) | 1200 | 427 | 1667 |
| Anima | 4843 | 419 | 2358 |
| Krea2 (detailed-krea2) | 4646 | 307 | 2606 |
| MOSS (Moss Image / kromoss) | 987 | 219 | 1215 |

**Recommend only LoRAs registered on Graydient** (files in HF `Octavian123/civit`, `civit2`, `private`). LoRAs found only in other Octavian123 HF repos are listed *flagged* as needing to be added to Graydient. Candidates (CivitAI/HF, not available) appear only as capped *Suggest ingest* lines.

**Never invent a trigger or a strength.** If a pick says `trigger not stated` or `strength not stated`, say so and tune on a short test render. Workflow defaults (e.g. 0.7 on detailed-krea2) are workflow rules, not per-file data.

### Suggest-ingest rule

1. **Gap fill:** the family+category has no Graydient LoRA and the candidate has ≥ 2,000 downloads.
2. **High-value upgrade:** candidate has ≥ 2,000 downloads and ≥ 2× the downloads of the best available LoRA in the same family+category; or it is an official utility pack (turbo/lightning/distill/hyper) with no available equivalent.
3. **Cap:** at most 3 suggestions per recipe, each with link + any source-stated trigger/strength. Nothing auto-downloads or auto-ingests; ingest runs only when Andrew asks (civit-to-graydient pipeline).

## Match a prompt to LoRAs (semantic matcher)

Use this whenever someone hands you a draft prompt, a render to improve, or an intent ("make it look like a 90s anime cel", "she should be kneeling in latex"). It searches **every LoRA we have on Graydient** (Andrew's own `onemoreepoch` ones included) — not just the recipe picks below.

1. **Read the prompt context.** Note the base/workflow (Illustrious/NoobAI, Anima, Krea2 `detailed-krea2`, MOSS `kromoss`, SDXL, Pony), the LoRAs already in it (`<slug:w>`), and what the user is trying to get closer to: subject/character, concept/intent, clothing/outfit, expression, object/prop, pose/action/camera, style/medium, anatomy.
2. **Run the matcher** (instant, offline):
   ```bash
   python3 scripts/suggest.py "<draft prompt>" --base krea2 [--intent "<goal in words>"] [--top 12] [--own] [--include-unavailable] [--json]
   ```
   It parses the prompt into those categories, scores each catalog LoRA on rare shared words (name, slug, source triggers) and shared semantic tags, and prefers on-Graydient, own (`OWN (onemoreepoch)`) and verified ones. Versions/epochs of one LoRA collapse to the best one (`+N other versions`). Each pick shows **why it matched**, the **trigger** (or *no trigger — registered by slug*), the **weight** (source-stated, or a labelled workflow default), creator, availability and the CivitAI link, then *Best per category*, *Stacking notes* and a *Proposed addition*.
3. **Or consult the catalog directly:** `data/semantic_catalog.jsonl` (one row per Graydient slug: `slug, family, base_model, name, triggers, no_trigger, weight, weight_source, source_url, creator, own, ingest_date, availability{graydient,hf,raid}, role, semantic{subject,concept,clothing,expression,object,pose,style,anatomy}`), e.g. `jq -c 'select(.family=="anima" and (.semantic.clothing//[]|index("latex")))' data/semantic_catalog.jsonl`. Counts: `data/semantic_summary.md`.
4. **Propose additions, don't dump the list.** Pick at most one identity per person, one style, one detail/realism helper, then only the clothing/pose/expression/object/anatomy helpers the image needs. Skip picks whose *why* says `adds: …` (content the prompt didn't ask for) unless the user wants it, and skip identity LoRAs without a `name match`. Keep every LoRA in the checkpoint's family. Write them in the family syntax below — `<slug:weight>` blocks first, then the source triggers in the prompt text in the same order; no-trigger LoRAs go in by slug only. **Never invent a trigger or a strength.**
5. Explain each addition in one line (what it should fix), and suggest testing one LoRA at a time.
6. **Minor-coded LoRAs are SFW-only.** Entries flagged `minor_coded` (named minor/school-age characters, age sliders/de-aging) stay in the catalog for SFW renders; for NSFW prompts the matcher hides them, and never stack one with an NSFW or anatomy LoRA.
7. **Outfit-first.** When the prompt names a garment (bodysuit/plugsuit, latex, uniform…), clothing-only LoRAs for it rank first (`outfit match`). An NSFW prompt that names a minor-coded character gets no suggestions and no outfit substitute.

Worked examples with real slugs: `guides/prompt-matching.md`. The catalog is rebuilt weekly by `scripts/update.sh` (`scripts/build_semantic.py`), and `scripts/check_new.py` reports new/untagged LoRAs.

<!-- AUTO-UPDATE:START -->
## Live inventory (auto-updated by `scripts/update.py`, 2026-11-30)

On Graydient: illustrious **5609** · sdxl **502** · pony **1200** · anima **4843** · krea2 **4646** · moss **987**. Ingest candidates: illustrious 5547 · sdxl 1843 · pony 1667 · anima 2358 · krea2 2606 · moss 1215.

**Recently available (newest first, max 20):**

- 2026-11-30 `twitching-pussy-anima` (anima/anatomy) — twitching_pussy, x-ray, cross-section — https://civitai.com/models/2708912?modelVersionId=3042888
- 2026-11-30 `stained-glass-umbrium-anima` (anima/anatomy) — stglsbody — https://civitai.com/models/3059749?modelVersionId=3481918
- 2026-11-30 `red-sonja-l-vpred-ponyxl-anima-2` (anima/character) — rsonjadg,, long hair, red hair, green eyes,, fur trim, long cape, fur cape,, scale-mail bikini, tarnished metal,fingerless gloves, pauldrons, chainmail loincloth, — https://civitai.com/models/946543?modelVersionId=3073032
- 2026-11-30 `elise-perfect-curves-anima` (anima/character) — Elise — https://civitai.com/models/1407386?modelVersionId=3081346
- 2026-11-30 `chun-li-street-fighter-sf6-anima-2` (anima/character) — chnlsfxl, — https://civitai.com/models/180969?modelVersionId=3439559
- 2026-11-30 `mai-shiranui-vpred-ponyxl-anima` (anima/character) — maishirandg, brown hair, brown eyes, high ponytail, long hair,, sash, pelvic curtain, japanese clothes, — https://civitai.com/models/540718?modelVersionId=3490376
- 2026-11-30 `yena-gorgeous-korean-girl-anima` (anima/character) — Yena, korean female — https://civitai.com/models/2091305?modelVersionId=3298482
- 2026-11-30 `aika-sumeragi-agent-aika-anima` (anima/character) — AA_SumeragiAika, sumeragi_aika, blonde hair, short hair, folded ponytail, green eyes,, red suit, red jacket, cleavage, yellow bow, collar, brooch, green gem, red miniskirt, white panties, red high heels, — https://civitai.com/models/3061627?modelVersionId=3484572
- 2026-11-30 `kunoichi-enrai-last-origin-2-costumes-anima` (anima/character) — ls0enrai, black hair, hime cut, red eyes, barrel earrings, huge breasts, gigantic breasts, bursting breasts, plump, wide hips,, single hair bun, updo, nail polish, pink nails, purple nails, hair beads, hair ornament, hair ribbon, hair flower, hair stick, tsumami kanzashi, shimenawa, white ribbon, hagoromo, pink kimono, collarbone, cleavage, floral print, multicolored kimono, print kimono, long sleeves, wide sleeves, red ribbon, neck ribbon, red choker, obi, obijime, obiage, tassel, charm (object), white socks, sandals, loose belt, jewelry, mitsudomoe (shape), magatama, prayer beads, taiko drum, gold, pink flower, blue flower, purple flower, white flower, red flower, yellow flower, holding sword, katana, sheathed,, magical girl, very long hair, twintails, rope hair ornament, hair ornament, hair ribbon, hair flower, flower hairband, earrings, cleavage, microdress, pink kimono, short kimono, print kimono, cleavage, clothing cutout, frilled sleeves, frills, floral print, multicolored kimono, shimenawa, chest rope, bare shoulders, halterneck, heart o-ring, jewelry, back bow, detached sleeves, wide sleeves, white gloves, panties, skindentation, thigh strap, black thighlet, pink thigh band, socks, shoes, red footwear, holding wand, — https://civitai.com/models/3061572?modelVersionId=3484544
- 2026-11-30 `shaya-curls-curves-anima` (anima/character) — SH4Y4 — https://civitai.com/models/2166389?modelVersionId=3109604
- 2026-11-30 `tron-bonne-capcom-anima` (anima/character) — @CapTronB, brown hair, large angular outward-pointing side hair, pink headband, green eyes, silver earrings, cropped navy jacket, pink tunic, silver chest emblem, pink gloves, black leotard bottom, brown tights, silver crotch plate over leotard, pink heeled shoes, white ankle cuffs — https://civitai.com/models/3057095?modelVersionId=3477923
- 2026-11-30 `rie-petoriyacowa-golden-delmo-agent-aika-anima` (anima/character) — AA_RiePetoriyacowa, blue hair, long hair, pink hair ribbon, brown eyes,, yellow short dress, juliet sleeves, cleavage cutout, white collar, white cuffs, white panties, white socks, yellow high heels, — https://civitai.com/models/3061631?modelVersionId=3484580
- 2026-11-30 `alcyone-last-origin-3-costumes-anima` (anima/character) — ls0alcy, long hair, blunt bangs, black hair, white hair, multicolored hair, two-tone hair, streaked hair, blue eyes, cetacean tail, nail polish, huge breasts, gigantic breasts, thick thighs, curvy,, single braid, necktie between breasts, sunglasses, black coat, coat on shoulders, two-tone coat, leather coat, print coat, camouflage, open shirt, partially unbuttoned, white shirt, collared shirt, chest harness, long sleeves, bare shoulders, off shoulder, collarbone, cleavage, sideboob, blue necktie, aqua necktie, black belt, bikini under clothes, black bikini, micro bikini, latex bikini, o-ring, belt pouch, multiple belts, blue belt, skindentation, black pants, tight pants, high-waist pants, shiny clothes, latex pants, black thigh belt, jewelry, buckle, black footwear, high heels,, tutu, high ponytail, braided ponytail, snowflake hair ornament, snowflake earrings, blue cross, white dress, short dress, frilled dress, sleeveless dress, layered dress, backless dress, bare shoulders, halterneck, clothing cutout, sideboob, cleavage cutout, frills, skindentation, o-ring harness, o-ring thigh strap, wrist scrunchie, see-through skirt, blue ribbon, jewelry, thigh strap, thighs, leg ribbon, footwear ribbon, white footwear,, straw hat, pink ribbon, tail ornament, flower ornament, sundress, ribbed dress, white dress, strapless dress, bare shoulders, criss-cross halter, collarbone, frilled choker, ribbon-trimmed choker, cleavage, underboob, frills, covered navel, lace trim, skindentation, bracelet, white ribbon, necklace, jewelry, earrings, thigh strap, anklet, high heels, white footwear, see-through dress, see-through swimsuit, — https://civitai.com/models/3061574?modelVersionId=3484545
- 2026-11-30 `chun-li-street-fighter-sf6-anima` (anima/character) — chnlsfxl, — https://civitai.com/models/180969?modelVersionId=3480623
- 2026-11-30 `renee-taimanin-asagi-l-ponyxl-anima` (anima/character) — reneedg, pink hair, yellow eyes, short hair,, black gloves, goggles on head,  thong, thighhighs, — https://civitai.com/models/453071?modelVersionId=3484701
- 2026-11-30 `doctor-last-origin-2-costumes-anima` (anima/character) — lsod0c, very long hair, twin braids, brown hair, brown eyes, hair rings, pliers hair ornament, small breasts,, deflod0c, safety glasses, collared shirt, neck ribbon, orange shirt, long sleeves, black vest, vertical-striped vest, pinstripe pattern, off shoulder, white coat, lab coat, open coat, pocket, mechanical tail, backpack, sandals,, aglod0c, low-tied long hair, absurdly long hair, low twin braids, parted bangs, brown hair, brown eyes, pliers hair ornament, large breasts, huge breasts,, torn clothes, orange shirt, short sleeves, choker, neck ribbon, cleavage, two-sided fabric, coat around waist, white coat, black skirt, white panties, pencil skirt, microskirt, covered navel, skindentation, thighs, sandals, mechanical tail, cable tail, — https://civitai.com/models/3061576?modelVersionId=3484548
- 2026-11-30 `setya-cool-and-high-fashion-anima` (anima/character) — Setya — https://civitai.com/models/2099341?modelVersionId=3449929
- 2026-11-30 `red-sonja-l-vpred-ponyxl-anima` (anima/character) — rsonjadg,, long hair, red hair, green eyes,, bikini armor, fingerless gloves, pauldrons, chainmail loincloth,, fur trim, long cape, fur cape, — https://civitai.com/models/946543?modelVersionId=3479328
- 2026-11-30 `sekai-de-ichiban-kimi-ga-suki-koharu-hayas-anima` (anima/character) — 1girl, retro artstyle, pink hair, twintails, hair bow, blue eyes, large breasts, glasses, yellow tank top, yellow shorts, no socks, white sneakers — https://civitai.com/models/3061585?modelVersionId=3484502
- 2026-11-30 `nekrotika-hellina-l-sd-1-5-anima` (anima/character) — nekrotikadg, red eyes, red hair, long hair,, leg armor, shin guards, bone slingshot bikini, — https://civitai.com/models/383137?modelVersionId=3485385

**Newest ingest candidates from the weekly update (proposals only; max 10):**

- 2026-11-30 Sugar Lights (umamusume) (sdxl/lighting) — sugar lights \(umamusume\), — https://civitai.com/models/901903
- 2026-11-30 Cowgirl - POV (krea2/nsfw-act) — straddling a man in a cowgirl sex position — https://civitai.com/models/1776467
- 2026-11-30 Wet T-Shirt and Wet Clothes (krea2/clothing) — Wet clothes — https://civitai.com/models/724562
- 2026-11-30 Ningguang  凝光 3in1 (sdxl/character) — ningguang \(genshin impact\), hair stick, red tassel hair ornament, fur collar, gold-leaf-pearly-jade china dress, black arm garter, black elbow gloves, claw ring, red leg tattoo, gold calflet, black slingback heels, feather hair ornament, blue tassel hair ornament, orchid's evening gown,  fur-trimmed arm garter, hand chains, gold leg tattoo, blue high heel sandals, hair up, bow-shaped hair,  orange tassel hair ornament, white mandarin collar blouse, pearl necklace, wide sleeves, black under-elbow gloves, black high-waist hobble skirt, t-bar heels — https://civitai.com/models/8546
- 2026-11-30 Nostalgic Cinema (sdxl/style) — trigger not stated — https://civitai.com/models/2143490
- 2026-11-30 Breast implants (illustrious/anatomy) — DST5, cleavage, underboob, sideboob — https://civitai.com/models/434751
- 2026-11-30 Vivlos (umamusume) (sdxl/character) — viblos \(umamusume\) — https://civitai.com/models/717943
- 2026-11-30 [Modifier] Female Gaze| Intimate couple scenes - Illustrious | Pony (pony/concept) — FemaleGaze — https://civitai.com/models/872643
- 2026-11-30 Sagging Breasts with Low Nipples (pony/anatomy) — lownips, sagging_breasts — https://civitai.com/models/1050174
- 2026-11-30 Curren Chan (umamusume) (sdxl/character) — curren chan \(umamusume\) — https://civitai.com/models/886562
<!-- AUTO-UPDATE:END -->

## How to look up any LoRA

- Full data: `data/loras.jsonl` (fields: slug, family, category, nsfw, availability, trigger_words, strength, description, example{prompt,image_url}, source_url, downloads, reliability).
- Search: `rg -i '"slug": "[^"]*keyword' data/loras.jsonl` or `jq -c 'select(.family=="krea2" and (.slug|test("latex")))' data/loras.jsonl`.
- Per-category tables: `families/<family>/<category>.md`. Candidates: `data/candidates.jsonl`. Ingest proposals: `data/graydient_ingest_queue.md`.
- `reliability`: `verified` (CivitAI hash match) > `name-only` > `family-guess` / `epoch-only` / `manual-unverified` (weaker; recipes skip these).

## How to stack, per family

General: one **identity** LoRA per person, at most one **style/look**, at most one **detail/realism** enhancer, then anatomy/pose/act helpers only for what the image needs. Write the LoRA as `<slug:weight>` and put source triggers in the prompt text. Add LoRAs one at a time and test.

### Krea2 (workflow `detailed-krea2`)
- Command shape (from the owner's minekrea skill): `/workflow /run:detailed-krea2 /size:1536x1920 /images:1 <lora-a:0.7> <lora-b:0.7> trigger words, natural-language scene`. Tall 1536x1920 for one person, wide 1920x1536 for two or more or rooms.
- Bracket order: identities → anatomy assists → concepts → style/look. Write slugs ONLY inside `<>`; then write every trigger tag after the brackets in the same order.
- Prose paragraph (2–4 sentences), concrete English, one motivated light source. No SDXL tag soup (`masterpiece`, `1girl`, `8k`).
- Workflow default weight 0.7 unless the catalog line states a strength.

### MOSS (workflow `kromoss`)
- Command shape from Andrew's benchmark: `/workflow /run:kromoss /size:1536x1536 /steps:40 /guidance:3.5 /images:2`, tag-style prompt with `score_9, best quality ...`, negatives in `[[ ... ]]`, LoRAs as `<slug-moss:weight>`. Highest weight on the identity LoRA (0.8 in the benchmark), helpers 0.1–0.4. See `guides/andrew-proven-stacks.md`.

### Illustrious / NoobAI, SDXL, Pony, Anima
- The owner's skills do not record workflow slugs for these families; use the workflow Andrew names. Prompt styles (rules of thumb, not per-file data): Illustrious/NoobAI and Anima are danbooru-tag friendly; Pony wants its `score_9, score_8_up, score_7_up` prefix and Pony-trained LoRAs; plain SDXL LoRAs use natural-language or tag prompts. **Do not mix families:** an Illustrious LoRA on a Pony base (or vice versa) may degrade; match each LoRA's family to the checkpoint.

### Conflicts worth remembering

- Two style/look LoRAs at full strength fight each other; halve both or pick one.
- Two identity LoRAs in one image are only OK when the image has two different people.
- Turbo/lightning/distill LoRAs belong on matching fast workflows only.
- Realism enhancers and anime style LoRAs rarely agree; choose the lane first.

---

## Goal recipes

Each recipe lists, per family, the 2 most-downloaded **verified Graydient** matches, then flagged HF-only matches, then up to 3 *Suggest ingest* lines. Deeper lists with source-stated example prompts: `guides/recipes-detailed.md`.

### 1. Photoreal skin, realism and detail

Pick one realism/detail LoRA first; extra ones fight each other.

**Illustrious / NoobAI (Illustrious-XL based)**
- `trendcraft-style-detailer-xl` — `trendcraft-style-detailer-xl` · strength `1` (stated) · 22,266 dl · 💖 Support & Share the Magic!  Love this detailer? Like, add to collection, and tag this resource in  · [source](https://civitai.com/models/1350877?modelVersionId=1809575)
- `add-micro-details-concept-ill-2` — `addmicrodetails` · strength not stated · 17,180 dl · Recommended settings: Steps: 25-40 CFG scale: 5-7 Strength – Varies (Sometimes it's hard to tell whi · [source](https://civitai.com/models/1377820?modelVersionId=2832991)

**SDXL**
- `trendcraft-the-peoples-style-detailer-base-xl` — trigger not stated · strength not stated · 1,779 dl · Image sources include only Illustrious and NoobAI models. No realistic content. No X or higher rated · [source](https://civitai.com/models/1390819?modelVersionId=1768080)
- `zoda-nsfw-detailer-xl` — trigger not stated · strength `0.5 - 1.0` (stated) · 1,373 dl · v3_illustrious have 2 files: zoda_v3_illu_hires.safetensors (435MB, Hi-Res version , default option) · [source](https://civitai.com/models/1879987?modelVersionId=2137316)

**Pony (Pony Diffusion XL)**
- `penis-real-diffusion-realistic-pony` — `penisQuiron` · strength `0.7 - 1.3` (stated) · 6,585 dl · 👑 Penis Real Diffusion - Illustrious - LORA 👑 realistic ⚙️🔧Model base: Illustrious This LORA is capa · [source](https://civitai.com/models/696766?modelVersionId=936819)
- `amateur-style-diffusion-pony` — `amateurQuironStyle`, `amateurQuiron`, `flash photo`, `webcam photo` · strength `0.7 - 1` (stated) · 4,157 dl · 👑 Amateur Style Diffusion - Illustrious - LORA 👑 ⚙️🔧Model base: Illustrious Based on Illustrious thi · [source](https://civitai.com/models/745518?modelVersionId=833676)

**Anima**
- `zoda-nsfw-detailer-anima` — trigger not stated · strength `0.5 - 1.0` (stated) · 8,276 dl · v3_illustrious have 2 files: zoda_v3_illu_hires.safetensors (435MB, Hi-Res version , default option) · [source](https://civitai.com/models/1879987?modelVersionId=3130764)
- `realskin-slider-anima` — `realskin slider anima` · strength not stated · 6,621 dl · -1：更平滑、更二次元的皮肤质感  0：接近底模原始效果 +1：更真实的皮肤纹理、材质和光影表现 -1 = flat anime skin  0 = base +1 = realistic skin  · [source](https://civitai.com/models/2682590?modelVersionId=3068784)
- `looking-inside-bones-and-mechanical-parts-anima` **[HF repo only - needs adding to Graydient]** — `bones`, `translucent body` · strength not stated · 98 dl · Looking inside the body of cyborgs bones and mechanical parts through translucent skin. · [source](https://civitai.com/models/3067385?modelVersionId=3494470)

**Krea2 (detailed-krea2)**
- `krea2_nud3` — trigger not stated · strength `0.7 - 1` (stated) · 24,860 dl · New KREA 2 Version Faceless dataset (doesn't influence face), can be used with character lora easily · [source](https://civitai.com/models/2174081?modelVersionId=3066702)
- `realism-enhancer-krea2` — trigger not stated · strength not stated · 16,530 dl · Free ComfyUI workflows, Runpod templates, and guides: 👉 hearmemanai.com For more LoRAs and updates,  · [source](https://civitai.com/models/2727284?modelVersionId=3065628)
- `casual-candid-ultra-realistic-phone-snap-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 1,242 dl · Phone photos snapped on the sly by a roommate, a coworker or the person beside you on the train: the · [source](https://civitai.com/models/3056209?modelVersionId=3476618)
- `frank-mccarthy-cinematic-western-dynamic-a-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength `0.90–1.0` (stated) · 170 dl · FRANK MCCARTHY — CINEMATIC WESTERN & DYNAMIC ACTION REALISM / LoRA (Krea2) One weight slider — and t · [source](https://civitai.com/models/3062093?modelVersionId=3485236)

**MOSS (Moss Image / kromoss)**
- `realism-enhancer-moss` — trigger not stated · strength `1` (stated) · 7,118 dl · Realism Enhancer is a full LoRA, not a slider. It was trained exclusively on high quality, 2048px pl · [source](https://civitai.com/models/3023438?modelVersionId=3433342)
- `amateur-nudes-flux-wan-2-2-zit-zib-krea2` — `Amateur nudes - FLUX, Wan 2.2, ZIT, (ZIB), Krea2` · strength not stated · 3,474 dl · Added MOSS Image (Base) version, same dataset as usual. Not much to give to this model, samples crea · [source](https://civitai.com/models/764517?modelVersionId=3417654)
- `raftel-pure-realism-r1-8-moss` **[HF repo only - needs adding to Graydient]** — `Raftel` · strength not stated · 665 dl · A like = free support! The style is purely focused on NSFW content A wide variety of NSFW images, fo · [source](https://civitai.com/models/3058452?modelVersionId=3486138)
- `looking-inside-bones-and-mechanical-parts-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 132 dl · Looking inside the body of cyborgs bones and mechanical parts through translucent skin. · [source](https://civitai.com/models/3067385?modelVersionId=3492846)

- Suggest ingest: [Detail Tweaker XL](https://civitai.com/models/122359) (sdxl, 465,671 dl) — trigger not stated · strength not stated — **downloads 465671 >= 2x best available (1779) in same family+category**
- Suggest ingest: [NSFW POV All In One SDXL (Realistic/Anime/WD14 - 74MB Version Availabl](https://civitai.com/models/144203) (sdxl, 222,847 dl) — `blowjob`, `butterfly sex`, `cumshot`, `doggy style` · strength `0.5 - 0.8` (stated) — **downloads 222847 >= 2x best available (1779) in same family+category**
- Suggest ingest: [Realistic Skin Texture style (Detailed Skin) XL + SD1.5 + F1D + Pony +](https://civitai.com/models/580857) (illustrious, 195,529 dl) — `sharp`, `detailed`, `cinematic style`, `cinematic photography style` · strength not stated — **downloads 195529 >= 2x best available (17180) in same family+category**

### 2. Phone / selfie / amateur-photo look

Pairs with a plain, believable scene description; avoid stacking with cinematic looks.

**Illustrious / NoobAI (Illustrious-XL based)**
- `amateur-style-diffusion-ill` — `amateurQuironn 1girl` · strength `0.7 - 1` (stated) · 4,992 dl · 👑 Amateur Style Diffusion - Illustrious - LORA 👑 ⚙️🔧Model base: Illustrious Based on Illustrious thi · [source](https://civitai.com/models/745518?modelVersionId=1484586)
- `phone-exposure-juxtaposition-ill` — `phoneExposureQuiron`, `juxtaposition`, `Phone Exposure` · strength `0.7 - 1.3` (stated) · 1,770 dl · 👑 Phone Exposure juxtaposition - Illustrious - LORA 👑 ⚙️🔧Model base: Illustrious Based on Illustriou · [source](https://civitai.com/models/1657471?modelVersionId=1876047)
- `cum-selfie-concept-ill` **[HF repo only - needs adding to Graydient]** — `c00ms3lf13` · strength not stated · 84 dl · Cum Selfie · [source](https://civitai.com/models/3062115?modelVersionId=3485266)
- `crossdresser-selfie-ill` **[HF repo only - needs adding to Graydient]** — `selfie`, `cell phone` · strength not stated · 78 dl · Selfie images with crossdresser elements · [source](https://civitai.com/models/846134?modelVersionId=3169511)

**SDXL**
- `amateur-amateur-professional-photography-xl` — trigger not stated · strength not stated · 283 dl · [source](https://civitai.com/models/2973823?modelVersionId=3370283)
- `bathroom-booty-selfie-pose-sink-butt-influ-xl` — `Bo0ty_s3lfie_p0se` · strength not stated · 193 dl · Improve your AI influencer with a classic fan-favorite pose of the booty selfie (also called "sink b · [source](https://civitai.com/models/2406389?modelVersionId=2705689)
- `crossdresser-selfie-xl` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 319 dl · Selfie images with crossdresser elements · [source](https://civitai.com/models/846134?modelVersionId=946621)

**Pony (Pony Diffusion XL)**
- `amateur-style-diffusion-pony` — `amateurQuironStyle`, `amateurQuiron`, `flash photo`, `webcam photo` · strength `0.7 - 1` (stated) · 4,157 dl · 👑 Amateur Style Diffusion - Illustrious - LORA 👑 ⚙️🔧Model base: Illustrious Based on Illustrious thi · [source](https://civitai.com/models/745518?modelVersionId=833676)
- `facesitting-femdom-selfie-pony` — `Femdom_selfie` · strength not stated · 551 dl · [source](https://civitai.com/models/1304489?modelVersionId=1472071)
- `y2k-cyber-goth-pony` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 51 dl · [source](https://civitai.com/models/2784439?modelVersionId=3137030)

**Anima**
- `ILANIMA Irrumatio selfie NSFW Concept - ANIMA - NSFW_selfie_epoch_3` — `1girl, solo focus, selfie, reaching towards viewer, looking at viewer,`, `deepthroat,`, `clothed female nude male` · strength `0.7-0.9` (stated) · 907 dl · Like my model? Review, like, and post an image! Hope you have a nice day! Thanks! Just because why n · [source](https://civitai.com/models/2253084?modelVersionId=3249951)
- `ccdishwasher-style-anima` — trigger not stated · strength `0.8` (stated) · 318 dl · Model Introduction The dishwasher-style model boasts an extremely high level of accuracy. ANIMA V3:  · [source](https://civitai.com/models/2711269?modelVersionId=3434763)

**Krea2 (detailed-krea2)**
- `Amateur nudes - FLUX Wan 2.2 ZIT ZIB Krea2 - v1.0 Krea2 - Amateur_Nudes_v1_Krea2` — trigger not stated · strength not stated · 4,385 dl · Added MOSS Image (Base) version, same dataset as usual. Not much to give to this model, samples crea · [source](https://civitai.com/models/764517?modelVersionId=3245545)
- `better-amateur-anal-xl` — `NM_amtanal,` · strength not stated · 2,454 dl · A Lora of Better amateur anal trigger tag: NM_AmtAnal, You can support my work by following the link · [source](https://civitai.com/models/963175?modelVersionId=3365704)
- `casual-candid-ultra-realistic-phone-snap-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 1,242 dl · Phone photos snapped on the sly by a roommate, a coworker or the person beside you on the train: the · [source](https://civitai.com/models/3056209?modelVersionId=3476618)
- `selfies-2-v2054-krea2` **[HF repo only - needs adding to Graydient]** — `Side Spread` · strength not stated · 550 dl · About: A collection of universal low-rank adaptation models that add camera angles and shots to Krea · [source](https://civitai.com/models/3044600?modelVersionId=3482054)

**MOSS (Moss Image / kromoss)**
- `amateur-nudes-flux-wan-2-2-zit-zib-krea2` — `Amateur nudes - FLUX, Wan 2.2, ZIT, (ZIB), Krea2` · strength not stated · 3,474 dl · Added MOSS Image (Base) version, same dataset as usual. Not much to give to this model, samples crea · [source](https://civitai.com/models/764517?modelVersionId=3417654)
- `phone-photography-2000-2025-moss` — `This is a candid photograph taken with a smartphone of` · strength not stated · 2,706 dl · Stop prompting from scratch, explore 11,000+ Prompts for free 👉 PromptDexter.com LoRAs for simulatin · [source](https://civitai.com/models/2537408?modelVersionId=3426517)
- `anaglyph-3d-red-cyan-ghosting-on-home-snap-moss` **[HF repo only - needs adding to Graydient]** — `anaglyph3d`, `vfmtphoto` · strength not stated · 66 dl · Photos meant for red-cyan 3D glasses: soft-toned everyday home snapshots with red and cyan stereo gh · [source](https://civitai.com/models/3063025?modelVersionId=3486643)

- Suggest ingest: [Pony Amateur ✨](https://civitai.com/models/480835) (pony, 167,639 dl) — `photo`, `grainy`, `amateur`, `lowres` · strength `0.2-0.9` (stated) — **downloads 167639 >= 2x best available (6585) in same family+category**
- Suggest ingest: [Amateur style - slider](https://civitai.com/models/1410317) (pony, 50,928 dl) — trigger not stated · strength not stated — **downloads 50928 >= 2x best available (5757) in same family+category**
- Suggest ingest: [LEAKCORE (LEAKED NUDES STYLE, Realism, Amateur)](https://civitai.com/models/1439962) (sdxl, 48,422 dl) — `amateur photo`, `film grain`, `face out of frame`, `taking a mirror selfie` · strength `0.7-1.1` (stated) — **downloads 48422 >= 2x best available (3670) in same family+category**

### 3. Cinematic film still look

Pick one look. Do not mix with digicam/amateur LoRAs.

**Illustrious / NoobAI (Illustrious-XL based)**
- `retro-neo-noir-illustriousxl-zimageturbo-f-ill` — `retro_neo_noir, retro, retro artstyle,` · strength `0.8` (stated) · 2,477 dl · Krea 2 version : weight between [0.8,1], best at 1 trigger words : retro_neo_noir, retro, retro arts · [source](https://civitai.com/models/1836542?modelVersionId=2078295)
- `Kei Yuri Dirty Pair The Movie ダーティペア - v1.0 - mai_dirty_pair` — `mai_dirty_pair,1980s_\(style\),kei_\(dirty_pair\),dark-skinned_female,`, `mai_dirty_pair,1980s_\(style\),yuri_\(dirty_pair\),long_hair,blue_hair` · strength `0.8` (stated) · 622 dl · Character Set from anime movie "Dirty Pair: The Movie ダーティペア the Movie". This model offers a mini-si · [source](https://civitai.com/models/2840732?modelVersionId=3206701)

**SDXL**
- `hammer-vampire-film-style-xl` **[HF repo only - needs adding to Graydient]** — `h4mm3r`, `fangs`, `pale`, `vampire` · strength `0.6` (stated) · 327 dl · Model trained on various Hammer Studios vampire films. See version info for key word description · [source](https://civitai.com/models/533126?modelVersionId=592560)

**Pony (Pony Diffusion XL)**
- `arena-1989-movie-style-pony` — `ar3na1989` · strength not stated · 167 dl · [source](https://civitai.com/models/2105155?modelVersionId=2381613)

**Anima**
- `Retro_Neo_Noir_Anima` — `retro_neo_noir, retro, retro artstyle,` · strength `0.8` (stated) · 2,301 dl · Krea 2 version : weight between [0.8,1], best at 1 trigger words : retro_neo_noir, retro, retro arts · [source](https://civitai.com/models/1836542?modelVersionId=2803271)
- `Retro_Synth_Noir_Anima_step00002300` — `retro_synth_noir, retro, retro_artstyle, film_grain,` · strength `0.7` (stated) · 1,394 dl · Anima version: weight between [0.7,1], best at 1 trigger words : retro_synth_noir, retro, retro_arts · [source](https://civitai.com/models/2038668?modelVersionId=2841795)
- `vivian-shanghai-noir-anima` **[HF repo only - needs adding to Graydient]** — `Vivi` · strength not stated · 143 dl · Contemporary Chinese beauty with a luxury editorial identity. · [source](https://civitai.com/models/2833771?modelVersionId=3256518)
- `antefilms-production-code-lyoko-2d-style-anima` **[HF repo only - needs adding to Graydient]** — `malebolgia, lyoko` · strength `1` (stated) · 111 dl · The model I think is fairly self explanatory. Am I missing a part of this picture where women in exe · [source](https://civitai.com/models/2683294?modelVersionId=3012937)

**Krea2 (detailed-krea2)**
- `80s-fantasy-movie-krea2` — `ArsMovieStill, 80s Fantasy Movie Still,` · strength not stated · 3,823 dl · This LoRA is designed to capture the distinct look and feel of early 80s fantasy movies. The trigger · [source](https://civitai.com/models/789313?modelVersionId=3091396)
- `70s-horror-movie-krea2` — `ArsMovieStill, movie still from a 1970s horror movie,` · strength not stated · 1,464 dl · This LoRA is designed to capture the specific atmosphere of 70s horror movies. The trigger words are · [source](https://civitai.com/models/863136?modelVersionId=3187148)
- `vivian-shanghai-noir-krea2` **[HF repo only - needs adding to Graydient]** — `Vivi`, `asian female` · strength not stated · 968 dl · Contemporary Chinese beauty with a luxury editorial identity. · [source](https://civitai.com/models/2833771?modelVersionId=3197938)
- `hammer-vampire-film-style-krea2` **[HF repo only - needs adding to Graydient]** — `fangs`, `vampire`, `pale` · strength not stated · 589 dl · Model trained on various Hammer Studios vampire films. See version info for key word description · [source](https://civitai.com/models/533126?modelVersionId=3188221)

**MOSS (Moss Image / kromoss)**
- `direct-flash-film-point-and-shoot-flash-sn-xl` — trigger not stated · strength not stated · 2,456 dl · Color film snapshots shot with a cheap point-and-shoot and its on-camera flash: the nearest face and · [source](https://civitai.com/models/3013030?modelVersionId=3419791)
- `tjfilm-style-moss` — `vifilm` · strength `1` (stated) · 497 dl · TJFilmStyle is a style LoRA I specifically trained to simulate real film photography, featuring the  · [source](https://civitai.com/models/2840370?modelVersionId=3454092)
- `vintage-fantasy-movie-moss` **[HF repo only - needs adding to Graydient]** — `vintage fantasy movie. movie still, 80s fantasy movie.` · strength not stated · 251 dl · Vintage Fantasy-Movie The results can vary significantly depending on the checkpoint used; it is bes · [source](https://civitai.com/models/3064360?modelVersionId=3488599)
- `hammer-vampire-film-style-moss` **[HF repo only - needs adding to Graydient]** — `Fangs`, `Vampire`, `Pale` · strength not stated · 231 dl · Model trained on various Hammer Studios vampire films. See version info for key word description · [source](https://civitai.com/models/533126?modelVersionId=3416320)

- Suggest ingest: [Realistic Skin Texture style (Detailed Skin) XL + SD1.5 + F1D + Pony +](https://civitai.com/models/580857) (illustrious, 195,529 dl) — `sharp`, `detailed`, `cinematic style`, `cinematic photography style` · strength not stated — **downloads 195529 >= 2x best available (17180) in same family+category**
- Suggest ingest: [Pony Amateur ✨](https://civitai.com/models/480835) (pony, 167,639 dl) — `photo`, `grainy`, `amateur`, `lowres` · strength `0.2-0.9` (stated) — **downloads 167639 >= 2x best available (6585) in same family+category**
- Suggest ingest: [Cinematic Shot ✨](https://civitai.com/models/432586) (krea2, 62,180 dl) — `zy_cinematic` · strength not stated — **downloads 62180 >= 2x best available (11215) in same family+category**

### 4. Anime / manga / illustration style

One style LoRA at a time; add a second only at a lower strength.

**Illustrious / NoobAI (Illustrious-XL based)**
- `retro-sci-fi-90-s-anime-style-illustriousx-anima-3` — `retro_artstyle, retro, cyberpunk` · strength `0.8` (stated) · 14,968 dl · Moss version: weight between [0.8,1], best at 1 trigger words : retro_scifi_90s_anime_style, retro_a · [source](https://civitai.com/models/912942?modelVersionId=1021743)
- `figure-anime-xl` — `fig`, `nendo`, `figma` · strength not stated · 7,822 dl · Attempt at anime figure style,  trigger word is "fig"  for nendoroid style is "nendo" Intento de est · [source](https://civitai.com/models/631010?modelVersionId=1284415)
- `il-6-in-1-takeshi-obata-death-note-hikaru-ill` **[HF repo only - needs adding to Graydient]** — `Light Yagami`, `l_(death_note)`, `Amane Misa`, `Hikaru Shindo` · strength not stated · 2,075 dl · Help fuel my passion! Even $1 makes a difference. ☕ https://ko-fi.com/flyx3 让我保持创作热情，付费款/隐藏款模型可以在 爱发 · [source](https://civitai.com/models/1701460?modelVersionId=1925586)
- `shindol-metamorphosis-doujin-style-v2-ill` **[HF repo only - needs adding to Graydient]** — `shndl` · strength `1` (stated) · 664 dl · The model I think is fairly self explanatory. It's kind of funny to see how things have changed, not · [source](https://civitai.com/models/2298210?modelVersionId=2586053)

**SDXL**
- `anime-figure-xl` — `anifigurestyle` · strength `0.5 to 0.7` (stated) · 792 dl · Trained with SDXL base model, using this lora with other XL models will produce uncontrolled results · [source](https://civitai.com/models/429926?modelVersionId=508307)
- `michael-bastard-manga-style-xl` **[HF repo only - needs adding to Graydient]** — `michael`, `white hair`, `dark skin`, `angel` · strength not stated · 141 dl · The angel Michael from Bastard!! with the ultimate style of Hagiwara. · [source](https://civitai.com/models/1590556?modelVersionId=1799878)

**Pony (Pony Diffusion XL)**
- `Prison School anime style PDXL - PSV1F - Prison_School_anime_style_Pony_r2` — `score_9_up, score_8_up, score_7_up,` · strength not stated · 1,686 dl · [source](https://civitai.com/models/525298?modelVersionId=583646)
- `uno-makoto-marumiya-pony-xl` — trigger not stated · strength not stated · 1,603 dl · [source](https://civitai.com/models/347454?modelVersionId=388734)
- `kyoko-toaru-daikazoku-no-okazu-jijou-kemur-pony` **[HF repo only - needs adding to Graydient]** — `Kyoko`, `black hair`, `black eyes`, `short hair` · strength not stated · 582 dl · If you want to support my work and get access to all my 🔞 models, you can send me a DM on Discord. E · [source](https://civitai.com/models/870784?modelVersionId=974652)
- `zzo0-uma-musume-pretty-derby-artist-style-pony` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 268 dl · [source](https://civitai.com/models/721245?modelVersionId=806474)

**Anima**
- `90s_anime_melancholy_Anima-step00003300` — `90s_melancholy, retro,` · strength `0.8` (stated) · 3,887 dl · Krea 2 version : weight between [0.8,1], best at 1 trigger words : 90s_melancholy, retro, Anima vers · [source](https://civitai.com/models/1738546?modelVersionId=2820017)
- `90s anime aesthetic Anima-step00001600` — `90s_anime_aesthetic, 1990s (style), retro, retro artstyle,` · strength `0.8` (stated) · 3,164 dl · Krea 2 version: weight between [0.8,1], best at 1 trigger words : 90s_anime_aesthetic, 1990s (style) · [source](https://civitai.com/models/1357076?modelVersionId=2795022)
- `chinchintei-chin-crash-course-with-coach-d-anima` **[HF repo only - needs adding to Graydient]** — `malebolgia, chncintei` · strength `1` (stated) · 428 dl · The model I think is fairly self explanatory. Does anyone even listen to Ronald MacDonald (Canada)?  · [source](https://civitai.com/models/2742091?modelVersionId=3083937)
- `grimgrim-pergrim-artist-style-anima` **[HF repo only - needs adding to Graydient]** — `malebolgia, grimgrim` · strength `1` (stated) · 188 dl · The model I think is fairly self explanatory. In sensitive society's secret youtube channel, that I  · [source](https://civitai.com/models/2802099?modelVersionId=3159064)

**Krea2 (detailed-krea2)**
- `Line Art Anime Flat - Krea.v2 - K2_Anime_Flat_V20_nnegret` — `线条动漫` · strength `0.6` (stated) · 2,496 dl · 交流群：173273201 最新的V3主要加强了线条风格，以及对tag形式的提示词支持更好了 使用技巧 1. 最佳参数组合 参数推荐值： LoRA Weight 0.6 ~ 0.9（默认 0.6） C · [source](https://civitai.com/models/2741033?modelVersionId=3103017)
- `clusterfuck-western-illustration-comic-sty-krea2` — `Illustration` · strength not stated · 1,863 dl · First of all, I don't know what I'm doing really. I just trial and errored my way through dozens of  · [source](https://civitai.com/models/154425?modelVersionId=3084476)
- `celeste-ai-influencer-by-aimami-s-krea2` **[HF repo only - needs adding to Graydient]** — `Celeste`, `white hair`, `pale skin` · strength `0.7 – 1.1` (stated) · 262 dl · Celeste LoRA Backstory:  Celeste is a 23-year-old high-fashion model celebrated for her rare, almost · [source](https://civitai.com/models/2968882?modelVersionId=3364128)

**MOSS (Moss Image / kromoss)**
- `anime-flat-style-moss` — trigger not stated · strength not stated · 2,919 dl · This LoRA is designed to generate vibrant, clean anime artwork featuring bold, flat colors with mini · [source](https://civitai.com/models/1952560?modelVersionId=3413292)
- `cel-animation-art-style-moss` — trigger not stated · strength not stated · 1,743 dl · Cel-Animation Art Style No trigger words are required, and the default strength is recommended. It w · [source](https://civitai.com/models/3012746?modelVersionId=3419395)
- `il-6-in-1-takeshi-obata-death-note-hikaru-moss` **[HF repo only - needs adding to Graydient]** — `Light Yagami`, `l_(death_note)`, `Amane Misa`, `Hikaru Shindo` · strength not stated · 173 dl · Help fuel my passion! Even $1 makes a difference. ☕ https://ko-fi.com/flyx3 让我保持创作热情，付费款/隐藏款模型可以在 爱发 · [source](https://civitai.com/models/1701460?modelVersionId=3489618)
- `shexyo-artist-style-moss` **[HF repo only - needs adding to Graydient]** — `malebolgia` · strength `1` (stated) · 156 dl · The model I think is fairly self explanatory https://vocaroo.com/1dCKgpymuk1M Back to my devilish tr · [source](https://civitai.com/models/3062843?modelVersionId=3486370)

- Suggest ingest: [T-Rex Studio V2 NEW!!- Hentai +18 - / STYLE / PONY XL / Illustrious XL](https://civitai.com/models/960593) (illustrious, 76,380 dl) — `TRexStyle,,`, `(anime coloring, anime screencap), shiny skin,,` · strength not stated — **downloads 76380 >= 2x best available (24024) in same family+category**
- Suggest ingest: [MeMaXL Flat Anime Style - Noob/Illustrious/Pony/XL](https://civitai.com/models/269772) (illustrious, 63,089 dl) — `memaxl6_a`, `memaxl6_b`, `memaxl6_c`, `memaxl6_d` · strength not stated — **downloads 63089 >= 2x best available (24024) in same family+category**
- Suggest ingest: [Vector illustration](https://civitai.com/models/60132) (sdxl, 36,693 dl) — `color icon` · strength `0.65-0.9` (stated) — **downloads 36693 >= 2x best available (3670) in same family+category**

### 5. Retro / decade looks (70s-2000s, VHS, airbrush)

Name the decade in the prompt text as well as the trigger.

**Illustrious / NoobAI (Illustrious-XL based)**
- `retro-sci-fi-90-s-anime-style-illustriousx-anima-3` — `retro_artstyle, retro, cyberpunk` · strength `0.8` (stated) · 14,968 dl · Moss version: weight between [0.8,1], best at 1 trigger words : retro_scifi_90s_anime_style, retro_a · [source](https://civitai.com/models/912942?modelVersionId=1021743)
- `90s-anime-aesthetic-illustriousxl-zimagetu-ill` — `90s_anime_aesthetic, 1990s (style), retro, retro artstyle` · strength `0.8` (stated) · 5,666 dl · Krea 2 version: weight between [0.8,1], best at 1 trigger words : 90s_anime_aesthetic, 1990s (style) · [source](https://civitai.com/models/1357076?modelVersionId=1532976)
- `retrosmoothcolorsxl-ill` **[HF repo only - needs adding to Graydient]** — `RetroAi` · strength not stated · 74 dl · Retro style · [source](https://civitai.com/models/2150609?modelVersionId=3484387)

**Pony (Pony Diffusion XL)**
- `80s-vintage-porn-magazine-style-v1-pony` — `80spm, vintage porn, 80s era, 1980s photo` · strength not stated · 2,061 dl · [source](https://civitai.com/models/1007808?modelVersionId=1129515)
- `FTRXSRFQS8A10TW5FTQ3PVKD10` — `R3troF4nt4sy, fantasy art, painting,` · strength not stated · 90 dl · This should help you make a retro fantasy look to your babes. · [source](https://civitai.com/models/2564814?modelVersionId=2881983)
- `70s-bob-pony` **[HF repo only - needs adding to Graydient]** — `70sbob` · strength not stated · 59 dl · 70s bob · [source](https://civitai.com/models/2636492?modelVersionId=2960183)

**Anima**
- `90s anime aesthetic Anima-step00001600` — `90s_anime_aesthetic, 1990s (style), retro, retro artstyle,` · strength `0.8` (stated) · 3,164 dl · Krea 2 version: weight between [0.8,1], best at 1 trigger words : 90s_anime_aesthetic, 1990s (style) · [source](https://civitai.com/models/1357076?modelVersionId=2795022)
- `retro-sci-fi-90-s-anime-style-illustriousx-anima-5` — `retro_scifi_90s_anime_style, retro_artstyle, retro, cyberpunk` · strength `0.8` (stated) · 2,778 dl · Moss version: weight between [0.8,1], best at 1 trigger words : retro_scifi_90s_anime_style, retro_a · [source](https://civitai.com/models/912942?modelVersionId=2808683)
- `dorya-vintage-allure-anima` **[HF repo only - needs adding to Graydient]** — `Dorya` · strength not stated · 118 dl · Curly-haired elegance with a vintage glamour soul. · [source](https://civitai.com/models/2815125?modelVersionId=3364655)

**Krea2 (detailed-krea2)**
- `80s-fantasy-movie-krea2` — `ArsMovieStill, 80s Fantasy Movie Still,` · strength not stated · 3,823 dl · This LoRA is designed to capture the distinct look and feel of early 80s fantasy movies. The trigger · [source](https://civitai.com/models/789313?modelVersionId=3091396)
- `Private Magazine Style - Private Magazine 2000s - Private_Magazine_2000s_v1` — `privatemag` · strength `1.5` (stated) · 2,563 dl · Private Magazine 1970s NEW! Tested raising the lora weight to 1.5 and found out it helps a lot if th · [source](https://civitai.com/models/2833524?modelVersionId=3266535)
- `dorya-vintage-allure-krea2` **[HF repo only - needs adding to Graydient]** — `Dorya` · strength not stated · 348 dl · Curly-haired elegance with a vintage glamour soul. · [source](https://civitai.com/models/2815125?modelVersionId=3175014)
- `colored-monochrome-vintage-krea2` **[HF repo only - needs adding to Graydient]** — `M0n0` · strength not stated · 321 dl · Hi, this Style Lora inspirited by old "Recolored black and white photos and Monochrome photos" from  · [source](https://civitai.com/models/2479629?modelVersionId=3198180)

**MOSS (Moss Image / kromoss)**
- `retro-vintage-photo-moss-z-image-base-xl` — trigger not stated · strength `2` (stated) · 1,203 dl · I spent some serious time digging through the Internet Archive to put this together. This LoRA is tr · [source](https://civitai.com/models/2380695?modelVersionId=3419437)
- `retro-vintage-comics-style-xl` — trigger not stated · strength not stated · 603 dl · This LoRA is trained to reproduce a vintage illustrated comic style, with a focus of detailed line a · [source](https://civitai.com/models/1082272?modelVersionId=3418240)
- `vintage-fantasy-movie-moss` **[HF repo only - needs adding to Graydient]** — `vintage fantasy movie. movie still, 80s fantasy movie.` · strength not stated · 251 dl · Vintage Fantasy-Movie The results can vary significantly depending on the checkpoint used; it is bes · [source](https://civitai.com/models/3064360?modelVersionId=3488599)
- `colored-monochrome-vintage-moss` **[HF repo only - needs adding to Graydient]** — `m0n0` · strength `1.0` (stated) · 134 dl · Hi, this Style Lora inspirited by old "Recolored black and white photos and Monochrome photos" from  · [source](https://civitai.com/models/2479629?modelVersionId=3485714)

- Suggest ingest: [Pony Amateur ✨](https://civitai.com/models/480835) (pony, 167,639 dl) — `photo`, `grainy`, `amateur`, `lowres` · strength `0.2-0.9` (stated) — **downloads 167639 >= 2x best available (6585) in same family+category**
- Suggest ingest: [2000s Analog Core](https://civitai.com/models/1134895) (krea2, 40,517 dl) — trigger not stated · strength `0.9` (stated) — **downloads 40517 >= 2x best available (11215) in same family+category**
- Suggest ingest: [Retro Big Naturals - Photorealistic Natural Boobs](https://civitai.com/models/86483) (sdxl, 28,943 dl) — `retrobigguns` · strength not stated — **downloads 28943 >= 2x best available (1779) in same family+category**

### 6. Comic, cartoon and western animation

**Illustrious / NoobAI (Illustrious-XL based)**
- `hentai-comic-random-generator-full-color-i-ill` — `hcr_generator, (comic:1.25), (Multi view, Frame, Text, speech bubble, `, `hcr_generator, (comic:1.25), (Multi view, Frame, Text, speech bubble, `, `hcr_generator, (comic:1.25), (Multi view:1.1, Frame, Text, speech bubb` · strength not stated · 24,024 dl · ⬇️2026 Anima model⬇️ 📢The prompts for the Anima model and the Illustrious model are different. 🖼️Wid · [source](https://civitai.com/models/585589?modelVersionId=2166652)
- `hentai-comic-random-generator-hard-core-il-ill` — `fcomichardcore, (comic:1.25),(Multi view, Frame, Text, speech bubble, ` · strength not stated · 16,026 dl · ⬇️2026 Anima model⬇️ 📢The prompts for the Anima model and the Illustrious model are different. 🖼️Wid · [source](https://civitai.com/models/588622?modelVersionId=2166991)
- `dc-comics-tom-king-et-al-supergirl-woman-o-ill` **[HF repo only - needs adding to Graydient]** — `wotm` · strength `1` (stated) · 204 dl · The model I think is fairly self explanatory. So this one I was inspired to do by the new movie of s · [source](https://civitai.com/models/2241880?modelVersionId=2523764)
- `idw-publishing-kevin-eastman-and-peter-lai-ill` **[HF repo only - needs adding to Graydient]** — `tlrni` · strength `.8` (stated) · 168 dl · The model I think is fairly self explanatory. Does some interesting stuff, struggles at doing -the-  · [source](https://civitai.com/models/2014426?modelVersionId=2279872)

**SDXL**
- `ouka-cartoon-style-xl` — trigger not stated · strength not stated · 49 dl · [source](https://civitai.com/models/2321501?modelVersionId=2611636)
- `sano-comic-xl` — `1girl, aika, blonde hair, medium hair, hair down, hair in ponytail, br` · strength not stated · 32 dl · [source](https://civitai.com/models/3055031?modelVersionId=3474989)

**Pony (Pony Diffusion XL)**
- `hentai-comic-random-generator-hard-core-il-pony` — `(comic:1.25),(Multi view, Frame, Text, speech bubble, frame, heart, tr` · strength not stated · 27,500 dl · ⬇️2026 Anima model⬇️ 📢The prompts for the Anima model and the Illustrious model are different. 🖼️Wid · [source](https://civitai.com/models/588622?modelVersionId=657169)
- `hentai-comic-random-generator-grayscale-as-pony` — `(Grayscale:1.1), (monochrome:1.1),  (comic:1.25), (Multi view, Frame, `, `(Grayscale:1.1), (monochrome:1.1),  (comic:1.25), (Multi view, Frame, `, `(Grayscale:1.1), (monochrome:1.1),  (comic:1.25), (Multi view, Frame, `, `(Grayscale:1.1), (monochrome:1.1),  (comic:1.25), (Multi view, Frame, ` · strength not stated · 8,508 dl · [source](https://civitai.com/models/601268?modelVersionId=672051)
- `rogue-savage-land-marvel-comics-x-men-pony` **[HF repo only - needs adding to Graydient]** — `Marvel_Rogue_Savage_Land` · strength not stated · 811 dl · Rogue's time in the Savage Land represents a pivotal and iconic chapter in her history as an X-Men m · [source](https://civitai.com/models/563637?modelVersionId=628129)
- `mary-jane-watson-marvel-comics-spider-vers-pony` **[HF repo only - needs adding to Graydient]** — `Marvel_Mary_Jane_Watson` · strength not stated · 716 dl · Mary Jane Watson, commonly known as MJ, is a central supporting character in Marvel Comics, renowned · [source](https://civitai.com/models/636980?modelVersionId=712224)

**Anima**
- `hentai-comic-random-generator-full-color-i-anima` — `Hentai comic style. Multi-view with 3-5 or more panels displaying text`, `1boy, erection, penis, hetero, sex, rough sex, epic sex, head grab, cu`, `2boys, mmf threesome, erection, penis, multiple penises, testicles, cu` · strength not stated · 10,402 dl · ⬇️2026 Anima model⬇️ 📢The prompts for the Anima model and the Illustrious model are different. 🖼️Wid · [source](https://civitai.com/models/585589?modelVersionId=3008158)
- `hentai-comic-random-generator-hard-core-il-anima` — `Hentai comic style. Multi-view with 3-5 or more panels displaying text` · strength not stated · 7,151 dl · ⬇️2026 Anima model⬇️ 📢The prompts for the Anima model and the Illustrious model are different. 🖼️Wid · [source](https://civitai.com/models/588622?modelVersionId=3014282)
- `tokifuji-breeder-season-comic-style-anima` **[HF repo only - needs adding to Graydient]** — `malebolgia, brdrssn` · strength `1` (stated) · 133 dl · The model I think is fairly self explanatory. I guess the problem with 2.5kg of brisket, is that you · [source](https://civitai.com/models/2713082?modelVersionId=3048051)
- `marvel-death-of-wolverine-the-weapon-x-pro-anima` **[HF repo only - needs adding to Graydient]** — `malebolgia` · strength `1` (stated) · 96 dl · The model I think is fairly self explanatory. Why does the right-wing of youtube grifting commentary · [source](https://civitai.com/models/3039229?modelVersionId=3454043)

**Krea2 (detailed-krea2)**
- `clusterfuck-western-illustration-comic-sty-krea2` — `Illustration` · strength not stated · 1,863 dl · First of all, I don't know what I'm doing really. I just trial and errored my way through dozens of  · [source](https://civitai.com/models/154425?modelVersionId=3084476)
- `dc-sci-fi-krea2` — `DCSC1F1.` · strength not stated · 1,567 dl · v1 krea2raw Trigger = DCS1F1. v1 krea2raw Trained @10,000 Steps, Rank 64, Captioned with GPT4.1, Dat · [source](https://civitai.com/models/2976222?modelVersionId=3373246)
- `exxidor459-style-bdsm-art-cartoon-for-krea2` **[HF repo only - needs adding to Graydient]** — `Exxidor459_style`, `bdsm`, `cartoon` · strength `0.7–1.0` (stated) · 248 dl · A comprehensive style LoRA by artist Exxidor459 for KREA 2. It was trained on all available comics a · [source](https://civitai.com/models/3060072?modelVersionId=3482325)

**MOSS (Moss Image / kromoss)**
- `retro-vintage-comics-style-xl` — trigger not stated · strength not stated · 603 dl · This LoRA is trained to reproduce a vintage illustrated comic style, with a focus of detailed line a · [source](https://civitai.com/models/1082272?modelVersionId=3418240)
- `ag-vassago-flat-cartoon-style-moss` — `V4SS4G0X` · strength `0.6-0.8` (stated) · 337 dl · Ars Goetia is series of loras made on a whim, on variety of images, made from mix of Midjourney, Tum · [source](https://civitai.com/models/2853357?modelVersionId=3431233)
- `tintin-comic-style-moss` **[HF repo only - needs adding to Graydient]** — `herge_comic style` · strength `1` (stated) · 154 dl · MOSS I think I'm getting better at training Moss. Showcase images : SFT model + turbo lora 4 steps E · [source](https://civitai.com/models/984632?modelVersionId=3462301)
- `emma-frost-marvel-comics-x-men-moss` **[HF repo only - needs adding to Graydient]** — `Marvel_Emma_Frost` · strength not stated · 109 dl · Emma Grace Frost, known as the White Queen and later simply Emma Frost, first appeared in The Uncann · [source](https://civitai.com/models/505718?modelVersionId=3476734)

- Suggest ingest: [Eldritch Comics (comic book style illustration)](https://civitai.com/models/262880) (sdxl, 17,999 dl) — `comic book` · strength not stated — **downloads 17999 >= 2x best available (3670) in same family+category**
- Suggest ingest: [Wizard's Vintage Comic Book Cover](https://civitai.com/models/210095) (sdxl, 17,473 dl) — `Vintage comic book with title text: "xyz"`, `vintage comic book` · strength not stated — **downloads 17473 >= 2x best available (3670) in same family+category**

### 7. Painting, watercolor, oil, sketch, ink

**Illustrious / NoobAI (Illustrious-XL based)**
- `public-bdsm-on-black-toilet-real-anime-cos-ill` — `public bdsm, bdsm, restrained, bondage, shibari, black toilet, black r`, `realistic, photorealistic,`, `spread legs, spread_pussy, close up pussy, detailed pussy, detailed an`, `pov, pov penis, vaginal, deep insertion, Grabing ass, spread mons,` · strength not stated · 2,665 dl · This model generates a cosplayer engaged in public bondage play on top of a black toilet bowl. Can b · [source](https://civitai.com/models/2375147?modelVersionId=2671098)
- `japanese-style-toilet-girl-il-ill` — `((jptoilet)) , ((Thighs buried in wall)), solo, anus, pussy, ((from ab` · strength not stated · 2,304 dl · The learning materials are available here. Please feel free to use them. https://mega.nz/folder/Q0gn · [source](https://civitai.com/models/1899949?modelVersionId=2242138)
- `princess-chiho-yukiyo-ichiya-monogatari-3-ill` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · no source link
- `style-shinkan-elf-ushikai-uketsuke-goblin-ill` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · no source link

**SDXL**
- `shinkai-style-xl` — trigger not stated · strength not stated · 99 dl · [source](https://civitai.com/models/2316075?modelVersionId=2605675)
- `kiritani-tsukiyo-xl` — trigger not stated · strength not stated · 53 dl · [source](https://civitai.com/models/2323585?modelVersionId=2613918)

**Pony (Pony Diffusion XL)**
- `hash sketch - v 8.26 noobai - Desenho_de_Rachurado` — trigger not stated · strength not stated · 17 dl · [source](https://civitai.com/models/2242730?modelVersionId=2524719)
- `style-aqua-arisa-aya-eve-himari-hina-kanon-pony` **[HF repo only - needs adding to Graydient]** — `lambda,`, `check description for character triggers` · strength not stated · [source](https://civitai.com/models/883335?modelVersionId=988780)

**Anima**
- `Anime Oil Touch - v1.0 - 123.1` — trigger not stated · strength not stated · 695 dl · 默认lora强度为1即可。 · [source](https://civitai.com/models/2884752?modelVersionId=3260812)
- `kok-takenawa-style-pastel-anime-illustrati-anima` — `@koktakenawa`, `anime illustration, clean lineart, pastel colors,` · strength `1.0` (stated) · 360 dl · A style LoRA trained on 158 images of the artist kok/takenawa for anime illustrations with light lin · [source](https://civitai.com/models/2976007?modelVersionId=3372990)

**Krea2 (detailed-krea2)**
- `krea2_ta86_inkriot_V2` — `ta86_inkriot`, `graphic cel shading`, `bold black outlines` · strength `2` (stated) · 4,844 dl · ta86_inkriot Graphic Cel Shaded Chaos and Hand-Inked Worldmorph-like Aesthetics. You all can guess w · [source](https://civitai.com/models/2827717?modelVersionId=3190465)
- `fantasy-graphite-sketch-krea2` — `@fantasysketcheight` · strength `0.5 to 0.7` (stated) · 863 dl · So, yeah, descriptions are in model descriptions. V1 Just a simple sketch lora for Pony. I wanted a  · [source](https://civitai.com/models/580163?modelVersionId=3188163)
- `rm81-industrial-marker-sketch-krea2` **[HF repo only - needs adding to Graydient]** — `rm81indus` · strength not stated · 167 dl · Industrial Marker Sketch — rm81indus V1 Somewhere between a rough concept sketch and a finished illu · [source](https://civitai.com/models/3062685?modelVersionId=3486090)

**MOSS (Moss Image / kromoss)**
- `friendly-sketch-moss` — `friendlysketch` · strength `0.8 to 1.2` (stated) · 599 dl · Apply a friendly, warm style to your Moss-Image illustrations. (See the Krea 2 version or the Anima  · [source](https://civitai.com/models/3013132?modelVersionId=3419935)
- `hd-digital-painting-moss` — `digital painting` · strength not stated · 405 dl · A sharp digital painting style that doesn't look plastic! · [source](https://civitai.com/models/3034351?modelVersionId=3447679)
- `yixi-impasto-style-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength `1.0` (stated) · 147 dl · A small personal mix, shared purely for reference and experimentation. This is not a trained model a · [source](https://civitai.com/models/3063721?modelVersionId=3487646)
- `dizzle-s-long-brush-oil-paints-moss` **[HF repo only - needs adding to Graydient]** — `dz_oil` · strength `1.0` (stated) · 74 dl · Turn your prompt into wet oil paint. Dizzle's Long-Stroke Oil Paints drags thick, buttery brush stro · [source](https://civitai.com/models/3065009?modelVersionId=3489511)

- Suggest ingest: [zyd232's Ink Style](https://civitai.com/models/73305) (sdxl, 30,128 dl) — `zydink`, `ink sketch` · strength `0.6 to 1.2` (stated) — **downloads 30128 >= 2x best available (3670) in same family+category**
- Suggest ingest: [ClassipeintXL (oil paint / oil painting style)](https://civitai.com/models/127139) (sdxl, 25,007 dl) — `oil painting` · strength not stated — **downloads 25007 >= 2x best available (3670) in same family+category**

### 8. 3D render / CG / game-art look

**Illustrious / NoobAI (Illustrious-XL based)**
- `queen-s-blade-gamebook-defeats-concept-il-ill` — `qbdefeat, simple background, white background, number Text,  trembling`, `1boy, pov hand, Tearing other clothes, grabbing other clothes, grabbin` · strength not stated · 3,424 dl · Basically, don't set quality improvement as a negative!! --Set Negative (Not Sex Toys) ------------- · [source](https://civitai.com/models/829053?modelVersionId=2166233)
- `sinisistar-2-game-emulator-cg-style-2-ill` — `sinistar2, 1 girl, solo focus ,  (gameplay mechanics , fake screenshot`, `sinistar2, 1 girl, solo focus ,  (gameplay mechanics , fake screenshot`, `gangbang, group sex, 2+male, 2+penis, double penetration, veins penis,`, `monster gangbang, group sex, 2+monsters, 2+penis, double penetration, ` · strength not stated · 2,673 dl · ⚠️Please do not submit gory images to CivitAI.⚠️ Plese Set CFG Scale = 4.5 Landscape 1216x832 (Game  · [source](https://civitai.com/models/1992673?modelVersionId=2255524)
- `tunnel-no-73-kouyu-lilitales-gamecg-style-ill` **[HF repo only - needs adding to Graydient]** — `kouyu` · strength `1` (stated) · 376 dl · The model I think is fairly self explanatory. Just thought I'd reveal one of my 'practical jokes' I  · [source](https://civitai.com/models/2318400?modelVersionId=2608248)
- `liquid-kuroinu-gaiden-elf-mura-no-kanraku-ill` **[HF repo only - needs adding to Graydient]** — `malebolgia, liqd` · strength `1` (stated) · 372 dl · The model I think is fairly self explanatory. If all of the kings had their queens on the throne We  · [source](https://civitai.com/models/2459798?modelVersionId=2765754)

**SDXL**
- `soren3d-soren-jones-art-style-il-sd-xl` — `soren3d, 3d,` · strength not stated · 45 dl · Recreates the art style of Soren3D, or Soren Jones. Have fun! · [source](https://civitai.com/models/1458929?modelVersionId=1649912)

**Pony (Pony Diffusion XL)**
- `queen-s-blade-gamebook-defeats-concept-il-pony` — `(nipple), (pussy), (QB_Defeat:1.25), simple background, white backgrou` · strength not stated · 4,049 dl · Basically, don't set quality improvement as a negative!! --Set Negative (Not Sex Toys) ------------- · [source](https://civitai.com/models/829053?modelVersionId=927214)
- `black-lilith-style-taimanin-asagi-cg-pony` — `bl-tai1` · strength not stated · 173 dl · Recreates the Black Lilith style for the CGs, have fun! · [source](https://civitai.com/models/1295024?modelVersionId=1461538)
- `pixelart-minimax-zit-sd-pony` **[HF repo only - needs adding to Graydient]** — `PixelArt_TeraWatt` · strength not stated · 50 dl · What is this Pixel Art LoRA useful for? Retro Video Games: Create characters, enemies, objects, and  · [source](https://civitai.com/models/3050907?modelVersionId=3469506)

**Anima**
- `queen-s-blade-gamebook-defeats-concept-il-anima` — `qb defeat, qbdefeat, simple background, white background, number Text,`, `1boy, pov hand, Tearing other clothes, grabbing other clothes, grabbin` · strength not stated · 1,626 dl · Basically, don't set quality improvement as a negative!! --Set Negative (Not Sex Toys) ------------- · [source](https://civitai.com/models/829053?modelVersionId=3051558)
- `MogudanOldStyle_AnimaBaseV10_byKonan` — trigger not stated · strength `0.8-1` (stated) · 977 dl · Trained on Anima with 103 pictures. Best result with weight between : 0.8-1. Reviews are really appr · [source](https://civitai.com/models/2658734?modelVersionId=2985451)
- `sweet-buns-games-sex-pop-demon-hunters-dem-anima` **[HF repo only - needs adding to Graydient]** — `malebolgia, sxpp` · strength `1` (stated) · 229 dl · The model I think is fairly self explanatory. I'm not even sure what he's even going on about, evide · [source](https://civitai.com/models/2694850?modelVersionId=3025999)
- `zion-joshikousei-ga-kataru-chikan-densha-g-anima` **[HF repo only - needs adding to Graydient]** — `malebolgia, joshikousei` · strength `1` (stated) · 197 dl · The model I think is fairly self explanatory. Candace Owens around 6 months ago had a dream in her s · [source](https://civitai.com/models/2737302?modelVersionId=3078005)

**Krea2 (detailed-krea2)**
- `krea2 sex 淫模 - CG - krea cowgirl` — `kreacowgirl, 1girl, 1boy, hetero, long hair, ass, black hair, anus, gi` · strength `0.6–0.7` (stated) · 4,986 dl · If you like my models, you can support me on Patreon for $3.99/mo. It is comics only—no videos or re · [source](https://civitai.com/models/2801881?modelVersionId=3158775)
- `pure-pixar-3d-krea2` — `KR2Pix` · strength not stated · 1,981 dl · This is a style LoRA that blends Pixar and realistic aesthetics. Use the following sentences or term · [source](https://civitai.com/models/2977241?modelVersionId=3374517)
- `aziib-pixel-style-krea2` **[HF repo only - needs adding to Graydient]** — `aziib pixel style` · strength not stated · 536 dl · trigger word for Anima, Krea2 and MiniMax H3 : aziib pixel style trigger word for Z-image Turbo: azi · [source](https://civitai.com/models/672328?modelVersionId=3403252)
- `claymation-style-krea2` **[HF repo only - needs adding to Graydient]** — `Claymation style` · strength `0.1 – 1.2` (stated) · 438 dl · Claymation Style LoRA  A clean, versatile style LoRA that transforms any generation into authentic c · [source](https://civitai.com/models/2803827?modelVersionId=3161261)

**MOSS (Moss Image / kromoss)**
- `stylr-blender3d-nai5-moss` — `@blender` · strength not stated · 1,508 dl · Moss&Anima-V2.0 触发词：@blender, 辅助提示词：dreamy smooth polished body rendering, wet oily skin look, anime · [source](https://civitai.com/models/3028260?modelVersionId=3441491)
- `3dcg-master-ultimate-stylized-cg-skin-glos-v3-moss` — `style_3dcg_master` · strength `1.0` (stated) · 964 dl · # 🌟 3DCG Master: Stylized Anime 3D & Skin Gloss LoRA > 🔥 Latest Version: V3 (Pure Anime 3D & Style B · [source](https://civitai.com/models/3018834?modelVersionId=3431432)
- `aziib-pixel-style-moss` **[HF repo only - needs adding to Graydient]** — `aziib pixel style` · strength not stated · 243 dl · trigger word for Anima, Krea2 and MiniMax H3 : aziib pixel style trigger word for Z-image Turbo: azi · [source](https://civitai.com/models/672328?modelVersionId=3487432)
- `magenta-rose-assorted-succubus-gamecg-styl-moss` **[HF repo only - needs adding to Graydient]** — `malebolgia` · strength `1` (stated) · 161 dl · The model I think is fairly self explanatory https://vocaroo.com/1dCKgpymuk1M Back to my devilish tr · [source](https://civitai.com/models/3062986?modelVersionId=3486597)

- Suggest ingest: [3D rendering style](https://civitai.com/models/73756) (sdxl, 177,723 dl) — `3DMM` · strength `2` (stated) — **downloads 177723 >= 2x best available (3670) in same family+category**
- Suggest ingest: [Pixel Art XL](https://civitai.com/models/120096) (sdxl, 120,889 dl) — trigger not stated · strength not stated — **downloads 120889 >= 2x best available (3670) in same family+category**
- Suggest ingest: [Illustrious  Pixel Art XL & 1.5 By creativehotia](https://civitai.com/models/43820) (illustrious, 55,968 dl) — `pixel` · strength `1` (stated) — **downloads 55968 >= 2x best available (24024) in same family+category**

### 9. Fantasy, sci-fi, cyberpunk, horror worlds

**Illustrious / NoobAI (Illustrious-XL based)**
- `retro-sci-fi-90-s-anime-style-illustriousx-anima-3` — `retro_artstyle, retro, cyberpunk` · strength `0.8` (stated) · 14,968 dl · Moss version: weight between [0.8,1], best at 1 trigger words : retro_scifi_90s_anime_style, retro_a · [source](https://civitai.com/models/912942?modelVersionId=1021743)
- `dark-fantasy-90-s-anime-style-illustriousx-ill` — `dark_fantasy_style, dark fantasy, retro,` · strength `0.8` (stated) · 5,191 dl · Krea 2 version: weight between [0.8,1], best at 1 trigger words : dark_fantasy_style, dark fantasy,  · [source](https://civitai.com/models/1108959?modelVersionId=1245970)
- `dollcore-fantasy-creatures-collection-ill-3` **[HF repo only - needs adding to Graydient]** — `DOLLCORE_FAWN`, `freckles, antlers, necklace, choker, cleavage, doll-like face, pointy ` · strength not stated · 459 dl · Пополняющаяся коллекция фэнтезийных персонажей с кукольной внешностью. Каждая модель натренирована т · [source](https://civitai.com/models/1974894?modelVersionId=2235369)
- `dollcore-fantasy-creatures-collection-ill-2` **[HF repo only - needs adding to Graydient]** — `DOLLCORE_SIREN`, `doll-like face, cyan skin, large expressive eyes, turquoise eyes, biol`, `realistic style, hyper-detailed, cinematic lighting, horror aesthetic,`, `finned tail, pointy ears, fin ears, Normal human mouth, Sharp fanged m` · strength not stated · 293 dl · Пополняющаяся коллекция фэнтезийных персонажей с кукольной внешностью. Каждая модель натренирована т · [source](https://civitai.com/models/1974894?modelVersionId=2248163)

**SDXL**
- `raven-mercer-a-gothic-beauty-with-a-danger-xl` — `cfRavenWoman` · strength not stated · 24 dl · [source](https://civitai.com/models/3047362?modelVersionId=3464623)

**Pony (Pony Diffusion XL)**
- `monsterxgirl-pony` — `monsterXgirl` · strength not stated · 7,630 dl · V 1.0 trained with Pony Diffusion V6 XL V 1.0_SP trained with 2.5D_Prony C1.5 · [source](https://civitai.com/models/388308?modelVersionId=433421)
- `monsterxgirl-hell-pony` — `monsterXgirl` · strength not stated · 4,718 dl · [source](https://civitai.com/models/414369?modelVersionId=461767)
- `panam-palmer-cyberpunk-2077-pony-2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 794 dl · panam palmer, brown skin, dark skin, panam_jacket, panam_straps, panam_leotard, diamond_tattoo, · [source](https://civitai.com/models/482226?modelVersionId=536302)
- `rachel-casich-cyberpunk-2077-pony` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 234 dl · [source](https://civitai.com/models/510192?modelVersionId=567037)

**Anima**
- `moriimee-gothic-niji-journey-style-anima` — `realistic` · strength `0.8-1` (stated) · 3,603 dl · Trained on Anima with 36 pictures. Best result with weight between : 0.8-1. Prompts : realistic Insp · [source](https://civitai.com/models/2485109?modelVersionId=2945538)
- `retro-sci-fi-90-s-anime-style-illustriousx-anima-5` — `retro_scifi_90s_anime_style, retro_artstyle, retro, cyberpunk` · strength `0.8` (stated) · 2,778 dl · Moss version: weight between [0.8,1], best at 1 trigger words : retro_scifi_90s_anime_style, retro_a · [source](https://civitai.com/models/912942?modelVersionId=2808683)
- `slime-slime-melting-clothing-slime-monster-anima` **[HF repo only - needs adding to Graydient]** — `slm_anima,slime substance,`, `torn dress,torn armor,`, `translucent tentacle,` · strength `1` (stated) · 449 dl · lora to describe, slime clothing, armod melting by slime slime tentacle & slime monster strength~1.  · [source](https://civitai.com/models/3059963?modelVersionId=3482168)

**Krea2 (detailed-krea2)**
- `80s-fantasy-movie-krea2` — `ArsMovieStill, 80s Fantasy Movie Still,` · strength not stated · 3,823 dl · This LoRA is designed to capture the distinct look and feel of early 80s fantasy movies. The trigger · [source](https://civitai.com/models/789313?modelVersionId=3091396)
- `retro-sci-fi-90-s-anime-style-illustriousx-anima-2` — `retro_scifi_90s, retro_artstyle, retro, cyberpunk` · strength `0.8` (stated) · 1,803 dl · Moss version: weight between [0.8,1], best at 1 trigger words : retro_scifi_90s_anime_style, retro_a · [source](https://civitai.com/models/912942?modelVersionId=3346833)
- `monster-curves-krea2` **[HF repo only - needs adding to Graydient]** — `mnstrcurves` · strength not stated · 279 dl · Attempts to create images in the style of Reality Kings brand Monster Curves. Trigger word mnstrcurv · [source](https://civitai.com/models/3067058?modelVersionId=3492336)
- `neon-gothic-krea2` **[HF repo only - needs adding to Graydient]** — `Neon Gothic` · strength not stated · 230 dl · Inspired by an enchanting, high-contrast fusion of pastel gothic aesthetic, occult fantasy, and elec · [source](https://civitai.com/models/3011535?modelVersionId=3420390)

**MOSS (Moss Image / kromoss)**
- `80s-fantasy-movie-moss` — `ArsMovieStill, 80s Fantasy Movie Still` · strength not stated · 483 dl · This LoRA is designed to capture the distinct look and feel of early 80s fantasy movies. The trigger · [source](https://civitai.com/models/789313?modelVersionId=3413429)
- `cyberpunk-realism-moss` — trigger not stated · strength not stated · 387 dl · This should create some cyperpunk style for ANIMA · [source](https://civitai.com/models/2628831?modelVersionId=3430753)
- `vintage-fantasy-movie-moss` **[HF repo only - needs adding to Graydient]** — `vintage fantasy movie. movie still, 80s fantasy movie.` · strength not stated · 251 dl · Vintage Fantasy-Movie The results can vary significantly depending on the checkpoint used; it is bes · [source](https://civitai.com/models/3064360?modelVersionId=3488599)
- `dollcore-fantasy-creatures-collection-moss` **[HF repo only - needs adding to Graydient]** — `DollcoreFaun` · strength not stated · 168 dl · Пополняющаяся коллекция фэнтезийных персонажей с кукольной внешностью. Каждая модель натренирована т · [source](https://civitai.com/models/1974894?modelVersionId=3481471)

- Suggest ingest: [Velvet's Mythic Fantasy Styles / Flux + Pony + illustrious + ZiT + Ani](https://civitai.com/models/599757) (illustrious, 250,565 dl) — `C0lorL1nes` · strength not stated — **downloads 250565 >= 2x best available (24024) in same family+category**
- Suggest ingest: [Popyay's Epic Fantasy Style / Pony & SDXL](https://civitai.com/models/470073) (sdxl, 55,842 dl) — trigger not stated · strength not stated — **downloads 55842 >= 2x best available (3670) in same family+category**
- Suggest ingest: [MGE Monster Girls](https://civitai.com/models/556479) (illustrious, 36,393 dl) — trigger not stated · strength not stated — **downloads 36393 >= 2x best available (9653) in same family+category**

### 10. A specific character or identity

Search `data/loras.jsonl` by the character name (`rg -i name`). Use ONE identity LoRA per person. Adults only.

**Illustrious / NoobAI (Illustrious-XL based)**
- `defeated-waifu-imminent-penetration-concep-ill` — `defeatedwaifu`, `humiliation`, `slave`, `imminent penetration` · strength not stated · 13,616 dl · Ohayo, my hot and kinky people 🔥😈!, I find myself needing to use this intro from now on for my origi · [source](https://civitai.com/models/934757?modelVersionId=1335609)
- `miniature-mini-girl-and-penis-diffusion-ill` — `MinigirlPenisQuiron`, `minigirl` · strength `0.7 - 2.5` (stated) · 4,089 dl · 👑 Miniature Mini Girl and Penis Diffusion - Illustrious - LORA 👑 ⚙️🔧Model base: Illustrious ✅ ✔️ 💬 T · [source](https://civitai.com/models/1421294?modelVersionId=1606496)
- `il-gq-shallia-bull-ill` **[HF repo only - needs adding to Graydient]** — `GQ_bull` · strength not stated · 1,325 dl · Dear Non-Japanese speakers Please right click to translate. (どんどんどん)「ここをあけろ!　ロリコン警察だ!」 「なんの用かね?」 「こ、 · [source](https://civitai.com/models/1479368?modelVersionId=1673317)
- `il-skinny-girl-upskirt-ill` **[HF repo only - needs adding to Graydient]** — `iz_pn,panchira,`, `from behind,`, `upskirt,`, `lift by self,` · strength not stated · 1,235 dl · Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残して、すべて削除する予定なので、必要 · [source](https://civitai.com/models/1850353?modelVersionId=2093990)

**SDXL**
- `pornmaster-age-differencesize-differencesu-xl` — trigger not stated · strength not stated · 4,715 dl · SDXL模型使用自然语言效果更好。 SDXL models work better using natural language. -- SDXL-V1基于PornMaster-Pro-SDXL-V1 · [source](https://civitai.com/models/279071?modelVersionId=1067539)
- `age-difference-old-woman-young-man-xl` — trigger not stated · strength not stated · 438 dl · [source](https://civitai.com/models/2699607?modelVersionId=3031574)
- `roxy-the-forbidden-angel-v1381-xl` **[HF repo only - needs adding to Graydient]** — `R0XY` · strength not stated · 390 dl · Built for artists who love alluring, confident women, this model gives you both realism and fantasy  · [source](https://civitai.com/models/1939052?modelVersionId=2571381)
- `mistress-hana-ultimate-ai-baddie-xl` **[HF repo only - needs adding to Graydient]** — `Hana` · strength not stated · 232 dl · Meet Hana, a seductive AI girl designed for high-impact visual generation. This LoRA model captures  · [source](https://civitai.com/models/1560071?modelVersionId=2700365)

**Pony (Pony Diffusion XL)**
- `defeated-waifu-imminent-penetration-concep-pony` — `defeatedwaifu`, `humiliation`, `slave`, `imminent penetration` · strength not stated · 7,066 dl · Ohayo, my hot and kinky people 🔥😈!, I find myself needing to use this intro from now on for my origi · [source](https://civitai.com/models/934757?modelVersionId=1046362)
- `taimanin-rpgx-character-collection-concept-pony` — `taimanincc, 1 girl, Solo Focus, character profile title text, Simple b` · strength not stated · 2,837 dl · --SAMPLE <LORA>->Base->CommonWard->Character-- --------------------------------------  <lora:Taimani · [source](https://civitai.com/models/556011?modelVersionId=618819)
- `murasaki-yatsu-taimanin-asagi-battle-arena-pony` **[HF repo only - needs adding to Graydient]** — `murasakdg,`, `blue hair, long hair, ponytail, bangs, purple eyes,`, `white dress,black thighhighs,gloves, clothing cutout, turtleneck, armo` · strength `0.85 to 0.95` (stated) · 841 dl · ⚔️ Murasaki Yatsu: Taimanin ⚔️ Blue hair, red eyes, white battle suit, and a giant axe. The design g · [source](https://civitai.com/models/460668?modelVersionId=512684)
- `red-sonja-l-vpred-ponyxl-pony` **[HF repo only - needs adding to Graydient]** — `rsonjadg,`, `long hair, red hair, green eyes,`, `armor, loincloth, bikini armor, fingerless gloves, boots, pauldrons,` · strength `0.8 - 0.9` (stated) · 745 dl · ⚔️ Red Sonja 🔥  V2, and this one was about getting her face right. ⚔️ Scale mail, red hair, and a pe · [source](https://civitai.com/models/946543?modelVersionId=1059763)

**Anima**
- `draco-malfoid-malfoy-redteneri-genderswap-anima` — `femdraco, 1girl, blonde hair, long hair, asymmetrical bangs, parted ha`, `hogwarts school uniform, black robe, grey sweater, collared shirt, gre` · strength not stated · 3,480 dl · Based on Redteneri's Genderswap Draco Prompts: femdraco, 1girl, pale blonde hair, long hair, asymmet · [source](https://civitai.com/models/2967285?modelVersionId=3362156)
- `taimanin-rpgx-character-collection-concept-anima` — `1girl, white background, character name, character profile, multi-fram`, `((TITLE TEXT:2,"***Character Name***", ***Character Name***))` · strength not stated · 1,535 dl · --SAMPLE <LORA>->Base->CommonWard->Character-- --------------------------------------  <lora:Taimani · [source](https://civitai.com/models/556011?modelVersionId=3051237)
- `misty-pokemon-anima` **[HF repo only - needs adding to Graydient]** — `Misty`, `misty, 1girl, solo, orange hair, side ponytail, suspenders, shorts, cr` · strength `1.00 – 1.20` (stated) · 736 dl · Misty Anima LoRA — Pokémon Anime Style A high-quality anime-style LoRA of Misty, the iconic water-ty · [source](https://civitai.com/models/2656623?modelVersionId=2983089)
- `red-sonja-l-vpred-ponyxl-anima-2` **[HF repo only - needs adding to Graydient]** — `rsonjadg,`, `long hair, red hair, green eyes,`, `fur trim, long cape, fur cape,`, `scale-mail bikini, tarnished metal,fingerless gloves, pauldrons, chain` · strength `0.8 - 0.9` (stated) · 461 dl · ⚔️ Red Sonja 🔥  V2, and this one was about getting her face right. ⚔️ Scale mail, red hair, and a pe · [source](https://civitai.com/models/946543?modelVersionId=3073032)

**Krea2 (detailed-krea2)**
- `alt-girl-e-girl-krea2` — trigger not stated · strength not stated · 9,378 dl · Trigger word AltGirl · [source](https://civitai.com/models/2274840?modelVersionId=3198266)
- `realisitc-good-girl-krea2` — `rggl` · strength `1-1.25` (stated) · 5,505 dl · (0, 0.25, 0.5, 0.75, 1, 1.25 in lora strength) Hello friends! Let the beautiful girls out! Things To · [source](https://civitai.com/models/2898581?modelVersionId=3277262)
- `yena-gorgeous-korean-girl-krea2` **[HF repo only - needs adding to Graydient]** — `Yena` · strength not stated · 1,376 dl · sample images are illustrations , the model is realistic (FLUX) · [source](https://civitai.com/models/2091305?modelVersionId=3198169)
- `sumin-insadong-charm-v2-krea2` **[HF repo only - needs adding to Graydient]** — `Sumin`, `asian female` · strength not stated · 1,289 dl · Soft, doll-like features paired with a bratty, confident streak. Krea2 V2 Update : Fixed the acciden · [source](https://civitai.com/models/2926616?modelVersionId=3354625)

**MOSS (Moss Image / kromoss)**
- `luisap-nsfw-tweak-moss` — trigger not stated · strength not stated · 2,092 dl · There no exactly a important use of this lora it's just some custom selection of data that give a su · [source](https://civitai.com/models/3016687?modelVersionId=3424542)
- `malfoid-genderbent-draco-malfoy-meme-chara-moss` — `M4lfoid` · strength not stated · 1,454 dl · Krea 2 and MOSS character LoRA for Malfoid (Genderbent Draco Malfoy). How to use Trigger word: M4lfo · [source](https://civitai.com/models/3021116?modelVersionId=3435645)
- `sumin-insadong-charm-moss` **[HF repo only - needs adding to Graydient]** — `Sumin`, `asian woman` · strength not stated · 722 dl · Soft, doll-like features paired with a bratty, confident streak. Krea2 V2 Update : Fixed the acciden · [source](https://civitai.com/models/2926616?modelVersionId=3425020)
- `artificial-girl-model-series-for-zib-zit-f-moss` **[HF repo only - needs adding to Graydient]** — `she is fmmmix,18岁的东亚清纯女模特, 脱俗的小巧面孔,妆容精致。` · strength not stated · 409 dl · Please leave a review if you like this lora！ 既不美，又何用？重要的是融合了身体，full body！ If beauty it doth lack, wh · [source](https://civitai.com/models/1495073?modelVersionId=3448693)

- Suggest ingest: [NSFW MASTER](https://civitai.com/models/667086) (krea2, 236,423 dl) — trigger not stated · strength `0.8` (stated) — **downloads 236423 >= 2x best available (9378) in same family+category**
- Suggest ingest: [All Disney Princess XL LoRA Model from Ralph Breaks the Internet](https://civitai.com/models/212532) (illustrious, 209,305 dl) — trigger not stated · strength not stated — **downloads 209305 >= 2x best available (13616) in same family+category**
- Suggest ingest: [NiceGirls UltraReal](https://civitai.com/models/1862761) (anima, 161,022 dl) — trigger not stated · strength `0.6-0.8` (stated) — **downloads 161022 >= 2x best available (3480) in same family+category**

### 11. Lighting and atmosphere

Describe a single motivated light source in prose too.

**Illustrious / NoobAI (Illustrious-XL based)**
- `rei-ayanami-neon-genesis-evangelion-ill` — `1girl,blue hair,red eyes,short hair,bangs,pale skin,hair between eyes`, `tokyo-3 school uniform,school uniform,black socks,socks,ribbon,white f`, `plugsuit,bodysuit,white bodysuit,breasts,interface headset,medium brea`, `plugsuit,bodysuit,black bodysuit,interface headset,breasts,small breas` · strength not stated · 2,200 dl · Rei Ayanami from EVA Anima Trigger Word: Rei_Anima Suggested Prompts: Appearance: 1girl,blue hair,re · [source](https://civitai.com/models/1711753?modelVersionId=1937061)
- `maya-ibuki-neon-genesis-evangelion-ill` — `Maya_Ibuki`, `hat, uniform, black hair, beret, boots, black footwear, black eyes, mi`, `1girl, uniform, brown hair, short hair, pantyhose, military uniform, b` · strength not stated · 1,222 dl · Maya Ibuki from EVA Tragger word: Maya_Ibuki Outfit 1: 1girl, uniform, brown hair, short hair, panty · [source](https://civitai.com/models/1613043?modelVersionId=1825441)
- `sonming-gangnam-glow-ill` **[HF repo only - needs adding to Graydient]** — `M3L0DY`, `Korean female` · strength not stated · 216 dl · Contemporary Korean beauty with a luxury editorial edge. Help me creating more models , add a few ra · [source](https://civitai.com/models/2789818?modelVersionId=3143763)
- `il-houjou-chikara-shadow-and-shadow-ill` **[HF repo only - needs adding to Graydient]** — `w-sdw,`, `houjou chikara,`, `green eyes,long hair,brown hair,`, `penis,` · strength not stated · 203 dl · Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残して、すべて削除する予定なので、必要 · [source](https://civitai.com/models/1629624?modelVersionId=1844472)

**Pony (Pony Diffusion XL)**
- `starlight-the-boys-comic-pony` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 95 dl · [source](https://civitai.com/models/1153196?modelVersionId=1297098)
- `shania-shadow-hearts-pony` **[HF repo only - needs adding to Graydient]** — `shsha` · strength not stated · 45 dl · shania - I didn't do any of her transformation stuff · [source](https://civitai.com/models/2528960?modelVersionId=2842282)

**Anima**
- `vixon-s-styles-gothic-neon-anima` — `g0thic n30n, neon lights, glowing` · strength not stated · 5,773 dl · the OG dataset now brought to anima! Hey guys! Hope you love using this new LoRA as much as I loved  · [source](https://civitai.com/models/888231?modelVersionId=3022620)
- `vixon-s-styles-gothic-neon-anima-2` — `cityscape`, `@g0thic, neon, glowing, neon lights, gothic` · strength not stated · 2,355 dl · the OG dataset now brought to anima! Hey guys! Hope you love using this new LoRA as much as I loved  · [source](https://civitai.com/models/888231?modelVersionId=2934771)
- `sonming-gangnam-glow-anima` **[HF repo only - needs adding to Graydient]** — `M3L0DY`, `korean female` · strength not stated · 229 dl · Contemporary Korean beauty with a luxury editorial edge. Help me creating more models , add a few ra · [source](https://civitai.com/models/2789818?modelVersionId=3292741)
- `3-in-1-ye-shunguang-default-touch-of-dawnl-anima` **[HF repo only - needs adding to Graydient]** — `ye shunguang,red eyes,leg tattoo,brown tail,fox tail,animal ears,long `, `ye shunguang (enlightened state),long hair,red eyes,animal ears,very l`, `ye shunguang (touch of dawnlight),long hair,shirt,large breasts,skirt,` · strength not stated · 137 dl · 本模型为《绝区零》（Zenless Zone Zero）角色叶瞬光的 3-in-1 整合版 LoRA，完整收录了她的三种经典造型： 默认形态（Default）：云岿山弟子常服造型。 「明心境」形态（E · [source](https://civitai.com/models/3057134?modelVersionId=3477978)

**Krea2 (detailed-krea2)**
- `neon-vhs-dreams-krea2` — trigger not stated · strength `0.8–1.0` (stated) · 1,189 dl · ☕ Like my work? Feel free to support me on Ko-fi: https://ko-fi.com/granddyser Thanks! 🙏 Neon VHS Dr · [source](https://civitai.com/models/2987989?modelVersionId=3387832)
- `fleshlight_000006750` — `fleshlight` · strength not stated · 992 dl · Man masturbating with a fleshlight. Training captions include the following (but does not always wor · [source](https://civitai.com/models/2766256?modelVersionId=3113736)
- `sonming-gangnam-glow-krea2` **[HF repo only - needs adding to Graydient]** — `M3L0DY`, `Korean female` · strength not stated · 1,217 dl · Contemporary Korean beauty with a luxury editorial edge. Help me creating more models , add a few ra · [source](https://civitai.com/models/2789818?modelVersionId=3154055)
- `saba-linen-and-light-krea2` **[HF repo only - needs adding to Graydient]** — `Saba` · strength not stated · 238 dl · A curvy, athletic build carried with quiet, natural confidence. · [source](https://civitai.com/models/2955337?modelVersionId=3354588)

**MOSS (Moss Image / kromoss)**
- `better-light-shadow-moss` — trigger not stated · strength not stated · 774 dl · Lived-in home interiors with bookshelves, plants and worn wood, lit through window lattices, shutter · [source](https://civitai.com/models/3039481?modelVersionId=3454405)
- `realistic-night-outdoor-photo-real-streetl-moss` — trigger not stated · strength not stated · 363 dl · Photos taken outdoors at night: bus stops, street food stalls, canal railings, parking lots, rooftop · [source](https://civitai.com/models/3048122?modelVersionId=3465868)
- `living-cocksleeve-living-fleshlight-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · no source link

- Suggest ingest: [S1 Dramatic Lighting](https://civitai.com/models/661736) (illustrious, 63,463 dl) — `s1_dram` · strength not stated — **downloads 63463 >= 2x best available (3749) in same family+category**
- Suggest ingest: [Smooth Lighting Enhancer (NoobAI/Illustrious)](https://civitai.com/models/1204179) (illustrious, 24,842 dl) — trigger not stated · strength `0.5` (stated) — **downloads 24842 >= 2x best available (3749) in same family+category**
- Suggest ingest: [Luke's Neon Clothing and Accessories (Illustrious + Flux + Pony + 1.5 ](https://civitai.com/models/422657) (sdxl, 22,996 dl) — `glowing-neon-colour-clothing`, `blue, green, pink, orange, red, yellow, purple`, `skirt, jacket, shirt, tank top, shorts, hijab, pants, thighhighs, biki` · strength `0.5-0.7` (stated) — **no Graydient LoRA in this family+category**

### 12. Detail / aesthetic / stabilizer enhancers

Use at most one; start low and raise only if the image gets soft.

**Illustrious / NoobAI (Illustrious-XL based)**
- `add-micro-details-concept-ill-2` — `addmicrodetails` · strength not stated · 17,180 dl · Recommended settings: Steps: 25-40 CFG scale: 5-7 Strength – Varies (Sometimes it's hard to tell whi · [source](https://civitai.com/models/1377820?modelVersionId=2832991)
- `hentai-studio-quality-illustriousxl-zimage-ill` — `hentai_studio_quality, shiny skin` · strength `0.8` (stated) · 12,347 dl · Moss version: weight between [0.8,1], best at 1 prompt : hentai_studio_quality, shiny skin Krea 2 ve · [source](https://civitai.com/models/1459030?modelVersionId=1649913)
- `yuto-clean-tomboy-aesthetic-ill` **[HF repo only - needs adding to Graydient]** — `Yutosenpai` · strength not stated · 153 dl · Balanced between masculine edge and feminine elegance , perfect for minimal and modern scenes · [source](https://civitai.com/models/2281454?modelVersionId=3065218)
- `bimbocore-aesthetic-fashion-style-ill` **[HF repo only - needs adding to Graydient]** — `bimbocore, (pink theme), blushing, full face blushing, heavy makeup, e` · strength not stated · 70 dl · Generates images and outfits in the bimbocore aesthetic/style. · [source](https://civitai.com/models/1676822?modelVersionId=3482243)

**SDXL**
- `trendcraft-the-peoples-style-detailer-base-xl` — trigger not stated · strength not stated · 1,779 dl · Image sources include only Illustrious and NoobAI models. No realistic content. No X or higher rated · [source](https://civitai.com/models/1390819?modelVersionId=1768080)
- `zoda-nsfw-detailer-xl` — trigger not stated · strength `0.5 - 1.0` (stated) · 1,373 dl · v3_illustrious have 2 files: zoda_v3_illu_hires.safetensors (435MB, Hi-Res version , default option) · [source](https://civitai.com/models/1879987?modelVersionId=2137316)
- `yuto-clean-tomboy-aesthetic-xl` **[HF repo only - needs adding to Graydient]** — `Yutosenpai` · strength not stated · 149 dl · Balanced between masculine edge and feminine elegance , perfect for minimal and modern scenes · [source](https://civitai.com/models/2281454?modelVersionId=2568960)

**Pony (Pony Diffusion XL)**
- `trendcraft-the-peoples-style-detailer-xl-b-pony` — trigger not stated · strength not stated · 2,847 dl · V2.0 new tagging method used · [source](https://civitai.com/models/1378661?modelVersionId=1557746)
- `add-micro-details-concept-pony-3` — `addmicrodetails` · strength not stated · 2,703 dl · Recommended settings: Steps: 25-40 CFG scale: 5-7 Strength – Varies (Sometimes it's hard to tell whi · [source](https://civitai.com/models/1377820?modelVersionId=1961984)

**Anima**
- `hentai-studio-quality-illustriousxl-zimage-anima` — `hentai_studio_quality, shiny skin,` · strength `0.8` (stated) · 12,234 dl · Moss version: weight between [0.8,1], best at 1 prompt : hentai_studio_quality, shiny skin Krea 2 ve · [source](https://civitai.com/models/1459030?modelVersionId=2814440)
- `zoda-nsfw-detailer-anima` — trigger not stated · strength `0.5 - 1.0` (stated) · 8,276 dl · v3_illustrious have 2 files: zoda_v3_illu_hires.safetensors (435MB, Hi-Res version , default option) · [source](https://civitai.com/models/1879987?modelVersionId=3130764)
- `enhanced-environment-urban-alley-ee-50-anima` **[HF repo only - needs adding to Graydient]** — `intricate environment` · strength not stated · 231 dl · Tag: intricate environment This LORA is for enhancing the environment in a genetated image · [source](https://civitai.com/models/3050302?modelVersionId=3468747)
- `enhanced-environment-dental-clinic-ee-65-anima` **[HF repo only - needs adding to Graydient]** — `intricate environment` · strength not stated · 146 dl · Tag: intricate environment This LORA is for enhancing the environment in a genetated image · [source](https://civitai.com/models/3064657?modelVersionId=3488990)

**Krea2 (detailed-krea2)**
- `realism-enhancer-krea2` — trigger not stated · strength not stated · 16,530 dl · Free ComfyUI workflows, Runpod templates, and guides: 👉 hearmemanai.com For more LoRAs and updates,  · [source](https://civitai.com/models/2727284?modelVersionId=3065628)
- `Emotions V1` — `Detailed Emotions and Expressions` · strength not stated · 10,258 dl · LEAVE A TIP IF YOU LIKE IT, I AM OUT OF BUZZ!! What it does: - Detailed and mostly accurate emotions · [source](https://civitai.com/models/2829908?modelVersionId=3193133)
- `yuto-clean-tomboy-aesthetic-krea2` **[HF repo only - needs adding to Graydient]** — `Yuto` · strength not stated · 358 dl · Balanced between masculine edge and feminine elegance , perfect for minimal and modern scenes · [source](https://civitai.com/models/2281454?modelVersionId=3170235)
- `marissa-pure-aesthetic-energy-krea2` **[HF repo only - needs adding to Graydient]** — `Marissa` · strength not stated · 243 dl · Modern, stylish, and quietly sexy · [source](https://civitai.com/models/2178558?modelVersionId=3140963)

**MOSS (Moss Image / kromoss)**
- `realism-enhancer-moss` — trigger not stated · strength `1` (stated) · 7,118 dl · Realism Enhancer is a full LoRA, not a slider. It was trained exclusively on high quality, 2048px pl · [source](https://civitai.com/models/3023438?modelVersionId=3433342)
- `pornmaster-moss-detail-slider-xl` — trigger not stated · strength not stated · 4,239 dl · 模型介紹為中英雙語，中文使用者可以關閉翻譯。 PornMaster 色情大師 Moss Lora權重: -6 to +8 使用正面lora權重時增加增細節，使用負面lora權重時降低細節。 LoRA  · [source](https://civitai.com/models/3010274?modelVersionId=3416145)

- Suggest ingest: [Detail Tweaker XL](https://civitai.com/models/122359) (sdxl, 465,671 dl) — trigger not stated · strength not stated — **downloads 465671 >= 2x best available (1779) in same family+category**
- Suggest ingest: [Realistic Skin Texture style (Detailed Skin) XL + SD1.5 + F1D + Pony +](https://civitai.com/models/580857) (illustrious, 195,529 dl) — `sharp`, `detailed`, `cinematic style`, `cinematic photography style` · strength not stated — **downloads 195529 >= 2x best available (17180) in same family+category**
- Suggest ingest: [Stabilizer IL/NAI/CK](https://civitai.com/models/971952) (illustrious, 161,491 dl) — trigger not stated · strength not stated — **downloads 161491 >= 2x best available (17180) in same family+category**

### 13. Turbo, distill and speed LoRAs

Only on a matching fast/turbo workflow; never stack with a full-step look at high strength.

**Illustrious / NoobAI (Illustrious-XL based)**
- `hentai-studio-quality-illustriousxl-zimage-ill` — `hentai_studio_quality, shiny skin` · strength `0.8` (stated) · 12,347 dl · Moss version: weight between [0.8,1], best at 1 prompt : hentai_studio_quality, shiny skin Krea 2 ve · [source](https://civitai.com/models/1459030?modelVersionId=1649913)
- `hyper-huge-gape-xl` — `HyperAGapeQuiron`, `extreme anal gape`, `extreme gape` · strength `0.7 - 1.5` (stated) · 4,602 dl · 👑 Hyper A Gape Diffusion - Illustrious - LORA 👑 ⚙️🔧Model base: Illustrious ✅ ✔️ 💬 This LORA is capab · [source](https://civitai.com/models/109087?modelVersionId=1632779)
- `hyper-cumfilled-balls-v1-v2-ill` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 41 dl · im still working on this lora. if your able too get a better out put for a image plz share with me s · [source](https://civitai.com/models/3065263?modelVersionId=3490319)
- `hyper-cumfilled-balls-v1-ill` **[HF repo only - needs adding to Graydient]** — `hyper_cumfilled_balls,` · strength not stated · 23 dl · im still working on this lora. if your able too get a better out put for a image plz share with me s · [source](https://civitai.com/models/3065263?modelVersionId=3489883)

**SDXL**
- `hyperpregnant-hyperpregnancy-il-sd-xl` — `hyperpregnant, huge belly` · strength not stated · 110 dl · Makes characters extremely pregnant, have fun! · [source](https://civitai.com/models/1703222?modelVersionId=1927565)

**Pony (Pony Diffusion XL)**
- `hyper-huge-gape-diffusion-sd1-5-pony` — `hugeAnusGapeQuiron`, `anal gape`, `hyper anus gape`, `gaping` · strength `0.7 - 1.5` (stated) · 5,757 dl · 👑 Hyper A Gape Diffusion - Illustrious - LORA 👑 ⚙️🔧Model base: Illustrious ✅ ✔️ 💬 This LORA is capab · [source](https://civitai.com/models/109087?modelVersionId=1006302)
- `Kissing Fetish Hyperlips Kissing Concept LoRA - v1.0 - Kissing_Fetish__Hyperlips_Kissing_Concept_LoRA-000039` — `Kissing Fetish, Hyperlips Kiss, Forced Kiss, Femdom, 1girl, 1boy,` · strength not stated · 1,183 dl · [source](https://civitai.com/models/1162938?modelVersionId=1308166)

**Anima**
- `hentai-studio-quality-illustriousxl-zimage-anima` — `hentai_studio_quality, shiny skin,` · strength `0.8` (stated) · 12,234 dl · Moss version: weight between [0.8,1], best at 1 prompt : hentai_studio_quality, shiny skin Krea 2 ve · [source](https://civitai.com/models/1459030?modelVersionId=2814440)
- `2-9b-turbo-remapped-anima` — trigger not stated · strength not stated · 3,853 dl · Turbo LoRA for Anima-2.9 if you're having problems with the OG lora. It's just a temporary solution  · [source](https://civitai.com/models/2857451?modelVersionId=3227488)

**Krea2 (detailed-krea2)**
- `hyperdetailed-colored-pencil-krea2` — `ArsMJStyle, Colored pencil hyperdetailed realism,` · strength `1.2` (stated) · 3,656 dl · A LoRA inspired by one of my favourite styles of hyperdetailed colored pencil illustrations. This st · [source](https://civitai.com/models/1155749?modelVersionId=3113897)
- `god-tier-tits-zimage-turbo-flux-ill-krea2` — `GodTierTits` · strength `1.0` (stated) · 2,021 dl · Krea2 added using v1.1 dataset! ZiT added using v1.1 dataset! This one can handle strengths up to th · [source](https://civitai.com/models/961829?modelVersionId=3312813)

**MOSS (Moss Image / kromoss)**
- `turbo-loras-moss` — trigger not stated · strength not stated · 11,500 dl · I'll be uploading different Moss Image Turbo LoRAs I use here and crediting the original creators. I · [source](https://civitai.com/models/3006599?modelVersionId=3414934)
- `hentai-studio-quality-illustriousxl-zimage-moss` — `hentai_studio_quality, shiny skin,` · strength `0.8` (stated) · 2,393 dl · Moss version: weight between [0.8,1], best at 1 prompt : hentai_studio_quality, shiny skin Krea 2 ve · [source](https://civitai.com/models/1459030?modelVersionId=3420914)

- Suggest ingest: [LCM-LoRA Weights - Stable Diffusion Acceleration Module](https://civitai.com/models/195519) (sdxl, 78,879 dl) — trigger not stated · strength not stated — **downloads 78879 >= 2x best available (369) in same family+category**
- Suggest ingest: [SDXL Lightning LoRAs](https://civitai.com/models/350450) (sdxl, 72,507 dl) — trigger not stated · strength not stated — **downloads 72507 >= 2x best available (369) in same family+category**
- Suggest ingest: [Cosmos-Predict2.5-2B base distilled extracted DMD2 LoRA](https://civitai.com/models/2466415) (anima, 8,110 dl) — trigger not stated · strength not stated — **utility (distill) with no available equivalent**

### 14. Sliders (weight, size, expression, realism)

Sliders usually accept negative strengths; the source page states the range. Age sliders are excluded from this KB.

**Illustrious / NoobAI (Illustrious-XL based)**
- `large_areolae_addift` — `large areolae` · strength not stated · 10,181 dl · Areolae size slider · [source](https://civitai.com/models/1384966?modelVersionId=1565020)
- `long_nipples_addift_v2` — `long nipples` · strength not stated · 6,613 dl · Nipple length slider · [source](https://civitai.com/models/1384979?modelVersionId=1771546)
- `oval-face-slider-ill` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 2,386 dl · Try size: 768 x 1024 or 768 x 1280 Weights: -2.0~2.0 (Recommendation: -1.0~1.0) Clip skip: 2 Note: T · [source](https://civitai.com/models/2306335?modelVersionId=2594946)

**SDXL**
- `thick-xl-thin-thick-body-build-slider-xl` — trigger not stated · strength not stated · 369 dl · [source](https://civitai.com/models/2893137?modelVersionId=3271132)
- `bewbs-breast-size-slider-xl` — trigger not stated · strength not stated · 265 dl · [source](https://civitai.com/models/2947454?modelVersionId=3337780)

**Pony (Pony Diffusion XL)**
- `abs-slider-pony` — trigger not stated · strength `0 to 2` (stated) · 867 dl · Recommended negative prompt: lowres, bad quality, worst quality, bad anatomy, jpeg artifacts, signat · [source](https://civitai.com/models/2513137?modelVersionId=2879098)
- `muscle-slider-pony` — trigger not stated · strength `0 to 2` (stated) · 589 dl · Recommended negative prompt: lowres, bad quality, worst quality, bad anatomy, jpeg artifacts, signat · [source](https://civitai.com/models/2518673?modelVersionId=2881011)

**Anima**
- `Breasts slider - Anima - Breasts_Size_SliderAnima6` — trigger not stated · strength not stated · 13,445 dl · Recommended negative prompt: lowres, bad quality, worst quality, bad anatomy, jpeg artifacts, signat · [source](https://civitai.com/models/2100839?modelVersionId=2974098)
- `Mature slider - Anima - MatureFemaleSliderAnima` — trigger not stated · strength not stated · 11,760 dl · Recommended negative prompt: lowres, bad quality, worst quality, bad anatomy, jpeg artifacts, signat · [source](https://civitai.com/models/2118055?modelVersionId=2979797)
- `oval-face-slider-anima` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 587 dl · Try size: 768 x 1024 or 768 x 1280 Weights: -2.0~2.0 (Recommendation: -1.0~1.0) Clip skip: 2 Note: T · [source](https://civitai.com/models/2306335?modelVersionId=3478574)
- `skin-tone-slider-anti-pale-anima` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 133 dl · between -1[anti-pale] and +1[pale]. · [source](https://civitai.com/models/3065646?modelVersionId=3490428)

**Krea2 (detailed-krea2)**
- `penis-size-krea2` — `penis-size-krea2` · strength not stated · 21,904 dl · https://wallofthieves.com/  Krea 2 - V2 V2 is here, and it is MUCH better then V1. Improvements: - M · [source](https://civitai.com/models/2687793?modelVersionId=3154138)
- `pornmaster-age-slider-krea2` — `pornmaster age slider krea2` · strength not stated · 16,394 dl · 模型介紹為中英雙語，中文使用者可以關閉翻譯。 PornMaster 色情大師-Krea2 V1: 權重-9 to +9 lora權重:+9 to -? 如果要增強老年人的效果可以寫上:皮膚有許多皺紋。 · [source](https://civitai.com/models/2772293?modelVersionId=3121449)
- `lips-size-slider-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength `0 to 2` (stated) · 437 dl · Recommended negative prompt: lowres, bad quality, worst quality, bad anatomy, jpeg artifacts, signat · [source](https://civitai.com/models/2533131?modelVersionId=3467403)

**MOSS (Moss Image / kromoss)**
- `pornmaster-moss-realism-slider-xl` — trigger not stated · strength `2` (stated) · 5,479 dl · 模型介紹為中英雙語，中文使用者可以關閉翻譯。 PornMaster 色情大師 Moss Lora權重: -2 to +4.5 使用正面lora權重時增加增真實感，使用負面lora權重時增加2d感。 L · [source](https://civitai.com/models/3010059?modelVersionId=3415845)
- `pornmaster-moss-detail-slider-xl` — trigger not stated · strength not stated · 4,239 dl · 模型介紹為中英雙語，中文使用者可以關閉翻譯。 PornMaster 色情大師 Moss Lora權重: -6 to +8 使用正面lora權重時增加增細節，使用負面lora權重時降低細節。 LoRA  · [source](https://civitai.com/models/3010274?modelVersionId=3416145)
- `penis-size-slider-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 925 dl · A simple small Lora, casting minimal effect on character, composition or style. Effective range -4/+ · [source](https://civitai.com/models/3063479?modelVersionId=3487329)
- `oval-face-slider-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 741 dl · Try size: 768 x 1024 or 768 x 1280 Weights: -2.0~2.0 (Recommendation: -1.0~1.0) Clip skip: 2 Note: T · [source](https://civitai.com/models/2306335?modelVersionId=3481228)

- Suggest ingest: [Penis Size Slider - Pony/Illustrious](https://civitai.com/models/465379) (illustrious, 123,867 dl) — `Futanari` · strength not stated — **downloads 123867 >= 2x best available (12347) in same family+category**
- Suggest ingest: [Breast Size Slider - Pony / Illustrious](https://civitai.com/models/481016) (illustrious, 104,242 dl) — trigger not stated · strength not stated — **downloads 104242 >= 2x best available (12347) in same family+category**
- Suggest ingest: [extremely detailed (no trigger) - sliders.ntcai.xyz](https://civitai.com/models/229213) (sdxl, 102,055 dl) — `extremely detailed` · strength not stated — **downloads 102055 >= 2x best available (369) in same family+category**

### 15. Breasts, nipples and chest anatomy

Use an anatomy LoRA only if the base model draws the area poorly.

**Illustrious / NoobAI (Illustrious-XL based)**
- `grabbing-breasts-ill` — `grabbing breasts` · strength not stated · 10,744 dl · The strength of Lora is recommended to be around 0.8. · [source](https://civitai.com/models/630699?modelVersionId=1389783)
- `breasts-squeeze-xl-ill` — `breasts squeeze, breasts, cleavage` · strength not stated · 3,341 dl · The strength of Lora is recommended to be around 1.0. · [source](https://civitai.com/models/849396?modelVersionId=961201)
- `tentacles-breast-sucking-x-ray-illustrious-ill` **[HF repo only - needs adding to Graydient]** — `tbsxray` · strength not stated · 2,730 dl · It was supposed to be a LoRA where you could see inside the suckling tentacles... but it turned out  · [source](https://civitai.com/models/1549192?modelVersionId=1752926)
- `bimbos-huge-fake-lips-breasts-ill` **[HF repo only - needs adding to Graydient]** — `lip filler`, `fake lips`, `huge lips`, `big lips` · strength not stated · 1,677 dl · make real looking, ridiculously big lips/bimbos with lip filler, fake breasts, makeup, accessories a · [source](https://civitai.com/models/2117714?modelVersionId=2395662)

**SDXL**
- `ski-slope-breasts-mh3-ani-kr2-zit-f1d-pny-xl` — `SteepSlopeTiddies`, `large swooping breasts`, `medium swooping breasts`, `small swooping breasts` · strength `1.10` (stated) · 2,620 dl · Moss XXL / MH3 XXL / Ani XXL / Krea2 XXL / ZiT XXL / ZiT 1.2 / F1D XXL / F1D 1.2 / PNY 1.2 / ILL 1.2 · [source](https://civitai.com/models/942483?modelVersionId=1642144)
- `flat-chest-xl` — `flat body` · strength `1.0` (stated) · 605 dl · Updated dataset  Tags - flatties, flat-chest, flat, chest, petite, nipples, solo, 1girl, nude, navel · [source](https://civitai.com/models/2240675?modelVersionId=3145094)
- `make-em-thicc-bustyfier-xl` **[HF repo only - needs adding to Graydient]** — `bustylora` · strength not stated · 422 dl · Flux Model is trained on 1000 images of diverse thicc and busty women. about 50/50 mix of amateur an · [source](https://civitai.com/models/550708?modelVersionId=612863)

**Pony (Pony Diffusion XL)**
- `grabbing-breasts-pony` — `grabbing breasts` · strength not stated · 7,694 dl · The strength of Lora is recommended to be around 0.8. · [source](https://civitai.com/models/630699?modelVersionId=705069)
- `small-saggy-breasts-pony` — trigger not stated · strength not stated · 3,700 dl · [source](https://civitai.com/models/704319?modelVersionId=947120)
- `make-em-thicc-bustyfier-pony` **[HF repo only - needs adding to Graydient]** — `bustylora` · strength not stated · 622 dl · Flux Model is trained on 1000 images of diverse thicc and busty women. about 50/50 mix of amateur an · [source](https://civitai.com/models/550708?modelVersionId=612811)
- `bimbos-huge-fake-lips-breasts-pony` **[HF repo only - needs adding to Graydient]** — `lip filler`, `fake lips`, `big lips`, `huge lips` · strength not stated · 444 dl · make real looking, ridiculously big lips/bimbos with lip filler, fake breasts, makeup, accessories a · [source](https://civitai.com/models/2117714?modelVersionId=2395641)

**Anima**
- `nipple-anima-2` — `nipples` · strength `0.6–0.8` (stated) · 7,807 dl · [MOSS] The usage is the same as Anima. Forge Neo: The effect of Adetailer is a bit weak. Turbo: It m · [source](https://civitai.com/models/2385403?modelVersionId=3036905)
- `grabbing-breasts-anima` — `grabbing breasts` · strength not stated · 3,829 dl · The strength of Lora is recommended to be around 0.8. · [source](https://civitai.com/models/630699?modelVersionId=2933804)
- `tentacle-infested-breasts-womb-il-anima` **[HF repo only - needs adding to Graydient]** — `breast infested with tentacles, breast-x-ray`, `womb infested with tentacles, x-ray` · strength `0.1-0.6` (stated) · 570 dl · This LoRA is for hentai-style tentacles filling a character's breasts and/or womb. Still 50% body ho · [source](https://civitai.com/models/3014736?modelVersionId=3425499)
- `tentacle-breast-coiling-concept-for-anima` **[HF repo only - needs adding to Graydient]** — `tentacle breasts coiling` · strength not stated · 446 dl · 触手缠胸概念，不影响画风 素材来源于各路触手本子，可能码比较厚，若受到影响，请自行搭配uncensored lora使用 这是初尝试，后续会详细区分缠胸的各类情形并以提示词控制 A concept f · [source](https://civitai.com/models/3061233?modelVersionId=3484014)

**Krea2 (detailed-krea2)**
- `breasts-helper-v1-krea2` — `HMBreasts` · strength `0.9` (stated) · 7,142 dl · Free ComfyUI workflows, Runpod templates, and guides: 👉 hearmemanai.com For more LoRAs and updates,  · [source](https://civitai.com/models/2740401?modelVersionId=3081828)
- `ski-slope-breasts-mh3-ani-kr2-zit-f1d-pny-krea2` — `SteepSlopeTiddies` · strength `1.10` (stated) · 6,701 dl · Moss XXL / MH3 XXL / Ani XXL / Krea2 XXL / ZiT XXL / ZiT 1.2 / F1D XXL / F1D 1.2 / PNY 1.2 / ILL 1.2 · [source](https://civitai.com/models/942483?modelVersionId=3112303)
- `anatomy-bot-5000-advanced-pussy-breasts-an-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 1,404 dl · Background I've been working on creating what I hope is the most flexible anatomy lora for Krea2 , a · [source](https://civitai.com/models/3061638?modelVersionId=3484600)
- `make-em-thicc-bustyfier-krea2` **[HF repo only - needs adding to Graydient]** — `chubby`, `busty`, `curvy`, `voluptuous` · strength not stated · 871 dl · Flux Model is trained on 1000 images of diverse thicc and busty women. about 50/50 mix of amateur an · [source](https://civitai.com/models/550708?modelVersionId=3290324)

**MOSS (Moss Image / kromoss)**
- `tiny-tits-small-breasts-v0297-krea2` — `tyneetitpn` · strength `1.15` (stated) · 10,662 dl · MOSS Small breasts puffy nipples Best strength for me was around 1.15.  Trigger: tyneetitspn Some sa · [source](https://civitai.com/models/2733121?modelVersionId=3440297)
- `moss-natural-breasts-xl` — trigger not stated · strength `0.8–1.0` (stated) · 2,420 dl · Natural Breasts — for MOSS Image A small, focused LoRA for natural breast shape on MOSS-Image. It do · [source](https://civitai.com/models/3010783?modelVersionId=3416833)
- `flat-chest-no-face-change-moss` **[HF repo only - needs adding to Graydient]** — `flatch`, `flat chest` · strength not stated · 295 dl · Flat chest LORA for MOSS. No face change. Trigger word: flatch, flat chest · [source](https://civitai.com/models/3068746?modelVersionId=3494752)
- `dark-nipple-dark-pussy-style-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 272 dl · meke your character have dark nipple and pussy · [source](https://civitai.com/models/3061287?modelVersionId=3484107)

- Suggest ingest: [[Flux/Pony] Perfect Full Round Breasts & Slim Waist](https://civitai.com/models/61099) (pony, 143,865 dl) — `busty breasts` · strength not stated — **downloads 143865 >= 2x best available (11319) in same family+category**
- Suggest ingest: [Sagging Breasts](https://civitai.com/models/139131) (illustrious, 89,056 dl) — `sagging breasts`, `breasts apart` · strength `1.0` (stated) — **downloads 89056 >= 2x best available (10931) in same family+category**
- Suggest ingest: [PornMaster-颜射，內射，精液滴下，精液，肛交後，做愛後-bukkake,creampie,cumdrip,cum,after an](https://civitai.com/models/96933) (illustrious, 77,853 dl) — `(realistic, real skin:1.2)`, `cum, bukkake, cum on her face`, `cum on glasses`, `creampie, cum in ass, cum in pussy, cum on crotch` · strength not stated — **downloads 77853 >= 2x best available (38542) in same family+category**

### 16. Penis, scrotum and futa anatomy

**Illustrious / NoobAI (Illustrious-XL based)**
- `penis-size-difference-ill` — `PSDER, penis size difference, penis, (2boys:1.7), 1girl,  small penis,` · strength `0.6-1.0` (stated) · 8,863 dl · So this is a Lora for pictures, there a girl have two choices but we all know the answer. Activation · [source](https://civitai.com/models/475453?modelVersionId=1245271)
- `Small Penis - Feminization - SPH - Illustrious - cute_v1.5` — `cute_penis` · strength not stated · 7,251 dl · Twice the gurls and even daintier bits! I've updated the first concept model I created. I incorporat · [source](https://civitai.com/models/1514972?modelVersionId=1738881)
- `il-foreskin-play-ill` **[HF repo only - needs adding to Graydient]** — `lv_fs,`, `foreskin,` · strength not stated · 1,215 dl · Dear Non-Japanese speakers, Please right click to translate. "It´s so hard to run away she´s a virgi · [source](https://civitai.com/models/1411186?modelVersionId=1595287)
- `tentacle-dick-latch-anm-il-ill` **[HF repo only - needs adding to Graydient]** — `dick latch`, `x-ray` · strength not stated · 1,029 dl · Newest addition to the tentacle latch series - tentacle dick latch. Similar to Dick Eating Monster / · [source](https://civitai.com/models/2185392?modelVersionId=2460675)

**SDXL**
- `futanari-pegging-male-hassaku-v1-xl` — `Futa_Pegging_Male`, `futa on male, futa pegging male, anal sex,` · strength not stated · 2,769 dl · [source](https://civitai.com/models/790941?modelVersionId=884496)
- `all-in-one-lying-on-back-female-male-futa-xl` — trigger not stated · strength not stated · 2,306 dl · [source](https://civitai.com/models/810132?modelVersionId=905931)

**Pony (Pony Diffusion XL)**
- `ponyillustrious-futa-xl` — `futa with female, 1futa, breasts, 2girls`, `sex,`, `fellatio,`, `vaginal,` · strength not stated · 5,919 dl · As requested, here's the LoRA. Comment or message me to let me know what to create next. I make what · [source](https://civitai.com/models/1107758?modelVersionId=1254269)
- `hentai-futanari-girls-sex-random-generator-pony` — `(2 girls:1.1),(2 penises:1.1), futanari, futa, (futa with futa:1.1), y` · strength not stated · 4,188 dl · [source](https://civitai.com/models/589732?modelVersionId=658463)
- `ballbusting-testicular-rupture-x-ray-pony` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 212 dl · [source](https://civitai.com/models/1671717?modelVersionId=1892145)
- `flared-cock-pony` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 150 dl · [source](https://civitai.com/models/1818880?modelVersionId=2058332)

**Anima**
- `concept-wet-penis-saliva-pussy-juice-anal-anima` — `pussy juice on penis`, `saliva on penis`, `anal fluid on penis` · strength not stated · 2,764 dl · This is an experimental initial release. This LoRA focuses specifically on coating the penis with va · [source](https://civitai.com/models/2627734?modelVersionId=3222610)
- `penis-size-difference-anima` — `penis size difference` · strength `0.6-1.0` (stated) · 2,479 dl · So this is a Lora for pictures, there a girl have two choices but we all know the answer. Activation · [source](https://civitai.com/models/475453?modelVersionId=3027209)
- `cure-white-futari-wa-pretty-cure-anima` **[HF repo only - needs adding to Graydient]** — `(cure_white), (blue eyes, black hair, long hair, swept bangs, topknot,` · strength not stated · 429 dl · キュアホワイト「ふたりはプリキュア」 · [source](https://civitai.com/models/3058743?modelVersionId=3480379)
- `licking-testicles-v2-anima` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 405 dl · 1.penis on face,licking testicles,three-quarter view, <lora:licking_testiclesV2:0.5>, 1girl, penis o · [source](https://civitai.com/models/3066972?modelVersionId=3492211)

**Krea2 (detailed-krea2)**
- `femboy-shemale-flaccid-or-small-penis-krea2` — `femboy shemale flaccid or small penis krea2` · strength `1.0` (stated) · 5,728 dl · v Krea 2 Krea version 2 works without any bypass LoRAs or similar censorship modifications. It uses  · [source](https://civitai.com/models/2054525?modelVersionId=3096065)
- `hmcockface-cock-on-face-krea2` — `HMCockFace` · strength `0.9` (stated) · 4,173 dl · Free ComfyUI workflows, Runpod templates, and guides: 👉 hearmemanai.com For more LoRAs and updates,  · [source](https://civitai.com/models/2753674?modelVersionId=3098191)
- `erect-penis-zit-krea2` **[HF repo only - needs adding to Graydient]** — `Erect` · strength not stated · 376 dl · A LoRA for erect penises, hopefully this will help with adding detail to your generations · [source](https://civitai.com/models/3050203?modelVersionId=3468607)
- `flaccid-penis-zit-krea2` **[HF repo only - needs adding to Graydient]** — `Flaccid` · strength not stated · 362 dl · floppy cocks for everyone! · [source](https://civitai.com/models/3050607?modelVersionId=3469139)

**MOSS (Moss Image / kromoss)**
- `flaccid-vtx-flaccid-uncut-penis-moss` — `flaccid penis` · strength not stated · 1,143 dl · Not sure if I like MOSS over Krea 2 for photorealism, but it's really fast and can do a wider variet · [source](https://civitai.com/models/3008280?modelVersionId=3413532)
- `f-ing-dick-moss` — trigger not stated · strength not stated · 1,058 dl · Note: You can significantly improve the quality by using a BBOX (Bounding Box) to show the model whe · [source](https://civitai.com/models/3014843?modelVersionId=3422079)
- `belly-bulge-moss` **[HF repo only - needs adding to Graydient]** — `belly bulge, belly bulging from the penetration` · strength not stated · 498 dl · Belly bulge MOSS · [source](https://civitai.com/models/3064433?modelVersionId=3488697)
- `base-twink-dick-moss` **[HF repo only - needs adding to Graydient]** — `tw1nk-d1ck	he has a twink penis` · strength not stated · 296 dl · try: tw1nk-d1ck he has a twink penis between his legs, shaved-clean smooth hairless pubic area, long · [source](https://civitai.com/models/3058120?modelVersionId=3479407)

- Suggest ingest: [Nipples XL](https://civitai.com/models/171014) (sdxl, 73,706 dl) — `oval nipples`, `puffy nipples`, `dark nipples`, `ghost nipples` · strength not stated — **downloads 73706 >= 2x best available (2620) in same family+category**
- Suggest ingest: [[PonyXL/ILXL] Pull out Penis Cumtrail](https://civitai.com/models/467896) (illustrious, 40,651 dl) — `cum string, cumtrail, solo focus`, `cumtrail vagina to penis, , after sex, pulling out penis, cum on penis`, `cumtrail mouth to penis, , pulling out penis, after oral, after ferrat`, `cumtrail breast to penis, , pulling out penis, after paizuri, cum on b` · strength not stated — **downloads 40651 >= 2x best available (10931) in same family+category**
- Suggest ingest: [Penis Worship](https://civitai.com/models/514556) (illustrious, 39,536 dl) — `penis worship`, `heart-shaped pupils`, `penis on face`, `penis on head` · strength `0.4 - 0.6` (stated) — **downloads 39536 >= 2x best available (10931) in same family+category**

### 17. Vulva, vagina and anus anatomy

**Illustrious / NoobAI (Illustrious-XL based)**
- `mating-press-wide-spread-focus-right-befor-ill` — `mating press`, `focus` · strength `1` (stated) · 13,255 dl · 💖 Support & Share the Magic!  Love these tools? Like, add to collection, and tag this resource in yo · [source](https://civitai.com/models/1280616?modelVersionId=1444772)
- `pussy-juice-ill` — `pussy juice` · strength not stated · 10,931 dl · The strength of Lora is recommended to be around 1.0. It is assumed that it is in a drooping state. · [source](https://civitai.com/models/540855?modelVersionId=1135306)
- `artificial-vagina-concept-ill` **[HF repo only - needs adding to Graydient]** — `<lora:artificial-vagina-illustriousxl-lora-nochekaiser:1>, artificial ` · strength `1.0` (stated) · 2,124 dl · Order a commission here! https://www.fiverr.com/s/vvE412e Support my work by subscribing to patreon! · [source](https://civitai.com/models/1861351?modelVersionId=2106644)
- `anal-cross-section-anal-x-ray-concept-ani-ill` **[HF repo only - needs adding to Graydient]** — `acs, anal_cross-section, anal, anal sex, 1boy, 1girl`, `cum, cumshot` · strength `1` (stated) · 1,665 dl · My Patreon: patreon.com/_yumidreams Check out some NSFW artworks using my LoRas on my X: https://x.c · [source](https://civitai.com/models/2456243?modelVersionId=2761849)

**SDXL**
- `gaping-assholes-all-fours-sdxl1-0-concept-xl` — `GapingAssholesAllFourQuiron pose`, `all fours`, `from behind`, `spread ass` · strength not stated · 7,022 dl · 👑 Gaping Assholes All Fours LORA 👑 SDXL1.0 v5.1p 🔧Model base: SDXL1.0 📝🌟 Trigger: (GapingAssholesAll · [source](https://civitai.com/models/130866?modelVersionId=143716)
- `all-in-one-lying-on-back-female-male-futa-xl` — trigger not stated · strength not stated · 2,306 dl · [source](https://civitai.com/models/810132?modelVersionId=905931)
- `mass-effect-omni-tool-xl` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 57 dl · [source](https://civitai.com/models/1372442?modelVersionId=1550644)

**Pony (Pony Diffusion XL)**
- `hentai-pussy-inspection-2shot-il-2-pony` — `solo, multiple views, close-up, looking at viewer, cowboy shot, nude, `, `(Multiple layers),solo, full body, cowboy shot, standing, sweat, oily ` · strength not stated · 11,319 dl · Illustrious version is completely new and re-created version. The learning materials are available h · [source](https://civitai.com/models/573817?modelVersionId=639693)
- `pussy-juice-pony` — `pussy juice` · strength not stated · 9,912 dl · The strength of Lora is recommended to be around 1.0. It is assumed that it is in a drooping state. · [source](https://civitai.com/models/540855?modelVersionId=601324)
- `pussyburster-pony` **[HF repo only - needs adding to Graydient]** — `pussyburster`, `birthing monster, monster, alien`, `vaginal insertion` · strength not stated · 1,019 dl · Sequel to the asshugger model, now your waifu gives birth to aliens Hi-ResFix and Adetailer recommen · [source](https://civitai.com/models/477556?modelVersionId=531137)
- `anal-cross-section-anal-x-ray-concept-ani-pony` **[HF repo only - needs adding to Graydient]** — `acs, anal_cross-section, anal, anal sex, 1boy, 1girl`, `cum, cumshot` · strength `1` (stated) · 228 dl · My Patreon: patreon.com/_yumidreams Check out some NSFW artworks using my LoRas on my X: https://x.c · [source](https://civitai.com/models/2456243?modelVersionId=2907587)

**Anima**
- `pussy-juice-anima` — `pussy juice` · strength not stated · 4,376 dl · The strength of Lora is recommended to be around 1.0. It is assumed that it is in a drooping state. · [source](https://civitai.com/models/540855?modelVersionId=2981405)
- `hentai-pussy-inspection-2shot-il-2-anima` — `hpi2, 1 girl, full body, cowboy shot, Clothed girl and nude girl, Cove` · strength not stated · 4,203 dl · Illustrious version is completely new and re-created version. The learning materials are available h · [source](https://civitai.com/models/573817?modelVersionId=3055825)
- `twitching-pussy-anima` **[HF repo only - needs adding to Graydient]** — `twitching_pussy`, `x-ray`, `cross-section` · strength not stated · 1,656 dl · This LoRA exaggerates vaginal tightening in x-ray and cross-section contexts, making the grip so pow · [source](https://civitai.com/models/2708912?modelVersionId=3042888)
- `head-insertion-in-pussy-anima` **[HF repo only - needs adding to Graydient]** — `hip01, head insertion, head in pussy, large insertion, bulging pussy` · strength not stated · 533 dl · Large insertion in pussy · [source](https://civitai.com/models/1699704?modelVersionId=3070911)

**Krea2 (detailed-krea2)**
- `krea2filterbypass-krea2` — trigger not stated · strength `1.0` (stated) · 32,481 dl · Since people can't read. Strength can be used at 1.0 all the way up to 40000.0 If you use poorly qua · [source](https://civitai.com/models/2728234?modelVersionId=3067151)
- `anal-helper-krea2` — `anal-helper-krea2` · strength not stated · 17,728 dl · https://wallofthieves.com/  Anal Helper LoRA (Not a slider) I have found it frustrating that most Lo · [source](https://civitai.com/models/2759414?modelVersionId=3105253)
- `anatomy-bot-5000-advanced-pussy-breasts-an-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 1,404 dl · Background I've been working on creating what I hope is the most flexible anatomy lora for Krea2 , a · [source](https://civitai.com/models/3061638?modelVersionId=3484600)
- `legs-up-reverse-cowgirl-anal-krea2` **[HF repo only - needs adding to Graydient]** — `r3vers3, legs together to the side reverse cowgirl, woman on man, anal` · strength `0.7-0.9` (stated) · 977 dl · Join my Discord:https://discord.gg/tMbPUdkP27 It is a part of the data from my reverse cowgirl lora. · [source](https://civitai.com/models/3054753?modelVersionId=3474619)

**MOSS (Moss Image / kromoss)**
- `anal-assistant-for-moss` — trigger not stated · strength not stated · 1,617 dl · This should aid with all things Anal · [source](https://civitai.com/models/3037721?modelVersionId=3452026)
- `better-pussy-moss` — trigger not stated · strength not stated · 1,113 dl · Moss knows anatomy pretty well out of the box but i find it likes to make multiple labia lips, or st · [source](https://civitai.com/models/3039119?modelVersionId=3453860)
- `base-anal-fingering-moss` **[HF repo only - needs adding to Graydient]** — `4n4l-f1ng3r1ng	fingers in anus` · strength not stated · 657 dl · try: 4n4l-f1ng3r1ng fingers in anus add terms to make her actions meaningful Yes, I know, it's frust · [source](https://civitai.com/models/3057275?modelVersionId=3478181)
- `extend-into-pussy-v0870-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 642 dl · Even though Version 2.0 still requires gacha pulls, the success rate seems to have improved. The 0.7 · [source](https://civitai.com/models/3049222?modelVersionId=3480870)

- Suggest ingest: [Labiaplasty Innie Pussy Adjuster [KR2 K9B ZImage SDXL Qwen Chroma SD1]](https://civitai.com/models/112299) (krea2, 176,773 dl) — trigger not stated · strength not stated — **downloads 176773 >= 2x best available (32481) in same family+category**
- Suggest ingest: [Real Pussy - Lily](https://civitai.com/models/86788) (sdxl, 99,961 dl) — `pussy_front`, `pussy_rear`, `toys_front`, `toys_rear` · strength not stated — **downloads 99961 >= 2x best available (2620) in same family+category**
- Suggest ingest: [Real Pussy - Peach](https://civitai.com/models/99174) (sdxl, 87,846 dl) — `pussy_scale1`, `pussy_scale2`, `pussy_scale3` · strength not stated — **downloads 87846 >= 2x best available (2620) in same family+category**

### 18. Hands, feet, face and small anatomy

**Illustrious / NoobAI (Illustrious-XL based)**
- `hentai-pussy-inspection-gaping-pussy-opene-ill` — `(gaping pussy opened in fingers),(Put fingers in Vagina), (spread Vagi`, `(close-up clitoris), (close-up layers:1.2),(Multiple layers:1.2), (mul` · strength not stated · 5,194 dl · Inspection out Your WIFE's PUSSY!! Width:832 Height:1216 is best Width:1216 Height:832 is best SAMPL · [source](https://civitai.com/models/870724?modelVersionId=2165255)
- `two-finger-handjob-crotch-pov-pinching-han-ill` — `tf handjob, crotch pov, penis, male pov,`, `1girl,`, `blowjob, fellatio,`, `ejaculation,` · strength not stated · 3,951 dl · Version 1, kind of sucks. Version 2, actually functional this time. Recommend you use hand negative. · [source](https://civitai.com/models/853056?modelVersionId=1444623)
- `oval-face-slider-ill` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 2,386 dl · Try size: 768 x 1024 or 768 x 1280 Weights: -2.0~2.0 (Recommendation: -1.0~1.0) Clip skip: 2 Note: T · [source](https://civitai.com/models/2306335?modelVersionId=2594946)
- `bimbos-huge-fake-lips-breasts-ill` **[HF repo only - needs adding to Graydient]** — `lip filler`, `fake lips`, `huge lips`, `big lips` · strength not stated · 1,677 dl · make real looking, ridiculously big lips/bimbos with lip filler, fake breasts, makeup, accessories a · [source](https://civitai.com/models/2117714?modelVersionId=2395662)

**SDXL**
- `cumface-xl` — `facial`, `cumface` · strength not stated · 1,094 dl · [source](https://civitai.com/models/1382629?modelVersionId=1562351)
- `push-head-down-face-against-floor-il-sd-xl` — `Face in pillow`, `push head down, hand on another's head` · strength not stated · 488 dl · [source](https://civitai.com/models/1726270?modelVersionId=1953666)

**Pony (Pony Diffusion XL)**
- `hentai-pussy-inspection-gaping-pussy-opene-pony` — `(dilation Vagina),(Put fingers in Vagina), (spread Vagina wide), (Perf` · strength not stated · 5,112 dl · Inspection out Your WIFE's PUSSY!! Width:832 Height:1216 is best Width:1216 Height:832 is best SAMPL · [source](https://civitai.com/models/870724?modelVersionId=974577)
- `Foot Worship - Foot Licking - Femdom - Foot Fetish Poses Pony SDXL - V1 - Foot_Worship_-_Foot_Licking_-_Femdom_-Foot_Fetish_Poses-000002` — trigger not stated · strength not stated · 2,846 dl · V1. · [source](https://civitai.com/models/561477?modelVersionId=625393)
- `foot-insertion-ponyxl-pony` **[HF repo only - needs adding to Graydient]** — `footinsertion` · strength not stated · 1,044 dl · This LoRA adds foot insertion to PonyXL. I'm still working on it, this is like v5 already but, I rea · [source](https://civitai.com/models/643069?modelVersionId=719301)
- `bimbos-huge-fake-lips-breasts-pony` **[HF repo only - needs adding to Graydient]** — `lip filler`, `fake lips`, `big lips`, `huge lips` · strength not stated · 444 dl · make real looking, ridiculously big lips/bimbos with lip filler, fake breasts, makeup, accessories a · [source](https://civitai.com/models/2117714?modelVersionId=2395641)

**Anima**
- `lips-size-slider-anima` — trigger not stated · strength `0 to 2` (stated) · 3,339 dl · Recommended negative prompt: lowres, bad quality, worst quality, bad anatomy, jpeg artifacts, signat · [source](https://civitai.com/models/2533131?modelVersionId=3044145)
- `_feet_epoch_10` — `@feet, feet, toes, soles, tonails, whatever else` · strength not stated · 2,756 dl · Enjoy and share results! Suggestion Box (Higher chance of getting what you want if you attach an ima · [source](https://civitai.com/models/1293552?modelVersionId=3103124)
- `oval-face-slider-anima` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 587 dl · Try size: 768 x 1024 or 768 x 1280 Weights: -2.0~2.0 (Recommendation: -1.0~1.0) Clip skip: 2 Note: T · [source](https://civitai.com/models/2306335?modelVersionId=3478574)

**Krea2 (detailed-krea2)**
- `hmcockface-cock-on-face-krea2` — `HMCockFace` · strength `0.9` (stated) · 4,173 dl · Free ComfyUI workflows, Runpod templates, and guides: 👉 hearmemanai.com For more LoRAs and updates,  · [source](https://civitai.com/models/2753674?modelVersionId=3098191)
- `krea2 sex 淫模 - FJ - krea2 footjob` — `krea2fotjob, footjob, 1girl, fishnets, feet, hetero, penis, 1boy, pant` · strength `0.6–0.7` (stated) · 3,299 dl · If you like my models, you can support me on Patreon for $3.99/mo. It is comics only—no videos or re · [source](https://civitai.com/models/2801881?modelVersionId=3187149)
- `better-hand-control-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 500 dl · Built for hands: what the right and left hand each hold and how (how many fingers wrap around, where · [source](https://civitai.com/models/3062338?modelVersionId=3485613)
- `lips-size-slider-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength `0 to 2` (stated) · 437 dl · Recommended negative prompt: lowres, bad quality, worst quality, bad anatomy, jpeg artifacts, signat · [source](https://civitai.com/models/2533131?modelVersionId=3467403)

**MOSS (Moss Image / kromoss)**
- `door-peephole-view-fisheye-visitor-at-the-moss` — trigger not stated · strength not stated · 729 dl · Looking out through an electronic door peephole: a high fisheye angle with the visitor in the center · [source](https://civitai.com/models/3019310?modelVersionId=3427972)
- `university-classroom-japanese-american-chi-moss` — trigger not stated · strength `0.6` (stated) · 607 dl · Description Four kinds of realistic university classrooms (all written as college classes, with adul · [source](https://civitai.com/models/3026202?modelVersionId=3436923)
- `oval-face-slider-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 741 dl · Try size: 768 x 1024 or 768 x 1280 Weights: -2.0~2.0 (Recommendation: -1.0~1.0) Clip skip: 2 Note: T · [source](https://civitai.com/models/2306335?modelVersionId=3481228)
- `base-anal-fingering-moss` **[HF repo only - needs adding to Graydient]** — `4n4l-f1ng3r1ng	fingers in anus` · strength not stated · 657 dl · try: 4n4l-f1ng3r1ng fingers in anus add terms to make her actions meaningful Yes, I know, it's frust · [source](https://civitai.com/models/3057275?modelVersionId=3478181)

- Suggest ingest: [Hands XL + SD 1.5 + F1D + Pony + Illustrious + zit + ZIB](https://civitai.com/models/200255) (illustrious, 314,114 dl) — `detailed` · strength not stated — **downloads 314114 >= 2x best available (10931) in same family+category**
- Suggest ingest: [NSFW POV All In One SDXL (Realistic/Anime/WD14 - 74MB Version Availabl](https://civitai.com/models/144203) (sdxl, 222,847 dl) — `blowjob`, `butterfly sex`, `cumshot`, `doggy style` · strength `0.5 - 0.8` (stated) — **downloads 222847 >= 2x best available (1779) in same family+category**
- Suggest ingest: [Detailed Perfection style (Hands + Feet + Face + Body + All in one) XL](https://civitai.com/models/411088) (illustrious, 139,148 dl) — `detailed` · strength not stated — **downloads 139148 >= 2x best available (17180) in same family+category**

### 19. Body type, muscle, curves, tan lines

**Illustrious / NoobAI (Illustrious-XL based)**
- `small-but-hung-xl` — `small but hung`, `size difference` · strength not stated · 2,869 dl · v1.1 More refined (i hope), test it out! That said, use whichever fits for u and give feedback if ab · [source](https://civitai.com/models/1991612?modelVersionId=2263536)
- `bottom_up_spread_epoch_10` — `bottom_up_spread, 1girl, solo,  lying,  looking at viewer, on back, sp`, `hip lift,` · strength not stated · 1,359 dl · lora for a sexy posing. A girl spreads legs and lifts her hip. · [source](https://civitai.com/models/2631708?modelVersionId=2954783)
- `body-bridge-ill` **[HF repo only - needs adding to Graydient]** — `body bridge,lying,on back,`, `female masturbation,`, `vaginal,rough sex,` · strength not stated · 1,114 dl · PixAI産なので、ファイルクソデカいです。本当に必要と思った方だけ、ご利用ください。 すいません。普通にエロくない絵も出せる予定でしたが 工夫しないとエロしかでないLoRAになってしまいました 本当 · [source](https://civitai.com/models/2865260?modelVersionId=3236902)
- `cyberpunk-sexy-body-suit-ill` **[HF repo only - needs adding to Graydient]** — `cyberpunk1sexy2body3suit, leotard, clothing cutout, thighhighs, shiny ` · strength not stated · 1,063 dl · Recommended for use on weights 0.8-1.2 Triggered words: cyberpunk1sexy2body3suit, leotard, clothing  · [source](https://civitai.com/models/1772724?modelVersionId=2006336)

**SDXL**
- `muscle-mommy-female-bodybuilder-fbb-flux-i-xl` — `Muscl3-m0mmy` · strength not stated · 179 dl · Create your own sexy muscle mommy, have fun! · [source](https://civitai.com/models/1262213?modelVersionId=1423389)
- `sit-on-belly-feet-on-face-xl` — `Sit_on_belly_feet_on_face` · strength not stated · 159 dl · [source](https://civitai.com/models/2044051?modelVersionId=2313452)
- `thicccurvystyle-minimax-zit-sd-xl` **[HF repo only - needs adding to Graydient]** — `ThiccCurvyStyle` · strength not stated · 45 dl · [source](https://civitai.com/models/3007589?modelVersionId=3421431)

**Pony (Pony Diffusion XL)**
- `Foot Worship - Foot Licking - Femdom - Foot Fetish Poses Pony SDXL - V1 - Foot_Worship_-_Foot_Licking_-_Femdom_-Foot_Fetish_Poses-000002` — trigger not stated · strength not stated · 2,846 dl · V1. · [source](https://civitai.com/models/561477?modelVersionId=625393)
- `futa-self-cock-worship-pony` — `Self-Licking, Self-Worship,`, `Licking cock` · strength not stated · 1,558 dl · Beta · [source](https://civitai.com/models/1250501?modelVersionId=1409664)
- `belly-inside-view-pony` **[HF repo only - needs adding to Graydient]** — `X-ray` · strength not stated · 473 dl · Belly inside x-ray · [source](https://civitai.com/models/1331717?modelVersionId=1503813)

**Anima**
- `Concept Body bridge - v0.0.0 - body_bridge_v0.0.0_0600_cosine-0025` — `body bridge`, `on back`, `arm support`, `tiptoes` · strength not stated · 1,741 dl · I found it difficult to achieve a pose where the body bends into a bridge-like shape, curving like a · [source](https://civitai.com/models/2875579?modelVersionId=3249483)
- `body-writing-erotic-anima` — `body writing,` · strength `1` (stated) · 1,571 dl · Recommended weight： 1 Trigger prompts ： body writing,  Tried making an anima version with a "Body Wr · [source](https://civitai.com/models/2951684?modelVersionId=3343038)
- `slime-slime-melting-clothing-slime-monster-anima` **[HF repo only - needs adding to Graydient]** — `slm_anima,slime substance,`, `torn dress,torn armor,`, `translucent tentacle,` · strength `1` (stated) · 449 dl · lora to describe, slime clothing, armod melting by slime slime tentacle & slime monster strength~1.  · [source](https://civitai.com/models/3059963?modelVersionId=3482168)
- `cyberpunk-sexy-body-suit-anima` **[HF repo only - needs adding to Graydient]** — `cyberpunk1sexy2body3suit, leotard, clothing cutout, thighhighs, shiny ` · strength not stated · 160 dl · Recommended for use on weights 0.8-1.2 Triggered words: cyberpunk1sexy2body3suit, leotard, clothing  · [source](https://civitai.com/models/1772724?modelVersionId=3491245)

**Krea2 (detailed-krea2)**
- `Krea2 milf body - V1 - milfbodyhms_v1` — `(fupa:1.2)`, `rounded pubic mound`, `saggy buttocks`, `rounded lower abdomen` · strength not stated · 4,091 dl · try the following: (fupa:1.2) - increase strength for a more distended lower abdomen. I've come to l · [source](https://civitai.com/models/2784421?modelVersionId=3137009)
- `z-female-body-retouched-krea2` — trigger not stated · strength `2.0` (stated) · 2,990 dl · Krea2 v1: Thanks to krea2 build-in knowledge, this versioin is more likely a aesthetic retouch. #### · [source](https://civitai.com/models/2196685?modelVersionId=3186931)
- `perfect-curvy-body-v2-krea2` **[HF repo only - needs adding to Graydient]** — `bubbleXzX` · strength not stated · 1,169 dl · ‎I’m releasing a new LoRa similar to my previous "ZIT curvy body" model. It places extra emphasis on · [source](https://civitai.com/models/2976594?modelVersionId=3390534)
- `reina-the-sexy-muscle-mommy-krea2` **[HF repo only - needs adding to Graydient]** — `Reina` · strength not stated · 206 dl · Strong, confident, and stunning. the perfect mix of muscle, curves, and attitude. · [source](https://civitai.com/models/2067199?modelVersionId=3339942)

**MOSS (Moss Image / kromoss)**
- `z-female-body-retouched-xl` — trigger not stated · strength `0.6-1.0` (stated) · 1,346 dl · Krea2 v1: Thanks to krea2 build-in knowledge, this versioin is more likely a aesthetic retouch. #### · [source](https://civitai.com/models/2196685?modelVersionId=3413047)
- `thick-inner-labia-moss` — `th1ck-l4b1a	Her pussy has thick inner labia` · strength not stated · 769 dl · try: th1ck-l4b1a Her pussy has thick protruding inner labia, shown curly wrinkled and saggy Yes, I k · [source](https://civitai.com/models/3032886?modelVersionId=3445800)
- `belly-bulge-moss` **[HF repo only - needs adding to Graydient]** — `belly bulge, belly bulging from the penetration` · strength not stated · 498 dl · Belly bulge MOSS · [source](https://civitai.com/models/3064433?modelVersionId=3488697)
- `p-shaped-women-saggy-breasts-and-slim-body-moss` **[HF repo only - needs adding to Graydient]** — `PSHAPE`, `SAGGING BREASTS`, `BREASTS VEINS` · strength `0.4–1.2` (stated) · 181 dl · 🍐 P-Shaped & Saggy Natural Breasts A LoRA for MOSS IMAGE, designed to create a very specific body ty · [source](https://civitai.com/models/3068724?modelVersionId=3494723)

- Suggest ingest: [[Flux/Pony] Perfect Full Round Breasts & Slim Waist](https://civitai.com/models/61099) (pony, 143,865 dl) — `busty breasts` · strength not stated — **downloads 143865 >= 2x best available (11319) in same family+category**
- Suggest ingest: [BFS - Best Face Swap](https://civitai.com/models/2027766) (krea2, 110,251 dl) — `body_swap: replace the person with the reference person.` · strength not stated — **downloads 110251 >= 2x best available (32481) in same family+category**
- Suggest ingest: [Real Pussy - Cameltoe](https://civitai.com/models/137423) (sdxl, 63,670 dl) — `cameltoe_body`, `cameltoe_hips`, `cameltoe_pussy` · strength not stated — **downloads 63670 >= 2x best available (2620) in same family+category**

### 20. Lingerie, latex, bodysuits, corsets

**Illustrious / NoobAI (Illustrious-XL based)**
- `cat-lingerie-ill` — trigger not stated · strength `0.7` (stated) · 3,088 dl · The recommended strength of lora is around 0.7. · [source](https://civitai.com/models/1284777?modelVersionId=2711788)
- `thin-bodysuit-ill` — `th1nbodysu1t`, `highleg` · strength `0.8` (stated) · 2,149 dl · A bodysuit LORA created for extremely thin, highleg style bodysuits. More LORA practice, think this  · [source](https://civitai.com/models/302118?modelVersionId=1417556)
- `closeup-panties-ill` **[HF repo only - needs adding to Graydient]** — `exup_pnt`, `pointstain`, `slimyjuice` · strength not stated · 3,047 dl · 「パンティ…　そこは未知の世界…」 "Panties: the final frontier…" Dear Non-Japanese speakers Please right click to tr · [source](https://civitai.com/models/1345026?modelVersionId=1519036)
- `il-fullback-panties-ill` **[HF repo only - needs adding to Graydient]** — `panties,` · strength not stated · 2,375 dl · Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残して、すべて削除する予定なので、必要 · [source](https://civitai.com/models/1864247?modelVersionId=2109971)

**SDXL**
- `thin-bodysuit-xl` — `th1nbodysu1t` · strength `0.8` (stated) · 1,359 dl · A bodysuit LORA created for extremely thin, highleg style bodysuits. More LORA practice, think this  · [source](https://civitai.com/models/302118?modelVersionId=388278)
- `thong-upskirt-xl` — trigger not stated · strength not stated · 178 dl · [source](https://civitai.com/models/2898091?modelVersionId=3276640)
- `lounge-seduce-balcony-panties-and-bra-xl` **[HF repo only - needs adding to Graydient]** — `Lounge_Seduce_Balcony` · strength not stated · 72 dl · A sexy panty and bra set trained on a Chocolate_brown set. · [source](https://civitai.com/models/2690843?modelVersionId=3022526)

**Pony (Pony Diffusion XL)**
- `costumefishnet-bodysuit-request-pony` — `fishnet bodysuit` · strength not stated · 4,406 dl · [source](https://civitai.com/models/815349?modelVersionId=911750)
- `costumelatex-outfit-request-pony` — `latex shrug (clothing), latex legwear, reverse outfit` · strength not stated · 2,153 dl · [source](https://civitai.com/models/815828?modelVersionId=912285)
- `lounge-seduce-balcony-panties-and-bra-pony` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 55 dl · A sexy panty and bra set trained on a Chocolate_brown set. · [source](https://civitai.com/models/2690843?modelVersionId=3024183)

**Anima**
- `cat-lingerie-anima` — `cat lingerie`, `cat ear legwear` · strength `0.7` (stated) · 1,777 dl · The recommended strength of lora is around 0.7. · [source](https://civitai.com/models/1284777?modelVersionId=2939201)
- `jav-race-queen-with-highleg-leotard-anima` — `jav fstu 033 032,  1girl, solo,  race queen, clothes writing, highleg `, `holding parasol,  Holding umbrella,`, `2boys, multiple boys,  taking picture, recording, camera boys, boys ar`, `2boys, mmf threesome, hetero, fingering, grabbing, group sex, leotard ` · strength `0.85 - 1` (stated) · 728 dl · This LORA was created to see if it could learn JAV and produce hentai anime. 📋Source material for tr · [source](https://civitai.com/models/2861588?modelVersionId=3232553)
- `lowleg-panties-anima` **[HF repo only - needs adding to Graydient]** — `lowleg panties,` · strength not stated · 496 dl · 一体あのブルマの下に何を履いてるのか、と聞かれたので そらぁ履いてないよ もしくは こんなやつだ そんなパンティです。 ローライズは結構LoRA出したし、Illustriousは学習が進んだので、割と · [source](https://civitai.com/models/2944151?modelVersionId=3335465)
- `joan-bra-panties-set-anima` **[HF repo only - needs adding to Graydient]** — `black panties, black bra, underboob, bikini, underboob strap` · strength not stated · 213 dl · Hey guys! Hope you love using this new LoRA as much as I loved making it. Just a quick word of advic · [source](https://civitai.com/models/3064222?modelVersionId=3488399)

**Krea2 (detailed-krea2)**
- `thin-bodysuit-krea2` — `th1nbodysu1t` · strength `0.8` (stated) · 2,025 dl · A bodysuit LORA created for extremely thin, highleg style bodysuits. More LORA practice, think this  · [source](https://civitai.com/models/302118?modelVersionId=3154439)
- `thong-madness-krea2` — trigger not stated · strength not stated · 1,988 dl · Most krea2 models i use struggle to make tiny or string panties or thongs so i made this model to tr · [source](https://civitai.com/models/2995179?modelVersionId=3396864)
- `ai-x-love-pvc-outfit-by-aimami-s-krea2` **[HF repo only - needs adding to Graydient]** — `AxL-Outfit`, `glossy (color) and (color) vinyl harness-style bikini top "AxL", strap` · strength `0.75 – 1.15` (stated) · 669 dl · Ai x Love Outfit LoRA  A clean, detailed clothing LoRA that adds the signature Ai x Love (AXL) latex · [source](https://civitai.com/models/2819534?modelVersionId=3180453)
- `strap-harness-corset-krea2` **[HF repo only - needs adding to Graydient]** — `strphrns`, `attached high collar with silver throat ring`, `hip suspenders connected to double-buckle thigh cuffs`, `open upper back with twin buckled shoulder straps` · strength not stated · 288 dl · A sexy corset with straps and buckles. Use additional trigger phrases if it struggles on odd poses · [source](https://civitai.com/models/3063420?modelVersionId=3487250)

**MOSS (Moss Image / kromoss)**
- `micro-bikini-thong-pull-for-moss` — trigger not stated · strength `0.5` (stated) · 843 dl · This model generates a low cut sling style micro bikini. This model also does well with getting the  · [source](https://civitai.com/models/3022730?modelVersionId=3432428)
- `bdsm-leather-metal-latex-gear-megapack-moss` — trigger not stated · strength `1.0` (stated) · 347 dl · All images posted on SFT model, 30 steps, CFG 3.5, strength of 1.0  See captions in sample images. P · [source](https://civitai.com/models/3056921?modelVersionId=3477691)

- Suggest ingest: [クロッチずらし/panties aside(XL,Pony)](https://civitai.com/models/471385) (illustrious, 33,017 dl) — `panties aside, panties, pussy`, `anus` · strength not stated — **downloads 33017 >= 2x best available (6777) in same family+category**
- Suggest ingest: [セクシーランジェリー/babydoll,sexy lingerie(SD,ILL,pony)](https://civitai.com/models/522201) (illustrious, 26,644 dl) — `babydoll` · strength not stated — **downloads 26644 >= 2x best available (6777) in same family+category**
- Suggest ingest: [No Bra SDXL](https://civitai.com/models/137296) (sdxl, 17,694 dl) — `no bra`, `covered nipples` · strength not stated — **downloads 17694 >= 2x best available (1359) in same family+category**

### 21. Stockings, thigh-highs, heels and shoes

**Illustrious / NoobAI (Illustrious-XL based)**
- `costumeblack-bodystocking-request-ill` — `bodystocking` · strength not stated · 2,400 dl · TAGS: bodystocking I TAKE REQUESTS AT https://civitai.com/articles/7712/clothing-lora-requests · [source](https://civitai.com/models/812429?modelVersionId=1244147)
- `bow-accent-kitten-heels-ill` — `highheels, bow,` · strength not stated · 1,318 dl · Hey guys! Hope you love using this new LoRA as much as I loved making it. Just a quick word of advic · [source](https://civitai.com/models/256493?modelVersionId=1506248)
- `il-panties-under-pantyhose-ill` **[HF repo only - needs adding to Graydient]** — `p_un_pst`, `pantyhose`, `panties under pantyhose`, `panties` · strength not stated · 996 dl · Dear Non-Japanese speakers, Please right click to translate. パンストは体の一部。いいね? だから「臭い」っていうのはやめてください。本当に · [source](https://civitai.com/models/1396628?modelVersionId=1578624)
- `pantyhose-office-girls-ill` **[HF repo only - needs adding to Graydient]** — `Office girl`, `Pantyhose` · strength not stated · 509 dl · Trained to create images of office girls wearing pantyhose. · [source](https://civitai.com/models/1552386?modelVersionId=1756629)

**SDXL**
- `lace-pantyhose-hooked-on-heel-meme-il-sd-xl` — `Pantyhose_hooked_on_heel, full body, from side, lying, on stomach, fee` · strength not stated · 49 dl · Creates the meme/viral pose where the character's high heel shoe is hooked on lace pantyhose. Very s · [source](https://civitai.com/models/2212567?modelVersionId=2491084)
- `seamless-pantyhose-one-leg-up-xl` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 248 dl · [source](https://civitai.com/models/927964?modelVersionId=1038741)

**Pony (Pony Diffusion XL)**
- `costumeblack-bodystocking-request-pony` — `bodystocking` · strength not stated · 1,210 dl · TAGS: bodystocking I TAKE REQUESTS AT https://civitai.com/articles/7712/clothing-lora-requests · [source](https://civitai.com/models/812429?modelVersionId=908485)
- `futa-presenting-in-pantyhose-pony` — trigger not stated · strength not stated · 813 dl · [source](https://civitai.com/models/1098370?modelVersionId=1233809)
- `futanari-in-pantyhose-pony` **[HF repo only - needs adding to Graydient]** — `Pantyhose`, `Futanari` · strength not stated · 226 dl · Expanding my options for Pony. Trained on 100+ images of futanari in pantyhose, with an emphasis on  · [source](https://civitai.com/models/2258908?modelVersionId=2542804)

**Anima**
- `costumeopaque-pantyhose-commission-anima` — `pantyhose, (color) pantyhose` · strength not stated · 698 dl · TAGS: pantyhose, (color) pantyhose ISSUES: sometimes control top or other seams appears · [source](https://civitai.com/models/2730158?modelVersionId=3069195)
- `costumeembroidered-thigh-highs-commission-anima` — `embroidered legwear, thighhighs, (color) thighhighs` · strength not stated · 672 dl · TAGS: embroidered legwear, thighhighs, (color) thighhighs commissions https://ko-fi.com/aiadoreyou · [source](https://civitai.com/models/2700511?modelVersionId=3032608)
- `pantyhose-encasement-anima` **[HF repo only - needs adding to Graydient]** — `pantyhose encasement`, `pantyhose mask` · strength not stated · 128 dl · Created to have a pantyhose encasement model that is more compatible with my other models. Use 'pant · [source](https://civitai.com/models/1834837?modelVersionId=3257977)
- `ballet-heels-anima` **[HF repo only - needs adding to Graydient]** — `ballet boots`, `ballet heels` · strength not stated · 93 dl · If normal high heels aren't tall enough, try these to keep your images looking restrictive. Trained  · [source](https://civitai.com/models/2721192?modelVersionId=3407975)

**Krea2 (detailed-krea2)**
- `suspender-stockings-krea2` — `suspender_stockings` · strength not stated · 2,211 dl · A lora for a one-piece garment integrating stockings and garter belt. Keywords include fishnet, torn · [source](https://civitai.com/models/2087323?modelVersionId=3200743)
- `glossy-pantyhose-flux-krea2` — `glossy pantyhose flux krea2` · strength not stated · 1,631 dl · You can use it for glossy or shiny pantyhose. Testet on white, black, tan and brown. · [source](https://civitai.com/models/1443102?modelVersionId=3247385)
- `women-in-pantyhose-krea2` **[HF repo only - needs adding to Graydient]** — `pantyhose` · strength not stated · 744 dl · My first Flux experiement!  Trained on 500+ images of women wearing pantyhose, in various poses. · [source](https://civitai.com/models/1882483?modelVersionId=3158202)
- `latex-stockings-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · no source link

**MOSS (Moss Image / kromoss)**
- `shoes-socks-realism-sneakers-sports-socks-moss` — trigger not stated · strength `0.6` (stated) · 212 dl · Description Clean, everyday, realistic photos of sneakers and sports socks: - Single-shoe product sh · [source](https://civitai.com/models/3025857?modelVersionId=3436481)
- `heel-grabbers-base-moss` — trigger not stated · strength not stated · 190 dl · Its nice to see you again OBVIOUS PERSON OF TASTE! I spent some time making something your 1girl is  · [source](https://civitai.com/models/3047057?modelVersionId=3464228)
- `mint-green-thigh-high-stockings-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 140 dl · trigger：gilgil04, mint green thigh-high stockings · [source](https://civitai.com/models/3061560?modelVersionId=3484480)

- Suggest ingest: [Tifa Lockhart (Final Fantasy 7) (Outfit Collection 23 Outfits)](https://civitai.com/models/1242549) (illustrious, 25,090 dl) — `tfff7lckhrt, brown eyes, black hair, long hair, swept bangs, silver ea` · strength not stated — **downloads 25090 >= 2x best available (6777) in same family+category**
- Suggest ingest: [pantyhose](https://civitai.com/models/26760) (sdxl, 24,942 dl) — `panntyhose`, `black pantyhose`, `white pantyhose` · strength `0.5` (stated) — **downloads 24942 >= 2x best available (1359) in same family+category**
- Suggest ingest: [Erza Scarlet (All Armors & Outfits) (61 Outfits) / Illustrious](https://civitai.com/models/902174) (illustrious, 21,556 dl) — `erz_bwaitress, brown eyes, red hair, long hair, hair over one eye, fak` · strength `0.8 - 1` (stated) — **downloads 21556 >= 2x best available (6777) in same family+category**

### 22. Swimwear and beach

**Illustrious / NoobAI (Illustrious-XL based)**
- `x micro bikini_illustrious_V2.1` — `x micro bikini` · strength not stated · 4,944 dl · pony;The strength of Lora is recommended to be around 1.0. XL;The strength of Lora is recommended to · [source](https://civitai.com/models/518864?modelVersionId=2651990)
- `competitive-swimsuit-sd-xl-ill` — `competitive swimsuit` · strength not stated · 2,523 dl · The strength of Lora is recommended to be around 1.0. There are no major changes, but I think the sh · [source](https://civitai.com/models/552104?modelVersionId=2715085)
- `il-old-school-swimsuit-ill` **[HF repo only - needs adding to Graydient]** — `mt_sk`, `old school swimsuit`, `one-piece swimsuit`, `name tag` · strength not stated · 1,972 dl · Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残して、すべて削除する予定なので、必要 · [source](https://civitai.com/models/1599604?modelVersionId=1810156)
- `il-wet-clothes-ill` **[HF repo only - needs adding to Graydient]** — `wd_clh,`, `wet clothes,wet hair,`, `see-through,`, `partially submerge,skirt floating,` · strength not stated · 1,268 dl · Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残して、すべて削除する予定なので、必要 · [source](https://civitai.com/models/1704783?modelVersionId=1929252)

**SDXL**
- `condom-bikini-condoms-tied-to-bikini-il-sd-xl` — `c0ndom_bikini, tied condom, used condoms, condoms tied to bikini` · strength not stated · 135 dl · Lets your favorite character wear a condom bikini, or bikini with used condoms tied on it. Have fun! · [source](https://civitai.com/models/1584792?modelVersionId=1793388)
- `penis-under-another-s-bikini-penis-under-a-xl` — `Penis under another's clothes, bikini` · strength not stated · 82 dl · Have him stick his dick right under her bikini, the best spot! Have fun! · [source](https://civitai.com/models/2024170?modelVersionId=2290925)

**Pony (Pony Diffusion XL)**
- `competitive-swimsuit-sd-xl-ill-pony` — `competitive swimsuit` · strength not stated · 4,591 dl · The strength of Lora is recommended to be around 1.0. There are no major changes, but I think the sh · [source](https://civitai.com/models/552104?modelVersionId=614384)
- `costumecross-swimsuit-request-pony` — `cross swimsuit`, `areola slip, skin indention` · strength not stated · 1,967 dl · [source](https://civitai.com/models/830254?modelVersionId=928606)
- `pizza-bikini-pony` **[HF repo only - needs adding to Graydient]** — `pzzakini` · strength not stated · 34 dl · pizza bikini · [source](https://civitai.com/models/2849449?modelVersionId=3217558)

**Anima**
- `maid-bikini-anima` — `maid bikini, maid headdress, frills, wrist cuffs,bare shoulders` · strength not stated · 2,193 dl · The strength of Lora is recommended to be around 1.0. · [source](https://civitai.com/models/668558?modelVersionId=3055885)
- `competitive-swimsuit-sd-xl-ill-anima` — `competitive swimsuit` · strength not stated · 1,812 dl · The strength of Lora is recommended to be around 1.0. There are no major changes, but I think the sh · [source](https://civitai.com/models/552104?modelVersionId=2944201)
- `lace-trimmed-slingshot-swimsuit-for-zit-il-anima` **[HF repo only - needs adding to Graydient]** — `Lace-trimmed_slingshot_swimsuit_Z`, `She is wearing a revealing, purple lace and white one-piece lingerie t` · strength not stated · 378 dl · Please leave a review if you like this lora！ 既不美，又何用？蕾了个蕾。 If beauty it doth lack, what purpose doth · [source](https://civitai.com/models/1827223?modelVersionId=3007900)
- `battle-bikini-skyrim-armor-anima` **[HF repo only - needs adding to Graydient]** — `masterpiece, best quality, absurdres, score_9, score_8, b4ttl3b1k, 1gi` · strength not stated · 125 dl · Information This is a Clothing LoRA from Skyrim, sourced from various armor mods. This is the Anima  · [source](https://civitai.com/models/3059407?modelVersionId=3481351)

**Krea2 (detailed-krea2)**
- `micro-bikini-krea2` — `Micr0Bikini` · strength not stated · 2,315 dl · Generates images of women with micro bikinis. I recommend upscaling after generating, not all images · [source](https://civitai.com/models/2317614?modelVersionId=3136903)
- `Tan-Lines-Krea2_epoch_10` — trigger not stated · strength `0.6 – 1.2` (stated) · 2,112 dl · Bikini Tan Lines LoRA A clean, detailed skin LoRA that adds realistic bikini tan lines to female cha · [source](https://civitai.com/models/2840638?modelVersionId=3206585)
- `mandy-s-bikini-gta-vi-krea2` **[HF repo only - needs adding to Graydient]** — `mndybkni` · strength not stated · 387 dl · This wasn't trained on any images/screenshots of the game, and wasn't trained on the character's lik · [source](https://civitai.com/models/3064763?modelVersionId=3489158)
- `mandy-s-bikini-gta-6-zairasass-krea2` **[HF repo only - needs adding to Graydient]** — `bikini outfit, leopard print bikini, red thong straps, red bikini stra` · strength not stated · 238 dl · "Don't worry, I'm not going to jump you. Unless you want me to." - Mandy PLEASE NOTE: This model's d · [source](https://civitai.com/models/3064901?modelVersionId=3489368)

**MOSS (Moss Image / kromoss)**
- `micro-bikini-thong-pull-for-moss` — trigger not stated · strength `0.5` (stated) · 843 dl · This model generates a low cut sling style micro bikini. This model also does well with getting the  · [source](https://civitai.com/models/3022730?modelVersionId=3432428)
- `4472-swimsuit-party-xl` — `@ruanyi4472,areola slip,long sleeves,o-ring,revealing clothes,purple d` · strength not stated · 281 dl · Hello everyone! Whenever a new model is released, I just have to try training it and really put it t · [source](https://civitai.com/models/3010194?modelVersionId=3416032)
- `micro-slingshot-bikini-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 257 dl · Triggers; M1cr0Sl1ng, COLOR slingshot swimsuit, · [source](https://civitai.com/models/2692563?modelVersionId=3493346)
- `cute-cut-cut-one-piece-swimsuit-by-sarcast-moss` **[HF repo only - needs adding to Graydient]** — `CuteCutcut_1_Piece` · strength not stated · 101 dl · This LORA aims to provide a quality resource for Krea 2 trained in some high quality images of beaut · [source](https://civitai.com/models/3064556?modelVersionId=3488856)

- Suggest ingest: [Slingshot swimsuit [SD1.5/Pony/Illustrious/Anima]](https://civitai.com/models/7957) (illustrious, 133,438 dl) — `slingshot swimsuit` · strength not stated — **downloads 133438 >= 2x best available (6777) in same family+category**
- Suggest ingest: [Cumflood](https://civitai.com/models/18665) (illustrious, 36,366 dl) — `cumallover`, `cumflooding`, `fillingpool`, `hyperejaculation` · strength not stated — **downloads 36366 >= 2x best available (9653) in same family+category**
- Suggest ingest: [SDXL_Sexy underwear](https://civitai.com/models/124782) (sdxl, 10,105 dl) — `bikini`, `underwear`, `Lace` · strength `0.6-1.5` (stated) — **downloads 10105 >= 2x best available (1359) in same family+category**

### 23. Costumes, uniforms and cosplay (adult characters)

All characters must be adults.

**Illustrious / NoobAI (Illustrious-XL based)**
- `costumeblack-bodystocking-request-ill` — `bodystocking` · strength not stated · 2,400 dl · TAGS: bodystocking I TAKE REQUESTS AT https://civitai.com/articles/7712/clothing-lora-requests · [source](https://civitai.com/models/812429?modelVersionId=1244147)
- `body-paint-cosplay-event-peint-clothes-cos-ill` — `((paint clothes)), ((bodypaint)), paint_cosplay_event, 1girl, breasts,` · strength not stated · 2,321 dl · Generate a scene from a cosplay event in Tokyo. According to recent regulations, it's OK as long as  · [source](https://civitai.com/models/2017293?modelVersionId=2283114)
- `il-black-long-dress-ill` **[HF repo only - needs adding to Graydient]** — `bl_d`, `black dress,juliet sleeves` · strength not stated · 622 dl · Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残して、すべて削除する予定なので、必要 · [source](https://civitai.com/models/1533395?modelVersionId=1734969)
- `undressing-top-and-bottom-ill` **[HF repo only - needs adding to Graydient]** — `undressing top and bottom, lifting own clothes, pulling own clothes, f`, `tops lift, bottoms pull`, `(lifting bra:1.5), panties pull` · strength not stated · 442 dl · This LoRA is for undressing both top and bottom. · [source](https://civitai.com/models/3061953?modelVersionId=3485045)

**SDXL**
- `80s-aerobic-outfit-xl` — `a3robic`, `80s aerobic outfit` · strength not stated · 479 dl · [source](https://civitai.com/models/517542?modelVersionId=575094)
- `sparkling-party-dress-xl` — `Sparkly_party_dress` · strength not stated · 198 dl · [source](https://civitai.com/models/2059517?modelVersionId=2330587)
- `crossdresser-selfie-xl` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 319 dl · Selfie images with crossdresser elements · [source](https://civitai.com/models/846134?modelVersionId=946621)

**Pony (Pony Diffusion XL)**
- `costumefishnet-bodysuit-request-pony` — `fishnet bodysuit` · strength not stated · 4,406 dl · [source](https://civitai.com/models/815349?modelVersionId=911750)
- `costumeskimpy-gal-request-pony` — `front-tied shirt, micro bikini, areola slip, miniskirt, pleated skirt` · strength not stated · 2,214 dl · [source](https://civitai.com/models/815009?modelVersionId=911347)
- `elvira-cosplay-pony` **[HF repo only - needs adding to Graydient]** — `elcos` · strength not stated · 50 dl · just for the dress and the hair, you'll have to look elsewhere if you want realism · [source](https://civitai.com/models/2980951?modelVersionId=3379147)
- `underbust-pinafore-mini-dress-pony` **[HF repo only - needs adding to Graydient]** — `ubpfmd` · strength not stated · 49 dl · cute dress. · [source](https://civitai.com/models/2973919?modelVersionId=3370392)

**Anima**
- `maid-bikini-anima` — `maid bikini, maid headdress, frills, wrist cuffs,bare shoulders` · strength not stated · 2,193 dl · The strength of Lora is recommended to be around 1.0. · [source](https://civitai.com/models/668558?modelVersionId=3055885)
- `bondage-outfit-xl-ill-anima` — `bondage outfit, thighhighs, gloves, latex, dominatrix,skirt,o-ring` · strength not stated · 1,557 dl · The strength of Lora is recommended to be around 0.8. · [source](https://civitai.com/models/572670?modelVersionId=3086911)
- `malebolgia-custom-goober-65-custom-my-actu-anima` **[HF repo only - needs adding to Graydient]** — `outrhvn, malebolgia, fishnet gloves, underwear, pleated skirt, white p` · strength not stated · 313 dl · The model I think is fairly self explanatory. Full title got truncated at the top, it's "[Malebolgia · [source](https://civitai.com/models/2677385?modelVersionId=3006256)
- `maia-hanson-1997-ss-naked-dress-anima` **[HF repo only - needs adding to Graydient]** — `halterneck, see-through dress, see-through, covered nipples, panties v` · strength not stated · 213 dl · Hey guys! Hope you love using this new LoRA as much as I loved making it. Just a quick word of advic · [source](https://civitai.com/models/3064300?modelVersionId=3488551)

**Krea2 (detailed-krea2)**
- `bondage-outfit-v3-krea2` — `bondage outfit, fluxbondage, 1girl, breasts, solo, nipples, twintails,` · strength `0.8` (stated) · 2,775 dl · Krea2 bondage outfit v3 （Slim harness） Lora type:Krea2 triger：bondage outfit, fluxbondage, prompt：bo · [source](https://civitai.com/models/2053543?modelVersionId=3192079)
- `krea2 thong floss outfit` — `zithong, thong floss outfit, 1girl, breasts, solo, nipples, realistic,` · strength `0.8` (stated) · 1,606 dl · Krea2 thong_floss_outfit Lora type:Krea2 triger：zithong, thong floss outfit, prompt：zithong, thong f · [source](https://civitai.com/models/2217869?modelVersionId=3190414)
- `ai-x-love-pvc-outfit-by-aimami-s-krea2` **[HF repo only - needs adding to Graydient]** — `AxL-Outfit`, `glossy (color) and (color) vinyl harness-style bikini top "AxL", strap` · strength `0.75 – 1.15` (stated) · 669 dl · Ai x Love Outfit LoRA  A clean, detailed clothing LoRA that adds the signature Ai x Love (AXL) latex · [source](https://civitai.com/models/2819534?modelVersionId=3180453)
- `shirt-dress-by-aimami-s-krea2` **[HF repo only - needs adding to Graydient]** — `Shirt-Dress`, `ribbed dress`, `collar` · strength `0.75 – 1.15` (stated) · 560 dl · Shirt Dress LoRA  A clean, detailed clothing LoRA that adds a form-fitting ribbed shirt dress with a · [source](https://civitai.com/models/2890100?modelVersionId=3267379)

**MOSS (Moss Image / kromoss)**
- `team-rocket-cosplay-pokemon-ani-il-moss-xl` — `t34mr0ck3t,`, `t34mr0ck3t,  team rocket uniform, white jacket, cropped jacket, white ` · strength not stated · 253 dl · Prepare for trouble! 🚀 Follow me on X/Twitter for exclusive content: https://x.com/Citron_Legacy 😁 P · [source](https://civitai.com/models/371976?modelVersionId=3416558)
- `maid-classic-moss` — `maid,maid apron,maid headdres` · strength not stated · 221 dl · The strength of Lora is recommended to be around 1.0. · [source](https://civitai.com/models/703211?modelVersionId=3456338)
- `wedding-dress-for-zib-zit-f1-moss` **[HF repo only - needs adding to Graydient]** — `revealing bridal outfit, 她身穿白色婚纱套装,镂空T内裤，短裙，钻石头饰，腹部有对称蕾丝花样，腰部镂空，` · strength not stated · 191 dl · Please leave a review if you like this lora！ 既不美，又何用？不行肯定不行必须行。 If beauty it doth lack, what purpose · [source](https://civitai.com/models/1003482?modelVersionId=3488771)

- Suggest ingest: [Undressing SD1/XL/PONY/FLUX](https://civitai.com/models/505266) (sdxl, 55,860 dl) — `undressing` · strength `1.3` (stated) — **downloads 55860 >= 2x best available (1359) in same family+category**
- Suggest ingest: [Slavekini, aka Slave Leia Outfit - Clothing [Krea2, Anima, IL, Pony, S](https://civitai.com/models/7913) (illustrious, 30,714 dl) — `slave leia outfit`, `or`, `slavekini, pelvic curtain , collar, armlet , hair ornament, braid` · strength `.8-1.0` (stated) — **downloads 30714 >= 2x best available (6777) in same family+category**
- Suggest ingest: [Undressing LoRA [SD1.5 & SDXL1.0]](https://civitai.com/models/242034) (sdxl, 26,132 dl) — `undressing` · strength not stated — **downloads 26132 >= 2x best available (1359) in same family+category**

### 24. Accessories and gear (collars, chastity, piercings, condoms, plugs)

**Illustrious / NoobAI (Illustrious-XL based)**
- `harness-sd-xl-ill` — `harness, bdsm, o-ring`, `bound` · strength not stated · 6,777 dl · The strength of Lora is recommended to be around 0.8 · [source](https://civitai.com/models/583686?modelVersionId=1131895)
- `chastity-cage-metal-flat-v1-ill` — `flat chastity cage`, `precum drip`, `testicles`, `ejaculation, ejaculating while penetrated, cum` · strength not stated · 5,868 dl · flat chastity cage lora best used with inpainting check my specialized loras! pov lora https://civit · [source](https://civitai.com/models/1689514?modelVersionId=2429438)
- `panty-gag-ill` **[HF repo only - needs adding to Graydient]** — `panty_gag,stuffed_gag,`, `panty_gag,panties_in_mouth ,` · strength not stated · 742 dl · 薬切れてる間は、ただの頭おかしいやつなので、レスポンスは遅いです。まつ毛抜けたよ。 で、タグはあるけど、出ないかめったに出ないシリーズ(?) パンティギャグです。 パンティを口に突っ込むやつです。 完 · [source](https://civitai.com/models/2462019?modelVersionId=2768212)
- `chastity-cage-ill` **[HF repo only - needs adding to Graydient]** — `chastitycage` · strength not stated · 266 dl · Lock your models up tight! I was looking for a model more compatible with my others so I made this o · [source](https://civitai.com/models/1996599?modelVersionId=2259927)

**SDXL**
- `condom-bikini-condoms-tied-to-bikini-il-sd-xl` — `c0ndom_bikini, tied condom, used condoms, condoms tied to bikini` · strength not stated · 135 dl · Lets your favorite character wear a condom bikini, or bikini with used condoms tied on it. Have fun! · [source](https://civitai.com/models/1584792?modelVersionId=1793388)
- `condoms-in-stomach-il-sd-xl` — `c0ndoms_in_st0mach, condoms in stomach, x-ray` · strength not stated · 86 dl · Leaves condoms in her stomach, very few pics of this (and I love making rare concepts), have fun! · [source](https://civitai.com/models/1445083?modelVersionId=1633717)

**Pony (Pony Diffusion XL)**
- `genital-piercing-xl-pony` — `pussy piercing, clitoris piercing`, `pussy`, `spread puusy` · strength not stated · 3,287 dl · [source](https://civitai.com/models/459565?modelVersionId=511474)
- `clitoris-jewelry-xl-ill-pony` — `clitoris jewelry` · strength not stated · 2,800 dl · The strength of Lora is recommended to be around 0.8. · [source](https://civitai.com/models/576831?modelVersionId=643187)
- `plugsuit-pony` **[HF repo only - needs adding to Graydient]** — `plgst` · strength not stated · 59 dl · just for funsies, make any character into a mecha pilot · [source](https://civitai.com/models/2782539?modelVersionId=3133975)
- `morgana-princess-gwenevere-and-the-jewel-r-pony` **[HF repo only - needs adding to Graydient]** — `mpgjr` · strength not stated · 27 dl · brown elf · [source](https://civitai.com/models/2947823?modelVersionId=3338253)

**Anima**
- `[Anima][Concept]flat_chastity_cage-10` — `flat chastity cage`, `pov, pov chastity`, `chastity strap`, `chastity ring` · strength `1.0` (stated) · 2,533 dl · Anima Version Update: Flat Chastity Cage for Anima model. Not perfect but works well with other lora · [source](https://civitai.com/models/1037793?modelVersionId=3020542)
- `harness-sd-xl-anima` — `harness,o-ring` · strength not stated · 2,154 dl · The strength of Lora is recommended to be around 0.8 · [source](https://civitai.com/models/583686?modelVersionId=3064972)
- `bailey-s-elastic-body-harness-anima` **[HF repo only - needs adding to Graydient]** — `body harness, bondage outfit, o-ring, areola slip,` · strength not stated · 259 dl · Hey guys! Hope you love using this new LoRA as much as I loved making it. Just a quick word of advic · [source](https://civitai.com/models/3063151?modelVersionId=3486804)

**Krea2 (detailed-krea2)**
- `used-condom-krea2` — `usedc0nd0m.` · strength not stated · 4,476 dl · About this version The used condom Lora for Krea2 is here. The preview image includes a workflow, wh · [source](https://civitai.com/models/2780495?modelVersionId=3131462)
- `nipple-piercing-zit-il-flux-krea2` — `pierced nipples,` · strength `0.7` (stated) · 3,716 dl · Just an attempt to create a different lora, if it turns out good, I'll create more. I accept suggest · [source](https://civitai.com/models/1096396?modelVersionId=3182058)
- `stand-alone-and-inserted-buttplugs-krea2` **[HF repo only - needs adding to Graydient]** — `buttplug` · strength `1.0` (stated) · 881 dl · Object LoRA for Krea 2 WHAT IS THIS? I trained this LoRA because I needed egg-shaped buttplugs as in · [source](https://civitai.com/models/3061404?modelVersionId=3484245)
- `condom-penis-mania-krea2` **[HF repo only - needs adding to Graydient]** — `Condom on penis` · strength not stated · 443 dl · Model for creating images with condom on penis. Tips are appreciated to support the creation of new  · [source](https://civitai.com/models/584964?modelVersionId=3490303)

**MOSS (Moss Image / kromoss)**
- `deep-throat-dildo-gag-moss` — `deep throating deepdilgag`, `dildo gag strapped into throat`, `bulging throat` · strength not stated · 642 dl · Generates big, thick cock gags in the subject's throat. Currently only trained on a pool of female i · [source](https://civitai.com/models/2383141?modelVersionId=3425010)
- `barbell-nipple-piercings-ultra-hd-moss` — `nipple piercings` · strength not stated · 532 dl · Barbell Nipple Piercings Trained with at 1024x1024 with hand cropped patches from 20MP images High d · [source](https://civitai.com/models/2357066?modelVersionId=3451406)
- `base-loose-condom-on-penis-moss` **[HF repo only - needs adding to Graydient]** — `l3353-c0nd0m	loose condom on penis` · strength not stated · 119 dl · try: l3353-c0nd0m loose condom on tiny penis. condom sagging down from tip · [source](https://civitai.com/models/3065234?modelVersionId=3489844)

- Suggest ingest: [Cumflood](https://civitai.com/models/18665) (illustrious, 36,366 dl) — `cumallover`, `cumflooding`, `fillingpool`, `hyperejaculation` · strength not stated — **downloads 36366 >= 2x best available (9653) in same family+category**
- Suggest ingest: [乳首責め/nipple pull](https://civitai.com/models/627113) (illustrious, 34,350 dl) — `nipple pull,holding,1girl,nipples,1boy,nipple piercing,chain,` · strength not stated — **downloads 34350 >= 2x best available (10931) in same family+category**
- Suggest ingest: [Milking Machines](https://civitai.com/models/419704) (pony, 16,179 dl) — `milking machine,suction device,milk machine,harness,object insertion,s` · strength not stated — **downloads 16179 >= 2x best available (7814) in same family+category**

### 25. POV and camera angle / framing

Camera/framing LoRAs go early in the stack; keep strength moderate.

**Illustrious / NoobAI (Illustrious-XL based)**
- `CuckNTR POV Pony LoRa - 3.0 Illustrious - NTR_POV` — trigger not stated · strength not stated · 9,704 dl · Important tags (tag: cuck pov,netorare,femdom) Make person hold a cellphone with porn on it (tags: p · [source](https://civitai.com/models/339447?modelVersionId=1255291)
- `toilet-spy-multiple-views-2koma-concept-ve-ill` — `knees together feet apart`, `tile wall`, `toilet use`, `toilet seat` · strength not stated · 5,016 dl · Ohayo, my hot and kinky people 🔥😈!, I find myself needing to use this intro from now on for my origi · [source](https://civitai.com/models/1941768?modelVersionId=2197702)
- `multiple-views-ill` **[HF repo only - needs adding to Graydient]** — `1girl,1boy,diptych,(multiple views:1.2),split screen,folded,motion lin` · strength not stated · 393 dl · サイズデカいですが、一旦それは置いといて。 必ず横長で出してください。 正方形でもでますが、非常に確率は低くなります。これはAIの特性によるものです。 「いつも縦長で出してる」 しらんがな。 文句はN · [source](https://civitai.com/models/3059152?modelVersionId=3480998)

**SDXL**
- `female-masturbation-from-above-xl` — trigger not stated · strength `0.6` (stated) · 895 dl · Try a strength between 0.6 and 1.0. I recommend negative promts like: "maleformed hands, malformed f · [source](https://civitai.com/models/2718384?modelVersionId=3054666)
- `bathroom-booty-selfie-pose-sink-butt-influ-xl` — `Bo0ty_s3lfie_p0se` · strength not stated · 193 dl · Improve your AI influencer with a classic fan-favorite pose of the booty selfie (also called "sink b · [source](https://civitai.com/models/2406389?modelVersionId=2705689)

**Pony (Pony Diffusion XL)**
- `femdom-pov-v1-pony` — `Upskirt_POV_` · strength not stated · 1,024 dl · [source](https://civitai.com/models/1692530?modelVersionId=1915493)
- `facesitting-femdom-selfie-pony` — `Femdom_selfie` · strength not stated · 551 dl · [source](https://civitai.com/models/1304489?modelVersionId=1472071)

**Anima**
- `fpov-anima` — `female pov looking down her breasts` · strength not stated · 6,246 dl · Hey guys! Hope you love using this new LoRA as much as I loved making it. Just a quick word of advic · [source](https://civitai.com/models/427349?modelVersionId=2948925)
- `fpcview_v0.0.0-step00000600` — `fpcview`, `from above, wide shot, dutch angle`, `head out of frame, straight-on`, `The character stands near the edge of the frame while a large empty sp` · strength not stated · 2,133 dl · v0.0.0 (Initial Release) The purpose of this LoRA is to break the AI's deeply hardcoded composition  · [source](https://civitai.com/models/2782139?modelVersionId=3133505)
- `wide-shot-sex-every-sex-position-in-a-cine-anima` **[HF repo only - needs adding to Graydient]** — `nh_wide, wide shot, full body, scenery, cinematic` · strength `1.0` (stated) · 217 dl · This LoRA pulls the camera back into a cinematic wide shot for explicit scenes on Anima: full bodies · [source](https://civitai.com/models/3065668?modelVersionId=3490458)
- `camera-angles-pack-7-angles-in-one-every-s-anima` **[HF repo only - needs adding to Graydient]** — `nh_side, from side, profile, side view`, `nh_below, from below, low angle`, `nh_backview, from behind, back view, ass, back`, `nh_overhead, from above, overhead view, top-down view` · strength `1.0` (stated) · 191 dl · All seven of my camera angle LoRAs in one file for explicit scenes on Anima. Pick the angle with its · [source](https://civitai.com/models/3065669?modelVersionId=3490459)

**Krea2 (detailed-krea2)**
- `_Krea2__Taking_selfie_from_3rd-person_view_epoch_6` — `th1rd-p3rson-self1e third-person view of`, `viewed from a three-quarters angle`, `she is sitting and reclining back spreading her thighs {and feet up cu`, `she is standing and reaching carefully between her leg holding a smart` · strength not stated · 1,779 dl · Give it a go. It generates images of [women] taking selfies. Not a selfie image as such, as it's fro · [source](https://civitai.com/models/2818090?modelVersionId=3178646)
- `fpov-female-point-of-view-for-krea2` — `From a top-down view`, `From a first-person perspective` · strength `1` (stated) · 1,728 dl · V1 (alone): This is the main version. This LoRa is the result of 2 years of testing on Flux, but I w · [source](https://civitai.com/models/2918304?modelVersionId=3301630)
- `selfies-2-v2054-krea2` **[HF repo only - needs adding to Graydient]** — `Side Spread` · strength not stated · 550 dl · About: A collection of universal low-rank adaptation models that add camera angles and shots to Krea · [source](https://civitai.com/models/3044600?modelVersionId=3482054)
- `selfies-2-v0498-krea2` **[HF repo only - needs adding to Graydient]** — `Foot Reach` · strength not stated · 324 dl · About: A collection of universal low-rank adaptation models that add camera angles and shots to Krea · [source](https://civitai.com/models/3044600?modelVersionId=3480498)

**MOSS (Moss Image / kromoss)**
- `home-cctv-hd-clear-home-dorm-security-came-moss` — trigger not stated · strength not stated · 1,552 dl · Description Clear colour home-security stills: a camera mounted high in a room corner looks down acr · [source](https://civitai.com/models/3015044?modelVersionId=3422347)
- `bodycam-view-vlogger-chest-cam-pov-moss` — trigger not stated · strength not stated · 666 dl · A chest-mounted action camera POV: a low, chest-height wide-angle frame facing the person who is tal · [source](https://civitai.com/models/3021452?modelVersionId=3430758)

- Suggest ingest: [Upright straddle sex front view](https://civitai.com/models/82128) (sdxl, 59,134 dl) — `1boy, sex, hetero, upright straddle, straddling, girl on top` · strength `1.0` (stated) — **downloads 59134 >= 2x best available (7022) in same family+category**
- Suggest ingest: [Pov sex looking down [Updated] (Missionary + doggy style + mating pres](https://civitai.com/models/423398) (illustrious, 51,864 dl) — `MLD, 1girl, 1boy, pov, lying down on ground, on back, straddling,`, `MPLD, 1girl, 1boy, pov, lying down on ground, on back, legs up,`, `DSLD, 1girl, 1boy, pov, lying down on ground, from behind, butt,`, `pinning, pov arms,` · strength not stated — **downloads 51864 >= 2x best available (9704) in same family+category**
- Suggest ingest: [Cowgirl Position Sex Non-POV / Third Person](https://civitai.com/models/145887) (sdxl, 47,903 dl) — `1boy, sex, cowgirl position, girl on top, straddling` · strength not stated — **downloads 47903 >= 2x best available (7022) in same family+category**

### 26. Poses and body positions

**Illustrious / NoobAI (Illustrious-XL based)**
- `pose_femdom_pegging_nipple_tweak - v1.0 - pose_pegging_nipple_tweak` — `pose_pegging_nipple_tweak, nipple stimulation, nipple tweak, 1girl, 1b` · strength not stated · 3,470 dl · pose_pegging_nipple_tweak, nipple stimulation, nipple tweak, 1girl, 1boy, hetero, ejaculation, ejacu · [source](https://civitai.com/models/1295786?modelVersionId=1462424)
- `jack-o-pose-sex-solo-ill` — `jko, jack-o' challenge,`, `top-down bottom-up,`, `rom behind,`, `1girl, solo,` · strength not stated · 3,062 dl · As requested, here's the LoRA. Comment or message me to let me know what to create next. I make what · [source](https://civitai.com/models/1373437?modelVersionId=1551797)
- `spread-legs-ill` **[HF repo only - needs adding to Graydient]** — `kk_jm,low angle, from below,dynamic pose, falling, mid-air, legs exten`, `kk_jm,low angle, from below,dynamic pose, falling, mid-air, legs exten`, `kk_jm,low angle, from below,dynamic pose, falling, mid-air, legs exten`, `convenient censoring,` · strength not stated · 1,318 dl · Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残して、すべて削除する予定なので、必要 · [source](https://civitai.com/models/2315567?modelVersionId=2605128)
- `crotch-split-alternate-version-ill` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength `0.7` (stated) · 1,198 dl · weight：0.7～1 トリガーワードはありませんが、サンプル画像のタグや、下記の推奨プロンプトを参考にしてください。（There are no trigger words, but please  · [source](https://civitai.com/models/2588984?modelVersionId=2908392)

**SDXL**
- `gaping-assholes-all-fours-sdxl1-0-concept-xl` — `GapingAssholesAllFourQuiron pose`, `all fours`, `from behind`, `spread ass` · strength not stated · 7,022 dl · 👑 Gaping Assholes All Fours LORA 👑 SDXL1.0 v5.1p 🔧Model base: SDXL1.0 📝🌟 Trigger: (GapingAssholesAll · [source](https://civitai.com/models/130866?modelVersionId=143716)
- `bathroom-booty-selfie-pose-sink-butt-influ-xl` — `Bo0ty_s3lfie_p0se` · strength not stated · 193 dl · Improve your AI influencer with a classic fan-favorite pose of the booty selfie (also called "sink b · [source](https://civitai.com/models/2406389?modelVersionId=2705689)

**Pony (Pony Diffusion XL)**
- `assuplyingdown-pony` — `auok`, `assuponknees` · strength not stated · 2,790 dl · This is my first LORA, trained off only 11 images, so it's probably rubbish, but it seems to do what · [source](https://civitai.com/models/300336?modelVersionId=441302)
- `jack-o-pose-sex-solo-pony` — `jko, jack-o' challenge,`, `top-down bottom-up,`, `rom behind,`, `1girl, solo,` · strength not stated · 627 dl · As requested, here's the LoRA. Comment or message me to let me know what to create next. I make what · [source](https://civitai.com/models/1373437?modelVersionId=1619238)
- `gta-6-cover-pose-pony` **[HF repo only - needs adding to Graydient]** — `gta6pose` · strength not stated · 118 dl · a little bit of bewby · [source](https://civitai.com/models/2723670?modelVersionId=3061116)
- `kneeling-ponytail-grab-pony` **[HF repo only - needs adding to Graydient]** — `kptg` · strength not stated · 88 dl · take control · [source](https://civitai.com/models/2884913?modelVersionId=3261009)

**Anima**
- `folded-pose-anima` — `folded`, `legs up`, `knees together`, `legs together` · strength not stated · 3,918 dl · The strength of Lora is recommended to be around 1.0. · [source](https://civitai.com/models/623820?modelVersionId=2923111)
- `butt-to-butt-copulation-human-pose-anima` — `butt to butt copulation`, `all fours` · strength not stated · 1,816 dl · 神秘小姿势 trigger word: butt to butt copulation better with: all fours, testicles, x-ray, ass ripple opt · [source](https://civitai.com/models/2727765?modelVersionId=3066227)
- `crotch-split-alternate-version-anima` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength `0.7` (stated) · 473 dl · weight：0.7～1 トリガーワードはありませんが、サンプル画像のタグや、下記の推奨プロンプトを参考にしてください。（There are no trigger words, but please  · [source](https://civitai.com/models/2588984?modelVersionId=3482161)
- `spread-em-umbrium-x-pose-anima` **[HF repo only - needs adding to Graydient]** — `x-pose`, `inverted-x-pose` · strength not stated · 318 dl · X-Pose spreads a character’s arms and legs into a full-body X, with both feet planted and both hands · [source](https://civitai.com/models/3067322?modelVersionId=3492845)

**Krea2 (detailed-krea2)**
- `krea2 sex 淫模 - carry - krea2 standing and carry` — `zitstanding, stand_and_carry, 1girl, 1boy, hetero, penis, sex, nude, a` · strength `0.6–0.7` (stated) · 5,912 dl · If you like my models, you can support me on Patreon for $3.99/mo. It is comics only—no videos or re · [source](https://civitai.com/models/2801881?modelVersionId=3170121)
- `krea2 sex 淫模 - Leg - standing_on_one_leg_sex_epoch_10` — trigger not stated · strength `0.6–0.7` (stated) · 3,697 dl · If you like my models, you can support me on Patreon for $3.99/mo. It is comics only—no videos or re · [source](https://civitai.com/models/2801881?modelVersionId=3249142)
- `churner-pose-sex-krea2` **[HF repo only - needs adding to Graydient]** — `Churner_Ps` · strength not stated · 257 dl · I tried creating a churner sex pose.  Give it a try. pose generation works at 0.9–1.0. · [source](https://civitai.com/models/3066653?modelVersionId=3491750)

**MOSS (Moss Image / kromoss)**
- `ek-s-aio-pose-nsfw-moss` — `many!! see description!` · strength not stated · 1,672 dl · This lora is for MOSS image This is a ALL IN ONE Pose set I worked on for a while Its purpose Is to  · [source](https://civitai.com/models/3020392?modelVersionId=3429378)
- `blowbowpose-moss` — `blowbowpose` · strength not stated · 743 dl · The keyword for this model is "blowbowpose" To prompt this model you need to know a few bonus things · [source](https://civitai.com/models/2987554?modelVersionId=3428844)

- Suggest ingest: [Pov sex looking down [Updated] (Missionary + doggy style + mating pres](https://civitai.com/models/423398) (illustrious, 51,864 dl) — `MLD, 1girl, 1boy, pov, lying down on ground, on back, straddling,`, `MPLD, 1girl, 1boy, pov, lying down on ground, on back, legs up,`, `DSLD, 1girl, 1boy, pov, lying down on ground, from behind, butt,`, `pinning, pov arms,` · strength not stated — **downloads 51864 >= 2x best available (9704) in same family+category**
- Suggest ingest: [Subtle Poses](https://civitai.com/models/1444070) (sdxl, 43,698 dl) — `cum`, `cum on body`, `cum in mouth`, `cum on breasts` · strength `0.25-0.75` (stated) — **downloads 43698 >= 2x best available (7022) in same family+category**
- Suggest ingest: [Reverse upright straddle / sitting on lap](https://civitai.com/models/114292) (pony, 41,344 dl) — `reverse upright straddle`, `legs together`, `spread legs` · strength not stated — **downloads 41344 >= 2x best available (8495) in same family+category**

### 27. Oral (blowjob, deepthroat, cunnilingus)

**Illustrious / NoobAI (Illustrious-XL based)**
- `fellatio-and-masturbation-ill` — `fellatio and masturbation, fellatio, female masturbation, 1boy, penis` · strength not stated · 11,460 dl · The strength of Lora is recommended to be around 1.0. If you only use trigger words, it will be a no · [source](https://civitai.com/models/554142?modelVersionId=1134882)
- `jav-hard-irrumatio-deepthroat-generator-ill` — `JAV_MISS572,  1girl, hetero, solo focus, tears, crying, saliva, snot, `, `bukkake, facial, excessive cum ,  close-up mouth , vomiting,` · strength `0.85 - 1` (stated) · 8,090 dl · ⬇️2026 Anima model⬇️ ⚠️The Anima model is trained using the same training image data as the Illustri · [source](https://civitai.com/models/728512?modelVersionId=2115883)
- `il-yuri-69-ill` **[HF repo only - needs adding to Graydient]** — `us_q,2girls,yuri,cunnilingus,pov,`, `us_q,2girls,yuri,cunnilingus,girl on top,69,`, `us_q,2girls,yuri,cunnilingus,fetal position,on side,69,`, `anus,` · strength not stated · 1,779 dl · Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残して、すべて削除する予定なので、必要 · [source](https://civitai.com/models/1867332?modelVersionId=2113532)
- `il-after-oral-ill` **[HF repo only - needs adding to Graydient]** — `1girl,1boy,mk_cn,showing hand,v,cum on hands,penis,flaccid,foreskin,af`, `1girl,1boy,mk_cn,double v,thigh sex,cum on hands,straddle,penis,flacci`, `1girl,1boy,mk_cn,cum on hands,all fours,top-down bottom-up,penis,flacc` · strength not stated · 1,699 dl · Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残して、すべて削除する予定なので、必要 · [source](https://civitai.com/models/1982369?modelVersionId=2243983)

**SDXL**
- `blowjob-top-of-head-pov-sdxl1-0-xl` — `blowjobtopofheadpovQuiron` · strength not stated · 6,789 dl · 👑 Blowjob Top of Head POV - Lora 👑 SDXL1.0 ⚙️🔧Model base: SDXL1.0 ______________ 📝🌟 Trigger: blowjob · [source](https://civitai.com/models/125648?modelVersionId=1312598)
- `blowjob-top-of-head-pov-sdxl1-0-xl-2` — `BlowjobTopofHeadPOVQuiron pose`, `a woman with a penis in her mouth`, `oral` · strength not stated · 1,075 dl · 👑 Blowjob Top of Head POV Lora SDXL1.0👑  v3 🔧Model base: SDXL1.0 _____________ 📝🌟 Trigger: BlowjobTo · [source](https://civitai.com/models/125648?modelVersionId=137273)

**Pony (Pony Diffusion XL)**
- `fellatio-and-masturbation-pony` — `fellatio and masturbation`, `fellatio`, `female masturbation`, `fingering` · strength not stated · 11,628 dl · The strength of Lora is recommended to be around 1.0. If you only use trigger words, it will be a no · [source](https://civitai.com/models/554142?modelVersionId=616692)
- `jav-hard-irrumatio-deepthroat-generator-pony` — `JAV_MISS572,  1girl, hetero, solo focus, tears, crying, saliva, snot, ` · strength `0.85 - 1` (stated) · 11,159 dl · ⬇️2026 Anima model⬇️ ⚠️The Anima model is trained using the same training image data as the Illustri · [source](https://civitai.com/models/728512?modelVersionId=814646)
- `underwear-blowjob-pony` **[HF repo only - needs adding to Graydient]** — `uwbj` · strength not stated · 121 dl · lick the dick thru the underpants · [source](https://civitai.com/models/2523967?modelVersionId=2836737)
- `rio-morales-spider-verse-pony` **[HF repo only - needs adding to Graydient]** — `ri0m` · strength not stated · 31 dl · [source](https://civitai.com/models/2876534?modelVersionId=3250687)

**Anima**
- `fellatio-and-masturbation-anima` — `fellatio and masturbation, 1girl, 1boy, penis,pussy` · strength not stated · 3,676 dl · The strength of Lora is recommended to be around 1.0. If you only use trigger words, it will be a no · [source](https://civitai.com/models/554142?modelVersionId=3000440)
- `deeper-penetration-deepthroat-and-somethin-anima` — `deep penetration`, `deepthroat`, `object insertion` · strength not stated · 2,412 dl · I trained this Lokr to solve the issue of not penetrate deep enough. However, I was too ambitious an · [source](https://civitai.com/models/2708641?modelVersionId=3042522)
- `head-holding-cunnilingus-anima` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 645 dl · 1.standing female <lora:Head-Holding_Cunnilingus:0.8> 1girl, 1boy, cunnilingus, pussy, forced cunnil · [source](https://civitai.com/models/3063376?modelVersionId=3487181)
- `air-blowjob-fellatio-gesture-anima` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 337 dl · 一開始上傳的lora檔案有錯誤 ,11/24早上已經修正 請重新下載. The LoRA file initially uploaded was incorrect. It was fixed on  · [source](https://civitai.com/models/3062751?modelVersionId=3486207)

**Krea2 (detailed-krea2)**
- `how-much-cum-yes-bukkake-gokkun-cum-overfl-krea2` — `cum,`, `semen,`, `sperm,`, `gokkun` · strength `0.8-0.9` (stated) · 8,807 dl · Join my Discord: https://discord.gg/tMbPUdkP27 Excellent cum texture, put that shit on everything! I · [source](https://civitai.com/models/2512358?modelVersionId=3221218)
- `krea2 sex 淫模 - BJ - kreablowjob` — `kreablowjob, 1girl, realistic, hetero, breasts, 1boy, penis, nipples, ` · strength `0.6–0.7` (stated) · 4,514 dl · If you like my models, you can support me on Patreon for $3.99/mo. It is comics only—no videos or re · [source](https://civitai.com/models/2801881?modelVersionId=3158893)

**MOSS (Moss Image / kromoss)**
- `cum-xl` — trigger not stated · strength not stated · 2,247 dl · Commonly used vocabulary in captioning: - Fluid states (use one or two): glossy · thick white · visc · [source](https://civitai.com/models/3012757?modelVersionId=3419412)
- `deepthroat-k3nk-moss` — trigger not stated · strength `0.7-1.0` (stated) · 1,276 dl · Deepthroat & Side-Throat - MOSS-Image LoRA - K3NK Trained on: 2944 images (997 deepthroat + 1947 sid · [source](https://civitai.com/models/3030010?modelVersionId=3441983)
- `gloryhole-blowjob-k3nk-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 471 dl · Gloryhole Blowjob - MOSS Image LoRA - K3NK A specialized LoRA trained on 401 explicit images of wome · [source](https://civitai.com/models/3045381?modelVersionId=3462044)
- `blowjob-face-moss` **[HF repo only - needs adding to Graydient]** — `blowjob face, tugging lips, deep blowjob` · strength not stated · 385 dl · Blowjob face MOSS Recommended strengh : 1.0 to 1.5 · [source](https://civitai.com/models/3065575?modelVersionId=3490320)

- Suggest ingest: [Subtle Poses](https://civitai.com/models/1444070) (sdxl, 43,698 dl) — `cum`, `cum on body`, `cum in mouth`, `cum on breasts` · strength `0.25-0.75` (stated) — **downloads 43698 >= 2x best available (7022) in same family+category**
- Suggest ingest: [Pov Blowjob + Titjob + Handjob [updated]](https://civitai.com/models/446163) (illustrious, 40,457 dl) — `pov, 1girl, 1boy,`, `fellatio,`, `paizuri,`, `handjob,` · strength not stated — **downloads 40457 >= 2x best available (9704) in same family+category**
- Suggest ingest: [deep_penetration concept slider (for pony XL)](https://civitai.com/models/287556) (pony, 34,682 dl) — `vaginal`, `anal`, `deepthroat` · strength not stated — **downloads 34682 >= 2x best available (14402) in same family+category**

### 28. Sex positions (cowgirl, missionary, doggy, etc.)

Use ONE position LoRA per image.

**Illustrious / NoobAI (Illustrious-XL based)**
- `fucked-silly-xl` — `extreme sex` · strength `1` (stated) · 38,542 dl · 💖 Support & Share the Magic!  Love these tools? Like, add to collection, and tag this resource in yo · [source](https://civitai.com/models/1273929?modelVersionId=1613410)
- `xxx-gangbang-group-sex-generator-evil-ange-ill` — `1girl, solo forcas, nude, 4+boys, Gangbang, Group Sex, Multiple Boys, ` · strength `0.9-0.6` (stated) · 14,416 dl · This LORA was created to see if it could learn XXX(Evil Engel) and produce hentai anime. With LORA a · [source](https://civitai.com/models/654360?modelVersionId=2110029)
- `sex-toy-cross-section-x-ray-dildo-under-pa-ill` **[HF repo only - needs adding to Graydient]** — `triple insertion`, `double insertion`, `dildo`, `butt plug` · strength not stated · 5,212 dl · It just works Prompt Guide: prompting "X-ray" makes the pelvis see-through prompting "Cross-section" · [source](https://civitai.com/models/1475240?modelVersionId=1668639)
- `living-after-midnight-il-after-sex-ill` **[HF repo only - needs adding to Graydient]** — `af_cm,`, `after sex,`, `fetal_back,`, `cum in pussy,` · strength not stated · 2,899 dl · Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残して、すべて削除する予定なので、必要 · [source](https://civitai.com/models/1664908?modelVersionId=1884432)

**SDXL**
- `sex-machine-sdxl` — `sex machine, restrained, bound, bdsm, stationary restraints, milking m` · strength not stated · 1,976 dl · The strength of Lora is recommended to be around 1.0. 使えそうなプロンプトをトリガーワードにいれましたので、好みで選択してください。 · [source](https://civitai.com/models/829330?modelVersionId=930213)
- `trash-can-sex-garbage-can-sex-stuck-in-gar-xl` — `tr4sh-can-s3x, trash can, in container, stuck, lower body, ass, anus, ` · strength not stated · 344 dl · Your favorite character is stuck in a trash can. What's a guy to do 🤣. Have fun! · [source](https://civitai.com/models/1535973?modelVersionId=1737933)
- `after-sex-creampie-concept-flux-2-klein-9b-xl` **[HF repo only - needs adding to Graydient]** — `creampie, legs spread, thick cum on pussy, viscous cum flowing out of ` · strength not stated · 4,152 dl · Built on pornographic images of thick creampie. This model replicates the image of a girl having thi · [source](https://civitai.com/models/1741619?modelVersionId=1971021)

**Pony (Pony Diffusion XL)**
- `xxx-gangbang-group-sex-generator-evil-ange-pony` — `1girl, solo forcas, nude, Simple background,  depth of field, indoors,` · strength `0.9-0.6` (stated) · 14,402 dl · This LORA was created to see if it could learn XXX(Evil Engel) and produce hentai anime. With LORA a · [source](https://civitai.com/models/654360?modelVersionId=732074)
- `hentai-gangbang-group-sex-after-sex-xl-spr-pony` — `group sex, after sex, hetero,6+boys,6+penises,veiny penis, 1girl, solo` · strength not stated · 8,000 dl · [source](https://civitai.com/models/581936?modelVersionId=649130)
- `sex-slave-training-pony` **[HF repo only - needs adding to Graydient]** — `sex slave,1girl,solo,chains,black body harness,restrained,shibari,nude`, `sex slave,black bondage costume,1girl,solo,chains,restrained` · strength `1.0` (stated) · 6,204 dl · Suggested weight：1.0 or less Ver.IL also functions on NoobAI model. Ver.IL V2 can generate multiple  · [source](https://civitai.com/models/684499?modelVersionId=766116)
- `deep-penetration-pony` **[HF repo only - needs adding to Graydient]** — `cervix penetration,deep penetration,1girl,1boy,cross-section` · strength not stated · 694 dl · 1.0 It's difficult except for the penis. · [source](https://civitai.com/models/2216743?modelVersionId=2504923)

**Anima**
- `sex-machine-xl-ill-anima` — `sex machine, restrained, bound, bdsm, stationary restraints, milking m` · strength not stated · 4,153 dl · The strength of Lora is recommended to be around 1.0. 使えそうなプロンプトをトリガーワードにいれましたので、好みで選択してください。 · [source](https://civitai.com/models/829330?modelVersionId=2952118)
- `human-onahole-fantasy-sex-concept-collecti-anima` — `HBGV2, giant, holding person, size difference,` · strength not stated · 3,219 dl · I BARELY HAD ANY DICKS INSIDE ME Real description:  Held By Giant - it gets the same effect, seeming · [source](https://civitai.com/models/1319951?modelVersionId=2987156)
- `deep-penetration-anima` **[HF repo only - needs adding to Graydient]** — `cervix penetration, vaginal, 1girl, 1boy, penis,pussy`, `cross-section`, `x-ray` · strength not stated · 2,042 dl · 1.0 It's difficult except for the penis. · [source](https://civitai.com/models/2216743?modelVersionId=2925669)
- `after-sex-creampie-concept-flux-2-klein-9b-anima` **[HF repo only - needs adding to Graydient]** — `After sex, Creampie,` · strength not stated · 1,184 dl · Built on pornographic images of thick creampie. This model replicates the image of a girl having thi · [source](https://civitai.com/models/1741619?modelVersionId=3188715)

**Krea2 (detailed-krea2)**
- `K_gangbanghelper` — `prompt anything with:`, `gangbang, double penetration, gets double penetrated, anal sex, vagina`, `She is on her back.`, `she is kneeling.` · strength `0.7-1.0` (stated) · 6,569 dl · Krea2 This is a All holes filled-lora. She will have the tendency to always have a penis in her mout · [source](https://civitai.com/models/2240240?modelVersionId=3159235)
- `krea2 sex 淫模 - carry - krea2 standing and carry` — `zitstanding, stand_and_carry, 1girl, 1boy, hetero, penis, sex, nude, a` · strength `0.6–0.7` (stated) · 5,912 dl · If you like my models, you can support me on Patreon for $3.99/mo. It is comics only—no videos or re · [source](https://civitai.com/models/2801881?modelVersionId=3170121)
- `riding-sex-scene-smf-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 4,165 dl · MOSS IMAGE For hyper realistic photo style use this prompt example: A mid-resolution clear photo tak · [source](https://civitai.com/models/107576?modelVersionId=3220216)
- `legs-up-reverse-cowgirl-anal-krea2` **[HF repo only - needs adding to Graydient]** — `r3vers3, legs together to the side reverse cowgirl, woman on man, anal` · strength `0.7-0.9` (stated) · 977 dl · Join my Discord:https://discord.gg/tMbPUdkP27 It is a part of the data from my reverse cowgirl lora. · [source](https://civitai.com/models/3054753?modelVersionId=3474619)

**MOSS (Moss Image / kromoss)**
- `pantyhose-sex-moss` — trigger not stated · strength not stated · 329 dl · Guidance 2.5 Steps 25 Sampler er_sde Seed 2 · [source](https://civitai.com/models/3022457?modelVersionId=3432090)
- `ek-s-mecha-suit-sex-machine-moss` — `sex machine mecha suit` · strength not stated · 279 dl · edit: added extracted loras. r16 seems to be quite fine. and it is just 75 mega not over one giga bi · [source](https://civitai.com/models/3041593?modelVersionId=3457246)
- `riding-sex-scene-smf-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 356 dl · MOSS IMAGE For hyper realistic photo style use this prompt example: A mid-resolution clear photo tak · [source](https://civitai.com/models/107576?modelVersionId=3492081)
- `doggystyle-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 346 dl · A doggy style close up Lora · [source](https://civitai.com/models/3042459?modelVersionId=3458351)

- Suggest ingest: [PornMaster-颜射，內射，精液滴下，精液，肛交後，做愛後-bukkake,creampie,cumdrip,cum,after an](https://civitai.com/models/96933) (illustrious, 77,853 dl) — `(realistic, real skin:1.2)`, `cum, bukkake, cum on her face`, `cum on glasses`, `creampie, cum in ass, cum in pussy, cum on crotch` · strength not stated — **downloads 77853 >= 2x best available (38542) in same family+category**
- Suggest ingest: [Mating press](https://civitai.com/models/90532) (pony, 61,812 dl) — `mating press` · strength not stated — **downloads 61812 >= 2x best available (8495) in same family+category**
- Suggest ingest: [Upright straddle sex front view](https://civitai.com/models/82128) (sdxl, 59,134 dl) — `1boy, sex, hetero, upright straddle, straddling, girl on top` · strength `1.0` (stated) — **downloads 59134 >= 2x best available (7022) in same family+category**

### 29. Cum, fluids and aftermath

**Illustrious / NoobAI (Illustrious-XL based)**
- `facial-cumshot-225-xl` — `cumshot, facial, masturbation, ejaculation,`, `pov, pov hands` · strength not stated · 5,489 dl · 🔥 Facial cumshot LoRa for Illustrious 🔥 Hey everyone! This model focuses on creating images with a g · [source](https://civitai.com/models/1164568?modelVersionId=1310077)
- `doggystyle-view-from-behind-creampie-ill` — `facefocus_doggy,sex from behind,cumshot, cum drip, cum in pussy,lookin`, `arms behind back, restrained,` · strength `0.8` (stated) · 5,246 dl · lora for a doggystyle sex from behind view. A girl is force to look at her pussy and ejaculation. st · [source](https://civitai.com/models/1662410?modelVersionId=1881604)
- `il-saliva-trail-ill` **[HF repo only - needs adding to Graydient]** — `ah_sl,`, `ahegao,`, `torogao,`, `saliva,` · strength not stated · 3,470 dl · 警告が来たので、画像を削除しました Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残 · [source](https://civitai.com/models/1679846?modelVersionId=1901304)
- `il-female-ejaculation-ill` **[HF repo only - needs adding to Graydient]** — `f_shio`, `female ejaculation,pussy juice` · strength not stated · 2,645 dl · ※削除警告ではなく、ブロックという非表示方法ができた? 警告前の非表示措置なので、全削除はしませんが、基準がよくわからないので暫く様子見します。必要な方はお早めに。 おしっこと勘違いされたかな?　必要 · [source](https://civitai.com/models/1583059?modelVersionId=1791384)

**SDXL**
- `pornmaster-projectile-cumejaculationcumsho-xl` — `projectile cum, penis,` · strength not stated · 4,139 dl · SDXL-V1培訓字幕excel檔案下載。 SDXL-V1 training subtitle excel file download. -- 培训图片包含男同性恋，要生成女性图片正面提示词放入女性聚 · [source](https://civitai.com/models/950655?modelVersionId=1064347)
- `cumgalora-xl` — `CumgaLoRa` · strength not stated · 880 dl · [source](https://civitai.com/models/1933788?modelVersionId=2188713)
- `after-sex-creampie-concept-flux-2-klein-9b-xl` **[HF repo only - needs adding to Graydient]** — `creampie, legs spread, thick cum on pussy, viscous cum flowing out of ` · strength not stated · 4,152 dl · Built on pornographic images of thick creampie. This model replicates the image of a girl having thi · [source](https://civitai.com/models/1741619?modelVersionId=1971021)

**Pony (Pony Diffusion XL)**
- `hentai-falling-into-the-toilet-girl-3-shot-pony` — `((3girls)), multiple views, multiple frame, (covered nipples),(covered` · strength not stated · 4,294 dl · This's LORA who turns cheeky girls into cum toilets.. Due to its structure, it is effective to gener · [source](https://civitai.com/models/677434?modelVersionId=758325)
- `cumshots-meme-for-ponyxl-pony` — `cumshots meme` · strength not stated · 2,221 dl · Initial Version · [source](https://civitai.com/models/491746?modelVersionId=546832)
- `after-sex-creampie-concept-flux-2-klein-9b-pony` **[HF repo only - needs adding to Graydient]** — `After sex, Creampie,` · strength not stated · 253 dl · Built on pornographic images of thick creampie. This model replicates the image of a girl having thi · [source](https://civitai.com/models/1741619?modelVersionId=3122081)
- `MCB Lubed pony v1-14` **[HF repo only - needs adding to Graydient]** _(epoch-only)_ — trigger not stated · strength not stated · no source link

**Anima**
- `female-ejaculation-krea2-2` — `female ejaculation, pussy` · strength not stated · 3,114 dl · The strength of Lora is recommended to be around 1.0. · [source](https://civitai.com/models/558452?modelVersionId=2980272)
- `huge-facial-bukkake-ponyxl-xl-anima` — `huge facial bukkake ponyxl xl anima` · strength not stated · 2,247 dl · A Lora of Huge facial/bukkake trigger tag: NM_btrfacials, cum, facial, cum on hair, bukkake, excessi · [source](https://civitai.com/models/935204?modelVersionId=3171504)
- `after-sex-creampie-concept-flux-2-klein-9b-anima` **[HF repo only - needs adding to Graydient]** — `After sex, Creampie,` · strength not stated · 1,184 dl · Built on pornographic images of thick creampie. This model replicates the image of a girl having thi · [source](https://civitai.com/models/1741619?modelVersionId=3188715)
- `anal-cum-explosion-anima-2` **[HF repo only - needs adding to Graydient]** — `anal cum explosion, cum out asshole, squirting cum from asshole,` · strength not stated · 230 dl · I created this to make a large amount of semen squirt out of the anus. アナルから大量の精液を噴出させるために生成しました。 · [source](https://civitai.com/models/3067779?modelVersionId=3493446)

**Krea2 (detailed-krea2)**
- `realcumk4` — `cum on face`, `cum covered face`, `cum in mouth` · strength not stated · 16,673 dl · I'm back. realcum krea2 alpha This is the first version for testing the concept with the krea2 model · [source](https://civitai.com/models/326320?modelVersionId=3208030)
- `oiled-skin-krea2` — trigger not stated · strength `1.0` (stated) · 8,842 dl · Krea 2 Turbo Info: Use the trigger phrase "OiledSkin" for best results. Keep strength at 1.0 for max · [source](https://civitai.com/models/87685?modelVersionId=3096878)
- `cum-bubbles-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 424 dl · Makes Cum Bubbles Bubble types: >Frothy Cum Bubbles >Cum Bubbles >Blowing a Large Cum Bubble Optiona · [source](https://civitai.com/models/3066291?modelVersionId=3491269)
- `penis-cum-shot-zit-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 340 dl · I took one for the team and trained a penis LoRA, This one is a close up of an ejaculating penis. En · [source](https://civitai.com/models/3050099?modelVersionId=3468468)

**MOSS (Moss Image / kromoss)**
- `cum-xl` — trigger not stated · strength not stated · 2,247 dl · Commonly used vocabulary in captioning: - Fluid states (use one or two): glossy · thick white · visc · [source](https://civitai.com/models/3012757?modelVersionId=3419412)
- `cum-on-face-moss` — `semen on her face`, `semen dripping from her chin` · strength `0.8-0.6` (stated) · 1,212 dl · Probably the only cumshot lora you will ever need. 💦💦 Weight: 0.8-0.6 Trigger words: semen on her fa · [source](https://civitai.com/models/146522?modelVersionId=3434966)
- `cumonface-cumshot-k3nk-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 723 dl · CumOnFace Cumshot - MOSS Image LoRA - K3NK A highly detailed facial ejaculation LoRA trained on 989  · [source](https://civitai.com/models/3043811?modelVersionId=3460031)
- `base-cum-in-panties-moss` **[HF repo only - needs adding to Graydient]** — `cum-5t41n5	she has cum discharge in the crotch of her panties` · strength not stated · 341 dl · try: cum-5t41n5  she has slight pale-clear cum discharge glimpsed hidden smeared in the damp {white/ · [source](https://civitai.com/models/3061883?modelVersionId=3484915)

- Suggest ingest: [NSFW POV All In One SDXL (Realistic/Anime/WD14 - 74MB Version Availabl](https://civitai.com/models/144203) (sdxl, 222,847 dl) — `blowjob`, `butterfly sex`, `cumshot`, `doggy style` · strength `0.5 - 0.8` (stated) — **downloads 222847 >= 2x best available (1779) in same family+category**
- Suggest ingest: [Bukkake / excessive cum](https://civitai.com/models/109745) (pony, 105,734 dl) — `excessive cum` · strength not stated — **downloads 105734 >= 2x best available (14402) in same family+category**
- Suggest ingest: [PornMaster-颜射，內射，精液滴下，精液，肛交後，做愛後-bukkake,creampie,cumdrip,cum,after an](https://civitai.com/models/96933) (illustrious, 77,853 dl) — `(realistic, real skin:1.2)`, `cum, bukkake, cum on her face`, `cum on glasses`, `creampie, cum in ass, cum in pussy, cum on crotch` · strength not stated — **downloads 77853 >= 2x best available (38542) in same family+category**

### 30. Solo, masturbation and fingering

**Illustrious / NoobAI (Illustrious-XL based)**
- `fellatio-and-masturbation-ill` — `fellatio and masturbation, fellatio, female masturbation, 1boy, penis` · strength not stated · 11,460 dl · The strength of Lora is recommended to be around 1.0. If you only use trigger words, it will be a no · [source](https://civitai.com/models/554142?modelVersionId=1134882)
- `fingering-ill` — `fingering` · strength not stated · 6,896 dl · The strength of Lora is recommended to be around 1.0. · [source](https://civitai.com/models/551963?modelVersionId=2101849)
- `sex-toy-cross-section-x-ray-dildo-under-pa-ill` **[HF repo only - needs adding to Graydient]** — `triple insertion`, `double insertion`, `dildo`, `butt plug` · strength not stated · 5,212 dl · It just works Prompt Guide: prompting "X-ray" makes the pelvis see-through prompting "Cross-section" · [source](https://civitai.com/models/1475240?modelVersionId=1668639)
- `il-nuruona-female-masturbation-ill` **[HF repo only - needs adding to Graydient]** — `nuruona`, `geljuice`, `wetpanties` · strength not stated · 2,682 dl · Dear Non-Japanese speakers Please right click to translate. Ob's stürmt oder schneit, Ob die Sonne u · [source](https://civitai.com/models/1374103?modelVersionId=1552550)

**SDXL**
- `femdom handjob SDXL - SDXL v1.0 - femdom handjob SDXL_epoch_19` — trigger not stated · strength `0.6` (stated) · 403 dl · Try a strength between 0.6 and 1.0. · [source](https://civitai.com/models/2570715?modelVersionId=2888449)
- `step-sis-backside-anal-fingering-simulator-xl` — `finger_ass` · strength not stated · 260 dl · [source](https://civitai.com/models/3009204?modelVersionId=3414763)

**Pony (Pony Diffusion XL)**
- `fellatio-and-masturbation-pony` — `fellatio and masturbation`, `fellatio`, `female masturbation`, `fingering` · strength not stated · 11,628 dl · The strength of Lora is recommended to be around 1.0. If you only use trigger words, it will be a no · [source](https://civitai.com/models/554142?modelVersionId=616692)
- `fingering-pony` — `fingering` · strength not stated · 6,541 dl · The strength of Lora is recommended to be around 1.0. · [source](https://civitai.com/models/551963?modelVersionId=614217)
- `sex-toy-cross-section-x-ray-dildo-under-pa-pony` **[HF repo only - needs adding to Graydient]** — `x-ray`, `cross-section`, `vaginal dildo`, `anal dildo` · strength not stated · 598 dl · It just works Prompt Guide: prompting "X-ray" makes the pelvis see-through prompting "Cross-section" · [source](https://civitai.com/models/1475240?modelVersionId=1680303)

**Anima**
- `masturbation-with-dildo-object-insertion-anima` — `female masturbation, object insertion, dildo grab`, `vaginal object insertion, vaginal`, `anal object insertion, anal` · strength `0.8-1.0` (stated) · 4,019 dl · A girl and her trusty friend. If you have any request or would like a commission, feel free to comme · [source](https://civitai.com/models/218726?modelVersionId=3057069)
- `fellatio-and-masturbation-anima` — `fellatio and masturbation, 1girl, 1boy, penis,pussy` · strength not stated · 3,676 dl · The strength of Lora is recommended to be around 1.0. If you only use trigger words, it will be a no · [source](https://civitai.com/models/554142?modelVersionId=3000440)
- `handjob-anima` **[HF repo only - needs adding to Graydient]** — `standing_boy,handjob,girl sandwich,`, `standing_boy,handjob,reach-around`, `standing_boy,stealth_handjob,hiding,public indecency` · strength not stated · 762 dl · ・ANIMA版 ANIMA自体が、割とどんなポーズでも自在に出せるので、あまり価値はないと思います。ANIMAで作ったこともないので、手元にあるデータセットを使ったテストです。 言語化能力の高い人は、 · [source](https://civitai.com/models/2658184?modelVersionId=3196713)

**Krea2 (detailed-krea2)**
- `fingering-krea2` — `fingering-krea2` · strength `0.6–0.85` (stated) · 6,754 dl · V1:  krea2_fingering_v0.1 — Krea 2 concept LoRA that improves fingering (vaginal/anal). No trigger w · [source](https://civitai.com/models/2813245?modelVersionId=3172724)
- `krea2 sex 淫模 - mast - krea2 masturbation` — `zitmast, female masturbation, 1girl, solo, realistic, spread legs, fem` · strength `0.6–0.7` (stated) · 4,792 dl · If you like my models, you can support me on Patreon for $3.99/mo. It is comics only—no videos or re · [source](https://civitai.com/models/2801881?modelVersionId=3170098)
- `classic-vibrator-stand-alone-and-in-use-krea2` **[HF repo only - needs adding to Graydient]** — `classic_vibrator` · strength `1.0` (stated) · 436 dl · Classic Vibrator for Krea 2 WHAT IS THIS? I created this LoRA because I wasn't satisfied with the st · [source](https://civitai.com/models/3065121?modelVersionId=3489672)
- `class37-cfnm-handjob-krea2` **[HF repo only - needs adding to Graydient]** — `Class37_cfnm_handjob` · strength not stated · 261 dl · Hamdjob · [source](https://civitai.com/models/3063294?modelVersionId=3487054)

**MOSS (Moss Image / kromoss)**
- `deep-throat-dildo-gag-moss` — `deep throating deepdilgag`, `dildo gag strapped into throat`, `bulging throat` · strength not stated · 642 dl · Generates big, thick cock gags in the subject's throat. Currently only trained on a pool of female i · [source](https://civitai.com/models/2383141?modelVersionId=3425010)
- `base-pov-fingering-moss` — `p0v-f1ng3r1ng    pov view of a female viewer reaching hand between leg` · strength not stated · 323 dl · try: p0v-f1ng3r1ng pov view of a female viewer reaching hand between legs and fingering pussy slick  · [source](https://civitai.com/models/3050006?modelVersionId=3468343)
- `base-fingering-masturbation-moss` **[HF repo only - needs adding to Graydient]** — `f1ng3r1ng	she is masturbating with fingers in pussy`, `see notes` · strength not stated · 679 dl · tired of tame weak masturbation visuals? this lora focuses on showing not just 'fingers in pussy' bu · [source](https://civitai.com/models/3057259?modelVersionId=3478152)
- `self-anal-fisting-k3nk-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 371 dl · Self Anal Fisting - MOSS-Image LoRA An explicit LoRA trained on 179 images of women performing self- · [source](https://civitai.com/models/3045434?modelVersionId=3462124)

- Suggest ingest: [Multiple Boys - Concept](https://civitai.com/models/1431750) (illustrious, 23,068 dl) — `<lora:multiple-boys-v9-illustriousxl-lora-nochekaiser:1>, multiple boy` · strength `1.0` (stated) — **downloads 23068 >= 2x best available (9653) in same family+category**
- Suggest ingest: [仕込みローター/ vibrator under clothes(ILL,pony)](https://civitai.com/models/534430) (illustrious, 19,452 dl) — `vibrator under clothes`, `remote control vibrator`, `vibrator in thighhighs` · strength not stated — **downloads 19452 >= 2x best available (9653) in same family+category**
- Suggest ingest: [SDXL dildo](https://civitai.com/models/138380) (sdxl, 19,591 dl) — `dildo`, `sex toy`, `vaginal object insertion`, `anal object insertion` · strength `0.2` (stated) — **downloads 19591 >= 2x best available (2431) in same family+category**

### 31. BDSM, bondage and restraints

Consensual adult scenes only.

**Illustrious / NoobAI (Illustrious-XL based)**
- `jav-hard-core-bdsm-generator-m-drag-m-ill` — `1girl, solo forcas, nude, Simple background, black background, depth o`, `deepthroat,oral,Portrait, (close-up face), Crying, tears, cum, facial,`, `deepthroat,oral,cowboy shot, toilet, forehead, cock in mouth, Stringy `, `after fellatio, Portrait,(close-up mouth), tongue, foam, open mouth, (` · strength `0.85 - 1` (stated) · 11,673 dl · ⬇️2026 Anima model⬇️ ⚠️The Anima model is trained using the same training image data as the Illustri · [source](https://civitai.com/models/645017?modelVersionId=2106832)
- `jav-hard-bdsm-generator-bondage-wall-il-xl-ill` — `1girl, legs up, m legs, licking, slave, spread legs, wide spread legs,`, `(oral), ((cunnilingus)), perfect hands, spread_pussy, male profile, to`, `Hands holding dildo, hands holding vibrator, Foreign object vaginal in`, `(pov), (sex),  large insertion, large penis, thick penis,` · strength not stated · 9,242 dl · This LORA was created to see if it could learn JAV and produce hentai anime. Width:832 Height:1216 i · [source](https://civitai.com/models/903161?modelVersionId=2117424)
- `il-femdom-ill` **[HF repo only - needs adding to Graydient]** — `kin_si,`, `pussy juice bridge,`, `from below,`, `grinding,` · strength not stated · 1,904 dl · Dear Non-Japanese speakers Please right click to translate. 画像に対して削除警告がなされた場合、1枚を残して、すべて削除する予定なので、必要 · [source](https://civitai.com/models/1639846?modelVersionId=1856144)
- `panty-gag-ill` **[HF repo only - needs adding to Graydient]** — `panty_gag,stuffed_gag,`, `panty_gag,panties_in_mouth ,` · strength not stated · 742 dl · 薬切れてる間は、ただの頭おかしいやつなので、レスポンスは遅いです。まつ毛抜けたよ。 で、タグはあるけど、出ないかめったに出ないシリーズ(?) パンティギャグです。 パンティを口に突っ込むやつです。 完 · [source](https://civitai.com/models/2462019?modelVersionId=2768212)

**SDXL**
- `bondage-bdsm-xl` — `rope`, `black tape gag`, `bondage` · strength not stated · 21,468 dl · Training lora need more buzz, give me support! Please leave a review if you like this lora！ ver. “花と · [source](https://civitai.com/models/136849?modelVersionId=150991)
- `femdom handjob SDXL - SDXL v1.0 - femdom handjob SDXL_epoch_19` — trigger not stated · strength `0.6` (stated) · 403 dl · Try a strength between 0.6 and 1.0. · [source](https://civitai.com/models/2570715?modelVersionId=2888449)
- `bondage-pole-xl` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 861 dl · Model of a bondage pole. Works with hands above head, and behind back · [source](https://civitai.com/models/849903?modelVersionId=950886)

**Pony (Pony Diffusion XL)**
- `jav-hard-core-bdsm-generator-m-drag-m-pony` — `1girl, solo forcas, nude, Simple background, black background, depth o`, `deepthroat,oral,Portrait, (close-up face), Crying, tears, cum, facial,`, `deepthroat,oral,cowboy shot, toilet, forehead, cock in mouth, Stringy `, `after fellatio, Portrait,(close-up mouth), tongue, foam, open mouth, (` · strength `0.85 - 1` (stated) · 12,530 dl · ⬇️2026 Anima model⬇️ ⚠️The Anima model is trained using the same training image data as the Illustri · [source](https://civitai.com/models/645017?modelVersionId=721539)
- `jav-hard-bdsm-generator-bondage-wall-il-xl-pony` — `1girl, legs up, m legs, licking, slave, spread legs, wide spread legs,`, `(oral), ((cunnilingus)), perfect hands, spread_pussy, male profile, to`, `Hands holding dildo, hands holding vibrator, Foreign object vaginal in`, `(pov), (sex),  large insertion, large penis, thick penis,` · strength not stated · 9,515 dl · This LORA was created to see if it could learn JAV and produce hentai anime. Width:832 Height:1216 i · [source](https://civitai.com/models/903161?modelVersionId=1015638)

**Anima**
- `jav-hard-core-bdsm-generator-m-drag-m-anima` — `1girl, solo forcas, nude, Simple background, black background, depth o`, `deepthroat,oral,Portrait, (close-up face), Crying, tears, cum, facial,`, `deepthroat,oral,cowboy shot, toilet, forehead, cock in mouth, Stringy `, `after fellatio, Portrait,(close-up mouth), tongue, foam, open mouth, (` · strength `0.85 - 1` (stated) · 2,743 dl · ⬇️2026 Anima model⬇️ ⚠️The Anima model is trained using the same training image data as the Illustri · [source](https://civitai.com/models/645017?modelVersionId=3229257)
- `shibari-sd-xl-ill-anima` — `shibari` · strength not stated · 2,613 dl · The strength of Lora is recommended to be around 0.4. · [source](https://civitai.com/models/591433?modelVersionId=2944205)
- `bondage-pole-anima` **[HF repo only - needs adding to Graydient]** — `bondage pole`, `arms behind back`, `arms above head`, `standing` · strength not stated · 363 dl · Model of a bondage pole. Works with hands above head, and behind back · [source](https://civitai.com/models/849903?modelVersionId=3365899)
- `agura-shibari-shrimp-tie-concept-anima` **[HF repo only - needs adding to Graydient]** — `agurashibari, a rope connects neck and ankles,`, `bound legs, upper body folded toward ankles, bent forward, indian styl` · strength not stated · 260 dl · This LoRA is designed to generate Agura Shibari more consistently in different poses. I've tested it · [source](https://civitai.com/models/3067129?modelVersionId=3492438)

**Krea2 (detailed-krea2)**
- `arms-tied-around-legs-doggystyle-bdsm-bond-krea2` — `bd5m, top-down bottom up, tied up, arms tied to legs, anal sex, anal p`, `Image is shot from side, side view,` · strength `0.7-1.0` (stated) · 3,628 dl · Based on a few training pics, works best with horizontal layouts. Krea 2 Strength: 0.7-1.0 Have fun! · [source](https://civitai.com/models/2358990?modelVersionId=3220184)
- `bondage-outfit-v3-krea2` — `bondage outfit, fluxbondage, 1girl, breasts, solo, nipples, twintails,` · strength `0.8` (stated) · 2,775 dl · Krea2 bondage outfit v3 （Slim harness） Lora type:Krea2 triger：bondage outfit, fluxbondage, prompt：bo · [source](https://civitai.com/models/2053543?modelVersionId=3192079)
- `bondage-gags-megapack-aio-krea2-2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength `1.0` (stated) · 11,216 dl · V2 NOTES:  All prompting instructions remain the same as V1. Fixed a few things that were bugging me · [source](https://civitai.com/models/2767605?modelVersionId=3115420)
- `bondage-gags-megapack-aio-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength `1.0` (stated) · 712 dl · V2 NOTES:  All prompting instructions remain the same as V1. Fixed a few things that were bugging me · [source](https://civitai.com/models/2767605?modelVersionId=3493885)

**MOSS (Moss Image / kromoss)**
- `bondage-gags-megapack-aio-moss` — trigger not stated · strength not stated · 1,878 dl · See example prompts in images. Trained on 10,750 steps 430 images. All images posted with SFT model, · [source](https://civitai.com/models/3009470?modelVersionId=3415104)
- `deep-throat-dildo-gag-moss` — `deep throating deepdilgag`, `dildo gag strapped into throat`, `bulging throat` · strength not stated · 642 dl · Generates big, thick cock gags in the subject's throat. Currently only trained on a pool of female i · [source](https://civitai.com/models/2383141?modelVersionId=3425010)
- `device-bondage-moss` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength `1.0-1.2` (stated) · 413 dl · More complex concept - experimental version. Inspired by kink's device bondage website photoshoots.  · [source](https://civitai.com/models/3064946?modelVersionId=3489420)
- `metal-restraint-frame-for-zib-f1-moss` **[HF repo only - needs adding to Graydient]** — `她被复杂的连为一体的金属环状装置固定，四肢被多条金属环状束缚环套紧紧锁住，双脚高举过头被横向金属环架固定，身体呈前倾状态，乳头和阴部因挤压而`, `She is held in place by an intricate, interconnected metal apparatus. ` · strength not stated · 309 dl · Please leave a review if you like this lora！ 既不美，又何用？是啊，一定是，想，干！ If beauty it doth lack, what purpos · [source](https://civitai.com/models/1682345?modelVersionId=3491584)

- Suggest ingest: [Bondage Suspension](https://civitai.com/models/8762) (illustrious, 92,975 dl) — `suspension` · strength not stated — **downloads 92975 >= 2x best available (38542) in same family+category**
- Suggest ingest: [Erza Scarlet (All Armors & Outfits) (61 Outfits) / Illustrious](https://civitai.com/models/902174) (illustrious, 21,556 dl) — `erz_bwaitress, brown eyes, red hair, long hair, hair over one eye, fak` · strength `0.8 - 1` (stated) — **downloads 21556 >= 2x best available (6777) in same family+category**
- Suggest ingest: [Slave Restraints](https://civitai.com/models/151223) (sdxl, 17,090 dl) — `slave_restraints outfit` · strength not stated — **downloads 17090 >= 2x best available (1359) in same family+category**

### 32. Multiple partners, gangbang, threesome

**Illustrious / NoobAI (Illustrious-XL based)**
- `xxx-gangbang-group-sex-generator-evil-ange-ill` — `1girl, solo forcas, nude, 4+boys, Gangbang, Group Sex, Multiple Boys, ` · strength `0.9-0.6` (stated) · 14,416 dl · This LORA was created to see if it could learn XXX(Evil Engel) and produce hentai anime. With LORA a · [source](https://civitai.com/models/654360?modelVersionId=2110029)
- `spitroast-foot-xl` — `prone bone`, `on stomach`, `defeat`, `humiliation` · strength not stated · 6,956 dl · Ohayo, my hot and kinky people 🔥😈!, I find myself needing to use this intro from now on for my origi · [source](https://civitai.com/models/1336016?modelVersionId=1508669)
- `reverse-spitroast-concept-ill` **[HF repo only - needs adding to Graydient]** — `<lora:reverse-spitroast-v2-illustriousxl-lora-nochekaiser:1>, reverse ` · strength `1.0` (stated) · 2,394 dl · Order a commission here! https://www.fiverr.com/s/vvE412e Support my work by subscribing to patreon! · [source](https://civitai.com/models/2112606?modelVersionId=2616840)
- `sex-slave-training-ill-2` **[HF repo only - needs adding to Graydient]** — `Outfits`, `Sex_Slave_Outfit-1, alternate costume, black harness, black garter str`, `Sex_Slave_Outfit-2, alternate costume, black revealing clothes, black `, `dogeza` · strength `1.0` (stated) · 2,036 dl · Suggested weight：1.0 or less Ver.IL also functions on NoobAI model. Ver.IL V2 can generate multiple  · [source](https://civitai.com/models/684499?modelVersionId=3298404)

**SDXL**
- `straining-expression-il-sd-flux-xl` — `str4in, clenched teeth, sweating, blushing, drool, eyes rolling up` · strength not stated · 240 dl · [source](https://civitai.com/models/1246430?modelVersionId=1405076)
- `double-dildo-deepthroat-il-z-sd-xl` — `Double_dildo_deepthroat` · strength not stated · 129 dl · Have two characters deepthroat a double dildo together. Have fun! · [source](https://civitai.com/models/2356803?modelVersionId=2650703)

**Pony (Pony Diffusion XL)**
- `xxx-gangbang-group-sex-generator-evil-ange-pony` — `1girl, solo forcas, nude, Simple background,  depth of field, indoors,` · strength `0.9-0.6` (stated) · 14,402 dl · This LORA was created to see if it could learn XXX(Evil Engel) and produce hentai anime. With LORA a · [source](https://civitai.com/models/654360?modelVersionId=732074)
- `hentai-gangbang-group-sex-after-sex-xl-spr-pony` — `group sex, after sex, hetero,6+boys,6+penises,veiny penis, 1girl, solo` · strength not stated · 8,000 dl · [source](https://civitai.com/models/581936?modelVersionId=649130)
- `sex-slave-training-pony` **[HF repo only - needs adding to Graydient]** — `sex slave,1girl,solo,chains,black body harness,restrained,shibari,nude`, `sex slave,black bondage costume,1girl,solo,chains,restrained` · strength `1.0` (stated) · 6,204 dl · Suggested weight：1.0 or less Ver.IL also functions on NoobAI model. Ver.IL V2 can generate multiple  · [source](https://civitai.com/models/684499?modelVersionId=766116)

**Anima**
- `group-sex-with-a-large-number-of-boys-anima` — `groupsex_ani,` · strength `0.8` (stated) · 2,457 dl · lora for a group sex with a large number of boys. strength ~0.8. It is better to use landscape form  · [source](https://civitai.com/models/1932245?modelVersionId=3312976)
- `multiple penetration_anima_V1.0` — `multiple boys, multiple penetration, group sex, gangbang, 1girl, anal,` · strength `1.0` (stated) · 1,946 dl · A strength of around 1.0 for Lola is recommended. · [source](https://civitai.com/models/1370965?modelVersionId=2958545)
- `double-anal-penetration-dap-anima` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 375 dl · 1,double anal penetration,ass focus, <lora:DAP_ANIMA:0.6> mmf threesome,threesome, multiple boys,2bo · [source](https://civitai.com/models/3062340?modelVersionId=3485614)

**Krea2 (detailed-krea2)**
- `K_gangbanghelper` — `prompt anything with:`, `gangbang, double penetration, gets double penetrated, anal sex, vagina`, `She is on her back.`, `she is kneeling.` · strength `0.7-1.0` (stated) · 6,569 dl · Krea2 This is a All holes filled-lora. She will have the tendency to always have a penis in her mout · [source](https://civitai.com/models/2240240?modelVersionId=3159235)
- `k_doggystyledp` — `d0ggy,, double penetration, doggystyle, vaginal sex, anal sex, double `, `the girl has sex in doggystyle position and get double penetrated by t` · strength `0.7-1.0` (stated) · 3,896 dl · This is double Penetration in Doggystyle, many think the cowgirl DP is Doggy-version. But no.. Krea  · [source](https://civitai.com/models/2213833?modelVersionId=3156267)
- `double-paizuri-krea2` **[HF repo only - needs adding to Graydient]** — `dblp4izuri`, `double paizuri` · strength `0.8 - 0.9` (stated) · 278 dl · The first double-paizuri LoRA for Krea 2: two women press their breasts together around one shaft, P · [source](https://civitai.com/models/3060011?modelVersionId=3482228)
- `mcbbedridden-krea2-000010.TA_trained` **[HF repo only - needs adding to Graydient]** _(epoch-only)_ — trigger not stated · strength not stated · no source link

**MOSS (Moss Image / kromoss)**
- `trio-for-threesomes-moss` — trigger not stated · strength not stated · 305 dl · Trio is a Krea 2 LoRA trained on 153 captioned images of threesomes.  Start your prompt with one of  · [source](https://civitai.com/models/3040250?modelVersionId=3475732)
- `sleeper-train-twenty-hours-in-a-hard-sleep-moss` — trigger not stated · strength not stated · 223 dl · A Chinese train sleeper car: blue upper and lower berths, folded white quilts, a short metal ladder  · [source](https://civitai.com/models/3030594?modelVersionId=3442735)
- `metal-restraint-frame-for-zib-f1-moss` **[HF repo only - needs adding to Graydient]** — `她被复杂的连为一体的金属环状装置固定，四肢被多条金属环状束缚环套紧紧锁住，双脚高举过头被横向金属环架固定，身体呈前倾状态，乳头和阴部因挤压而`, `She is held in place by an intricate, interconnected metal apparatus. ` · strength not stated · 309 dl · Please leave a review if you like this lora！ 既不美，又何用？是啊，一定是，想，干！ If beauty it doth lack, what purpos · [source](https://civitai.com/models/1682345?modelVersionId=3491584)

- Suggest ingest: [Multiple insertion / penetration](https://civitai.com/models/89125) (pony, 36,633 dl) — `multiple penetrations`, `multiple insertions`, `anal object insertion`, `vaginal object insertion` · strength not stated — **downloads 36633 >= 2x best available (14402) in same family+category**
- Suggest ingest: [Fondled](https://civitai.com/models/705447) (illustrious, 30,962 dl) — `1girl surrounded by males, girl sandwiched by boys, group, multiple bo`, `groping,`, `breast grab,`, `fingering,` · strength `0.5-0.8` (stated) — **downloads 30962 >= 2x best available (9704) in same family+category**
- Suggest ingest: [Mtu Virus](https://civitai.com/models/57573) (illustrious, 29,967 dl) — `mtu virus`, `multiple views` · strength not stated — **downloads 29967 >= 2x best available (9653) in same family+category**

### 33. Backgrounds, rooms and environments

**Illustrious / NoobAI (Illustrious-XL based)**
- `backgroundpurple-nightclub-ill` — `nightclub` · strength not stated · 3,749 dl · The 'nightclub' tag works in regular Illustrious, but I wanted something slightly more defined and p · [source](https://civitai.com/models/1232013?modelVersionId=1388252)
- `jav-1girl-1boy-hetero-bathroom-pov-sex-gen-ill` — `1girl, nude, solo focus, looking at viewer, wet body,  1boy, pov sex, ` · strength not stated · 3,470 dl · This LoRa has learned JAV of Japanese style bathroom POV SEX. ❤In Japan, if you rent a private bathr · [source](https://civitai.com/models/2089710?modelVersionId=2364345)
- `studio-scirocco-noeighteen-artist-style-ill` **[HF repo only - needs adding to Graydient]** — `noeit` · strength `1` (stated) · 252 dl · The model I think is fairly self explanatory. https://vocaroo.com/1dCKgpymuk1M Back to my devilish t · [source](https://civitai.com/models/1888476?modelVersionId=2137549)
- `spike-dildo-xray-scene-ill` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 132 dl · test · [source](https://civitai.com/models/2540434?modelVersionId=2855061)

**SDXL**
- `atomicpunk-interior-buildings-ad-xl` — `AtoPunInt`, `interior` · strength not stated · 47 dl · [source](https://civitai.com/models/2949992?modelVersionId=3340943)
- `miami-beach-hotel-interior-background-ad-xl` — `MiaBeaHotInt`, `interior` · strength not stated · 35 dl · [source](https://civitai.com/models/2819289?modelVersionId=3180166)

**Pony (Pony Diffusion XL)**
- `milf-city-sexy-milfs-mature-moms-and-couga-pony` — `MilfCity` · strength not stated · 629 dl · I wanted a good MILF lora that could do both elegant and trashy older women. Have fun. Be responsibl · [source](https://civitai.com/models/1983105?modelVersionId=2244787)
- `niconico-head-office-shibuya-pony` — `niconicohonsya, (three-storey building), blue sky, fence,lamppost, out` · strength not stated · 426 dl · [source](https://civitai.com/models/629919?modelVersionId=704256)
- `deshira-the-lust-city-pony` **[HF repo only - needs adding to Graydient]** — `deshira`, `dark skin`, `very dark skin`, `lips` · strength not stated · 158 dl · [source](https://civitai.com/models/526495?modelVersionId=584979)
- `nerdy-scene-pony` **[HF repo only - needs adding to Graydient]** — `f4mi` · strength not stated · 41 dl · [source](https://civitai.com/models/2549406?modelVersionId=2865015)

**Anima**
- `japanese-school-hallway-background-ad-anima` — `JapHal` · strength `0.8 to 1.25` (stated) · 328 dl · This is an Anima lora for Japanese School Hallway backgrounds. The samples largely came from anime l · [source](https://civitai.com/models/2976615?modelVersionId=3373714)
- `meeting-room-anima` — `m33t1ng`, `indoors, long table, window, chairs, ceiling light, cityscape` · strength not stated · 305 dl · Creates a meeting room / board room background Trigger: m33t1ng Additional: indoors, long table, win · [source](https://civitai.com/models/2956232?modelVersionId=3348667)
- `sce-japan-studio-project-siren-gravity-rus-anima` **[HF repo only - needs adding to Graydient]** — `malebolgia` · strength `1` (stated) · 114 dl · The model I think is fairly self explanatory. So, this may be me talking out of my ass because I don · [source](https://civitai.com/models/3026936?modelVersionId=3437873)
- `hina-soft-kurohina-injoku-studio-saisyuu-t-anima` **[HF repo only - needs adding to Graydient]** — `kurohina` · strength not stated · 92 dl · The model I think is fairly self explanatory. So I saw a bizarre phenomena of some underground rappe · [source](https://civitai.com/models/2961832?modelVersionId=3355498)

**Krea2 (detailed-krea2)**
- `Nightmare_Grunge_Krea_2_Version_epoch_9` — trigger not stated · strength `0.5 to 1` (stated) · 1,769 dl · Many models are very "clean" and "bright"- grunge, dirt, darkness and atmospheric horror details are · [source](https://civitai.com/models/2804228?modelVersionId=3161763)
- `cuckold-scene-concept-krea2` — `cuckold session` · strength not stated · 1,295 dl · Cuckold / hotwife concept LoRA for photorealistic multi-person scenes. Trained to reproduce cuckold  · [source](https://civitai.com/models/2893135?modelVersionId=3271126)

**MOSS (Moss Image / kromoss)**
- `locker-room-v3103-moss` — trigger not stated · strength not stated · 522 dl · A gym or team locker room: full rows of lockers on both walls, some doors open with clothes hanging  · [source](https://civitai.com/models/3030890?modelVersionId=3443103)
- `ktv-room-drunk-enough-to-sing-anything-moss` — trigger not stated · strength not stated · 443 dl · A realistic Chinese karaoke (KTV) private room: a dark leather sectional sofa, a long black marble-p · [source](https://civitai.com/models/3029121?modelVersionId=3440713)
- `rapapa-a-city-gyaru-showed-up-at-a-rural-a-moss` **[HF repo only - needs adding to Graydient]** — `malebolgia` · strength `1` (stated) · 102 dl · The model I think is fairly self explanatory Back to onion soup, ran out of cash for anything too fa · [source](https://civitai.com/models/3066287?modelVersionId=3491265)

- Suggest ingest: [Character Design Sheet (HELPER) (3-PERSPECTIVES)+(COLOR PALETTE) - Z-I](https://civitai.com/models/100435) (illustrious, 103,141 dl) — `CharacterDesignIllustrious,,`, `reference sheet, simple white background, (color guide:1.2), (multiple` · strength not stated — **downloads 103141 >= 2x best available (24024) in same family+category**
- Suggest ingest: [T-Rex Studio V2 NEW!!- Hentai +18 - / STYLE / PONY XL / Illustrious XL](https://civitai.com/models/960593) (illustrious, 76,380 dl) — `TRexStyle,,`, `(anime coloring, anime screencap), shiny skin,,` · strength not stated — **downloads 76380 >= 2x best available (24024) in same family+category**
- Suggest ingest: [Dark Ghibli Fairytales](https://civitai.com/models/1349631) (anima, 27,289 dl) — `Studio Ghibli Dark Fairytale` · strength not stated — **downloads 27289 >= 2x best available (10402) in same family+category**

### 34. Character sheets, multi-view, reference layouts

**Illustrious / NoobAI (Illustrious-XL based)**
- `character-design-sheet-flux-ill` — `multiple views`, `characterDesignSheetQuiron`, `characterDesignSheetxQuiron` · strength `0.7 - 1.3` (stated) · 5,338 dl · 👑 Character design sheet - Illustrious - LORA 👑 ⚙️🔧Model base: Illustrious Based on Illustrious this · [source](https://civitai.com/models/834362?modelVersionId=1838736)
- `reference-sheet-illustriousxl-lora-nochekaiser` — `<lora:reference-sheet-illustriousxl-lora-nochekaiser:1>, reference she` · strength `1.0` (stated) · 1,180 dl · Order a commission here! https://www.fiverr.com/s/vvE412e Support my work by subscribing to patreon! · [source](https://civitai.com/models/2799724?modelVersionId=3156120)
- `0-il-johnny-ko-ingrid0-ill` **[HF repo only - needs adding to Graydient]** — `Johnny_ko`, `j_Ingrid` · strength not stated · 488 dl · https://tensor.art/models/996824076376884540 こちらのモデルは、転載を許可したものです。通報などは行わないようお願いします。 Dear Non-Japane · [source](https://civitai.com/models/1428853?modelVersionId=1615036)
- `ingrid-gopp-ill` **[HF repo only - needs adding to Graydient]** — `J_rdn,Gopp,old man,wrinkled skin,fat man,grey hair,forehead, short hai`, `J_rdn,Ingrid_0,parted bangs,blonde hair,blue eyes,twintails,red hair b` · strength not stated · 144 dl · The creation of NSFW images is prohibited for any reason whatsoever. エロ画像は禁止だ、下着も禁止だ!w コメントも、節度を持って。 · [source](https://civitai.com/models/2620403?modelVersionId=2971379)

**Anima**
- `multiview-of-licking-penis-anima` — `multiview of licking penis anima` · strength `0.9` (stated) · 1,215 dl · multiple view of a girl licking penis. strength ~ 0.9. 2026.8.27 add 'Anima' examples of prompts, mu · [source](https://civitai.com/models/1746990?modelVersionId=3271432)
- `Multiview` — `multiview`, `multiple views, simple background, white background, spread legs, lyin` · strength not stated · 935 dl · lora for pure laziness tag: multiview · [source](https://civitai.com/models/2615809?modelVersionId=2937013)

**Krea2 (detailed-krea2)**
- `character-sheet-helper-krea2` — `FBcs` · strength `0.6` (stated) · 4,565 dl · This model is designed to help you build a character sheet for a character you plan to train, create · [source](https://civitai.com/models/2933017?modelVersionId=3319758)
- `krea2_charactersheet_full_v1` — `Follow the prompt template I left in the workflow.` · strength not stated · 3,182 dl · TripleView is a LoRA trained on approximately 300 character sheet samples, with a strong focus on ge · [source](https://civitai.com/models/2764727?modelVersionId=3203877)
- `backyard-hot-tub-see-through-water-panel-krea2` **[HF repo only - needs adding to Graydient]** — trigger not stated · strength not stated · 352 dl · Realistic photos of a square backyard hot tub from eye level, a high three-quarter angle or straight · [source](https://civitai.com/models/3059879?modelVersionId=3482067)
- `sigrid-blackened-grace-krea2` **[HF repo only - needs adding to Graydient]** — `Sigrid`, `gothic` · strength not stated · 201 dl · A gothic queen built for darkness, dominance, and dramatic beauty. · [source](https://civitai.com/models/2899732?modelVersionId=3278672)

**MOSS (Moss Image / kromoss)**
- `famegrid-z-image-realism-moss` — `famegrid` · strength `1.0–2.0` (stated) · 1,146 dl · All gallery images were generated using the preview model and workflow linked below. 🔥 New Release — · [source](https://civitai.com/models/2088956?modelVersionId=3478421)
- `person-file-a-dead-serious-profile-sheet-f-moss` — trigger not stated · strength not stated · 709 dl · A vertical profile / dossier sheet: big headline, ID photo, data table (name, age, height and so on) · [source](https://civitai.com/models/3018066?modelVersionId=3426379)

- Suggest ingest: [BFS - Best Face Swap](https://civitai.com/models/2027766) (krea2, 110,251 dl) — `body_swap: replace the person with the reference person.` · strength not stated — **downloads 110251 >= 2x best available (32481) in same family+category**
- Suggest ingest: [Character Design Sheet (HELPER) (3-PERSPECTIVES)+(COLOR PALETTE) - Z-I](https://civitai.com/models/100435) (illustrious, 103,141 dl) — `CharacterDesignIllustrious,,`, `reference sheet, simple white background, (color guide:1.2), (multiple` · strength not stated — **downloads 103141 >= 2x best available (24024) in same family+category**
- Suggest ingest: [character sheet](https://civitai.com/models/368139) (pony, 30,253 dl) — trigger not stated · strength not stated — **downloads 30253 >= 2x best available (7066) in same family+category**

---

## Andrew's proven stacks

See `guides/andrew-proven-stacks.md` (detailed-krea2 identity/anatomy stack; kromoss benchmark stack).

## Keeping this current

Weekly: `bash scripts/update.sh` (see `UPDATING.md`): re-lists all Octavian123 HF repos, looks up new files on CivitAI, merges newly published LoRAs as candidates, rebuilds this skill and the catalogs, and pushes. Weights are never downloaded or ingested by it.
