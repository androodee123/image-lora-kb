# Semantic LoRA catalog summary

Built 2026-12-07 by `scripts/build_semantic.py` from `data/loras.jsonl`, the AIOps library snapshot and the ingest plans. Only LoRAs with an explicit loli/shota/underage-type term in their own name, triggers or tags (or a forbidden identity) are excluded. 2266 entries are kept but flagged `minor_coded` (canonically minor/school-age characters, age sliders/de-aging, ingest-review safety skips, or a child term in the description): the matcher offers them only for SFW prompts and never stacks them with NSFW/anatomy LoRAs. 13188 entries are marked `nsfw`.

| family | entries | on Graydient | own (onemoreepoch) | no trigger | with semantic tags |
|---|---:|---:|---:|---:|---:|
| illustrious | 15962 | 15351 | 53 | 3273 | 15079 |
| anima | 6391 | 6317 | 39 | 1260 | 5957 |
| krea2 | 5947 | 5832 | 99 | 1886 | 5552 |
| moss | 2323 | 2305 | 20 | 577 | 1731 |
| sdxl | 593 | 592 | 0 | 281 | 378 |
| pony | 6403 | 6348 | 2 | 1196 | 6070 |
| flux | 255 | 229 | 5 | 72 | 229 |
| zimage | 182 | 174 | 0 | 47 | 151 |
| qwen | 67 | 66 | 0 | 35 | 63 |
| chroma | 15 | 14 | 0 | 3 | 13 |
| unknown | 164 | 34 | 0 | 131 | 134 |
| **total** | 38302 | 37262 | 218 | 8761 | 35357 |

Entries per semantic category: subject/character 18970, concept/intent 17102, clothing/outfit 9620, expression 2552, object/prop 4850, pose/action/camera 5171, style/medium 23245, anatomy 15222.

Excluded while building: explicit minor term / forbidden identity in name/triggers/tags 16, intermediate epoch (final kept) 316, KB excluded (explicit minor term / forbidden identity / not a LoRA) 47.

Fields: slug, family, base_model, name, triggers (empty = no trigger; registered on Graydient by slug), weight (+source), source_url, creator (onemoreepoch = Andrew's own), ingest_date, availability{graydient,hf,raid}, role, semantic{category:[tags]}.
