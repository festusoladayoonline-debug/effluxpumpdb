# Data dictionary (key fields)

- `interactions_primary.csv`: one row per primary observation (duplicates flagged
  in `interactions_all_provenance.csv` via `primary_observation`).
- `pump_canonical_v1`: canonical pump name after alias merging; `pump_name` keeps
  the source name; `pump_system_id` = canonical pump + organism.
- `role_inferred`: substrate / inhibitor / binder / inducer / modulator /
  potentiator / permeabiliser / uncoupler / expression_suppressor / inactive /
  ambiguous. BindingDB affinity = binder (evidence B), not proven inhibition.
- `evidence_grade`: A direct transport/binding · B whole-cell · C growth/docking ·
  U unknown. `role_confidence`: high/medium/low rule confidence.
- Assay-context fields (`strain_or_cell_line`, `partner_drug`,
  `test_concentration`, `controls`, `transport_direction`, `substrate_probe`,
  `compound_origin`, `pubchem_cid`): explicit `not_reported` where unstated.
- `observation_key`: InChIKey|canonical pump|DOI|type|value|text value.
- `pump_registry.csv`: `registry_class` = characterised_drug_efflux /
  curated_candidate / putative_non_drug_appendix.
- `literature_curation_queue.csv`: papers awaiting manual curation; not interactions.
