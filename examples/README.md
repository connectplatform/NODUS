# Examples

## `scientific_paper_schema.json`

JSON Schema (Draft 2020-12) describing a **machine-first abstract** of a scientific paper: identity, claims, relations, cognitive map, etc. Validators: use any JSON Schema implementation with this file as the schema.

**ID in file:** `https://zemna.ai/schemas/scientific-paper/v1.0.0` (legacy identifier; a NODUS-wide `$id` may be unified in a later release).

## `scientific_paper_instance_medical_ai.json`

A **NODUS-filled** instance of a real article:

- **Title (short):** Integrating AI into preclinical medical skills (curriculum design; theoretical framework and applications).  
- **Source document:** `Integrating_AI_into_Preclinical_Medical_Skills-Dang_Thanh.docx` (as recorded in `._meta.source_file`).

**Query helpers** live under `._meta.query_hints` — use those strings as a starting point for `jq` filters.

**Note:** Filling was assisted by an LLM with stated confidence in `._meta.fill_confidence`; treat critical fields as **subject to human verification** if you reuse this in production.

---

## Try these

```bash
jq '._meta.query_hints' scientific_paper_instance_medical_ai.json
```

```bash
jq '.knowledge_architecture.claims[0:3]' scientific_paper_instance_medical_ai.json
```

```bash
jq -r '.identity.title' scientific_paper_instance_medical_ai.json
```

Run from the `examples/` directory or pass the full path to the file.
