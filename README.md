# EffluxPumpDB v1

A cross-kingdom, compound-centred database of efflux-pump interactions:
**40,085 primary records · 13,461 compounds · 38 canonical pumps (58 systems) ·
1,681-row pump registry · 93.04% DOI coverage.**

Records link compounds to bacterial, fungal and human/cancer efflux pumps with
assay-aware roles (substrate, inhibitor, potentiator, binder, permeabiliser,
modulator, inducer, expression suppressor, uncoupler, inactive, ambiguous),
evidence grades (A/B/C/U), assay context and full provenance. Sources:
ChEMBL, BindingDB, PubChem BioAssay, CARD, UniProt, TCDB, Europe PMC, plus six
manually curated classic efflux-pump inhibitor records.

Role validation: development sample 238/300 (79.3%); after mechanistic rule
revision, fresh unseen sample **256/300 (85.3%)**, second-pass curation.
BmrA has zero records in structured sources (no ChEMBL target) — not zero
biology; literature curation (e.g. clomipramine, DOI 10.1002/cbic.202500937)
is queued for v1.1 and not counted in v1.

## Reproduce

Open `EffluxPumpDB_v1_SINGLE.ipynb` in Google Colab and **Run all** — no input
files needed. It harvests live sources and downloads an outputs zip. A live
rerun is a new version, not v1, because source APIs drift; cite the version
and run manifest used.

## Data

The frozen v1 data package,
`EffluxPumpDB_v1_outputs_SUBMISSION_READY.zip`
(SHA-256 `0a698cebad44b3fbb7f71a6cd6ff41ee3ece865847f2f6faf14d352bd94736d7`),
is committed in this repository (from v1.0.1) and attached to the GitHub
release, so the Zenodo archive contains the complete data package together
with the notebook, licences and metadata, under CC BY-SA 3.0. Unzip it and
start with `data/interactions_primary.csv`; see `DATA_DICTIONARY.md`.

## Licences

- Code (notebook): MIT — see `LICENSE`.
- Integrated data: CC BY-SA 3.0 — see `DATA_LICENSE.md`.
- CARD/TCDB: exclude-and-cite — identifiers, provenance and citation only in
  exported files; full content harvested live at run time. See
  `LICENCE_ATTRIBUTION.md`.
- Manuscript (bioRxiv): CC BY 4.0.

## Authors

Festus Oladayo Ogungbemiro; Felix Oladele Okunlola (corresponding);
Love Amarachi Onyekwere; Jane Oowo Anebi; Peace Abiodun Olajide;
Torkuma Solomon Tsegba; Ayomide Hassan Labulo; Joshua Afolabi Ogunleye; Sesugh Henry Targba; Evna Pereira.
See `CITATION.cff`.
