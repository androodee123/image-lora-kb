# Semantic LoRA catalog summary

Built 2026-12-19 by `scripts/build_semantic.py` from `data/loras.jsonl`, the AIOps library snapshot and the ingest plans. Only LoRAs with an explicit loli/shota/underage-type term in their own name, triggers or tags (or a forbidden identity) are excluded. 2299 entries are kept but flagged `minor_coded` (canonically minor/school-age characters, age sliders/de-aging, ingest-review safety skips, or a child term in the description): the matcher offers them only for SFW prompts and never stacks them with NSFW/anatomy LoRAs. 16328 entries are marked `nsfw`.

| family | entries | on Graydient | own (onemoreepoch) | no trigger | with semantic tags |
|---|---:|---:|---:|---:|---:|
| illustrious | 19487 | 18847 | 53 | 5121 | 18180 |
| anima | 7284 | 7200 | 39 | 1711 | 6690 |
| krea2 | 6303 | 6185 | 99 | 2105 | 5847 |
| moss | 2551 | 2533 | 20 | 701 | 1910 |
| sdxl | 642 | 641 | 0 | 300 | 418 |
| pony | 6928 | 6873 | 2 | 1474 | 6514 |
| flux | 255 | 229 | 5 | 72 | 229 |
| zimage | 182 | 174 | 0 | 47 | 151 |
| qwen | 67 | 66 | 0 | 35 | 63 |
| chroma | 15 | 14 | 0 | 3 | 13 |
| unknown | 183 | 34 | 0 | 150 | 150 |
| **total** | 43897 | 42796 | 218 | 11719 | 40165 |

Entries per semantic category: subject/character 21062, concept/intent 20118, clothing/outfit 10872, expression 2933, object/prop 5864, pose/action/camera 6339, style/medium 24955, anatomy 17734.

Excluded while building: explicit minor term / forbidden identity in name/triggers/tags 16, intermediate epoch (final kept) 316, KB excluded (explicit minor term / forbidden identity / not a LoRA) 47.

Fields: slug, family, base_model, name, triggers (empty = no trigger; registered on Graydient by slug), weight (+source), source_url, creator (onemoreepoch = Andrew's own), ingest_date, availability{graydient,hf,raid}, role, semantic{category:[tags]}.
