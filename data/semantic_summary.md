# Semantic LoRA catalog summary

Built 2026-11-30 by `scripts/build_semantic.py` from `data/loras.jsonl`, the AIOps library snapshot and the ingest plans. Only LoRAs with an explicit loli/shota/underage-type term in their own name, triggers or tags (or a forbidden identity) are excluded. 2262 entries are kept but flagged `minor_coded` (canonically minor/school-age characters, age sliders/de-aging, ingest-review safety skips, or a child term in the description): the matcher offers them only for SFW prompts and never stacks them with NSFW/anatomy LoRAs. 12425 entries are marked `nsfw`.

| family | entries | on Graydient | own (onemoreepoch) | no trigger | with semantic tags |
|---|---:|---:|---:|---:|---:|
| illustrious | 15475 | 14899 | 53 | 3172 | 14604 |
| anima | 6129 | 6057 | 39 | 1224 | 5703 |
| krea2 | 5744 | 5628 | 99 | 1811 | 5359 |
| moss | 2243 | 2225 | 20 | 556 | 1653 |
| sdxl | 557 | 556 | 0 | 276 | 342 |
| pony | 6172 | 6119 | 2 | 1173 | 5847 |
| flux | 255 | 229 | 5 | 72 | 229 |
| zimage | 182 | 174 | 0 | 47 | 151 |
| qwen | 67 | 66 | 0 | 35 | 63 |
| chroma | 15 | 14 | 0 | 3 | 13 |
| unknown | 128 | 34 | 0 | 95 | 99 |
| **total** | 36967 | 36001 | 218 | 8464 | 34063 |

Entries per semantic category: subject/character 18308, concept/intent 16241, clothing/outfit 9100, expression 2452, object/prop 4574, pose/action/camera 4768, style/medium 22693, anatomy 14347.

Excluded while building: explicit minor term / forbidden identity in name/triggers/tags 16, intermediate epoch (final kept) 317, KB excluded (explicit minor term / forbidden identity / not a LoRA) 47.

Fields: slug, family, base_model, name, triggers (empty = no trigger; registered on Graydient by slug), weight (+source), source_url, creator (onemoreepoch = Andrew's own), ingest_date, availability{graydient,hf,raid}, role, semantic{category:[tags]}.
