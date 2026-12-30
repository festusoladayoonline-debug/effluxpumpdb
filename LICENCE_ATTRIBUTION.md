# Licence & attribution

Package-level recommendation: **CC BY-SA 3.0** for the integrated data files (ChEMBL share-alike propagates; do NOT label the whole package CC BY 4.0/CC0). Code may be MIT separately.

| source | records | licence | share_alike | attribution | redistribution | gate |
| ChEMBL | 32695.0 | CC BY-SA 3.0 | True | Cite ChEMBL release + DOI per record | Allowed with attribution; adaptations share-alike | PASS_WITH_SHARE_ALIKE |
| BindingDB | 5269.0 | CC BY (BindingDB curation); ChEMBL-derived rows CC BY-SA 3.0 | True | Cite BindingDB; origin per row not stated in REST export | Treat mixed export as CC BY-SA 3.0 (conservative) | PASS_WITH_SHARE_ALIKE |
| PubChem BioAssay | 2115.0 | NCBI public domain; depositor terms may apply | False | Cite PubChem AID/CID + original DOI/PMID | Allowed; retain provenance, check depositor for bulk reuse | PASS_WITH_PROVENANCE |
| Manual curation (classic EPI) | 6.0 | Original curation; facts/DOI citations | False | Cite original papers (DOI in record) | Allowed as part of share-alike package | PASS |
| CARD (registry) | 333.0 | Exclude-and-cite (Festus decision 30 Dec 2026): CARD terms allow academic non-commercial unmodified reproduction, ontology CC-BY; no copied CARD content is deposited | False | CARD (Comprehensive Antibiotic Resistance Database), McMaster University; https://card.mcmaster.ca | Identifiers/provenance/citation only in exported files; full content harvested live at run time | PASS_EXCLUDE_AND_CITE |
| UniProt (registry) | nan | CC BY 4.0 | False | Cite UniProt | Allowed with attribution | PASS |
| TCDB (registry) | 266.0 | Exclude-and-cite (Festus decision 30 Dec 2026): no clear TCDB redistribution licence found; no copied TCDB content is deposited | False | TCDB (Transporter Classification Database), Saier lab; https://www.tcdb.org | Identifiers/provenance/citation only in exported files; full content harvested live at run time | PASS_EXCLUDE_AND_CITE |
| Europe PMC (queue metadata) | nan | Metadata/abstracts per article licence | False | Cite DOI/PMID; do not redistribute full text | Queue metadata only | PASS_METADATA_ONLY |

Manual-confirm gates (CARD, TCDB terms) must be checked on the deposit date, the flags in the setup cell set to True, and this cell re-run before Zenodo. This register is a workflow gate, not legal advice.
