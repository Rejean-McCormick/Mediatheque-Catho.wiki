# Data Rights and Maintenance

[Home](Home)

The Latin baseline was assembled from CatholicCorpus, including Corpus Corporum material, for local non-commercial research. The pipeline preserves source provenance, rights and redistribution review status. The project distributes tools and documentation, not corpus documents. Download access is not permission to redistribute, and neither a statistical profile nor a diagnostic automatically grants publication rights.

Reference sources:

- [CatholicCorpus project](https://github.com/CatholicCorpus/catholiccorpus)
- [Source rights notes](https://github.com/CatholicCorpus/catholiccorpus/blob/main/LICENSE_NOTES.md)
- [Extracted texts dataset](https://huggingface.co/datasets/CatholicCorpus/catholiccorpus-text)
- [XML source dataset](https://huggingface.co/datasets/CatholicCorpus/catholiccorpus)
- [Corpus Corporum](https://mlat.uzh.ch/home)

The reference acquisition used pinned TXT revision `6d19399edce032b802c96b0f193e7ebae8c17a66` and XML revision `cf8987c4b5cd2918a959800fa526a94fc0efcf24`. The original attribution to Corpus Corporum and the University of Zurich is preserved in the source records.

## Maintenance rules

Keep source texts, XML, private receipts, databases, calibration, generated banks, exports, credentials and backups outside public Git history. Review staged files before publishing; `.gitignore` cannot remove already tracked files. Preserve the manifest, hashes, index identity and all data needed to reproduce the baseline in private backups.

Do not rerun acquisition or compilation for a documentation update or routine consultation. Use read-only audits first. For newly authorized TEI acquisition, `Run-TEI.py` provides `Plan`, `Pilot`, `Build` and `Status`; `Refine-TEI.py` supports explicit local refinement with `--apply`. These operations are not part of ordinary browsing. Respect access refusals, rate limits and source terms; do not bypass XML parser protections to eliminate exceptions artificially.

Before any permitted source update, stop the relevant Médiathèque process, verify provenance and licensing, and preserve the previous baseline. Changing lexical rules, sources, or positional normalization requires an appropriate new compilation identity and qualification.
