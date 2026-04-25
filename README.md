# NODUS

**NODUS** (Networked Object Description and Universal Schema) is a **jq- and rg-friendly JSON** representation layer for **scientific and technical documents**—so agents and tools can address structure (claims, evidence, concepts) without treating every paper as an opaque text blob.

- **Repository:** <https://github.com/connectplatform/NODUS>  
- **Contact:** <mailto:ray@ringdom.org>  
- **Preprint (when live):** `https://arxiv.org/abs/XXXX.XXXXX` — subjects **cs.AI**, **cs.IR**, **cs.DL** (replace `XXXX.XXXXX` after arXiv posts)

This repo ships a **JSON Schema** for a machine-first “scientific paper” view plus a **worked example** (medical education / AI in curriculum) you can query immediately.

**License:** GNU General Public License v3.0 — see [LICENSE](LICENSE).

---

## 60-second proof (local clone)

```bash
jq -r 'keys[]' examples/scientific_paper_instance_medical_ai.json
```

```bash
jq -r 'keys[]' examples/scientific_paper_instance_medical_ai.json | rg 'claim|identity|cognitive|knowledge|concept'
```

**One-line summary** embedded in the example:

```bash
jq -r '.cognitive_map.one_line' examples/scientific_paper_instance_medical_ai.json
```

**List central concepts:**

```bash
jq -r '.conceptual_space.key_concepts[] | select(.role == "central") | .term' examples/scientific_paper_instance_medical_ai.json
```

`jq` install: [https://jqlang.github.io/jq/](https://jqlang.github.io/jq/) · `rg`: [https://github.com/BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep)

---

## What’s in `examples/`

| File | Role |
|------|------|
| [examples/scientific_paper_schema.json](examples/scientific_paper_schema.json) | JSON Schema (draft 2020-12) for the scientific-paper NODUS shape. |
| [examples/scientific_paper_instance_medical_ai.json](examples/scientific_paper_instance_medical_ai.json) | A filled NODUS instance: *Integrating AI into Preclinical Medical Skills…* (see `_meta` for source file name and `query_hints` for more `jq` entry points). |

The instance is a **structural encoding** of the underlying research article for tooling and RAG; it does not replace the original publication. **Credit** belongs to the paper’s authors (see `identity.authors` in the JSON).

---

## Cite

- Use GitHub [Cite this repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-citation-files) once `CITATION.cff` is on the default branch, and/or  
- Cite the arXiv entry when the preprint is public.

---

## Roadmap (high level)

- More public example instances and tighter schema/corpus releases as the specification stabilizes.  
- arXiv metadata and version tags will track the paper + schema revisions.

For implementation checklists used while launching this repo (metadata freeze, Zenodo, HF, etc.), maintainers can follow an internal runbook; this README stays **public and vendor-neutral**.
