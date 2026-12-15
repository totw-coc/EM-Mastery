# Permanent resource folders

Place files in the matching folders, then commit them to GitHub. The website can link to repository files using relative paths such as `assets/resources/guidelines/sepsis-pathway.pdf`.

- `resources/guidelines/` — local and international pathways, guidelines, protocols you are permitted to redistribute.
- `resources/notes/` — your own revision notes and summaries.
- `resources/references/` — bibliographies and permitted reference material.
- `resources/lectures/` — teaching slides and handouts you have permission to share.
- `images/ecg/`, `radiology/`, `ultrasound/`, `clinical/`, `procedures/` — de-identified educational images only.
- `questions/mcq/` — MCQ JSON banks. Add each JSON filename to `questions/mcq/index.json` under `banks`.
- `questions/ospe/index.json` and `questions/oral/index.json` — station/scenario manifests.
- `cases/index.json` and `medications/index.json` — structured learning manifests.

Keep files reasonably sized. Never commit identifiable patient data, confidential hospital documents, or copyrighted textbooks/paid question banks unless you have explicit redistribution rights.
