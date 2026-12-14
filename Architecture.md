# Architecture

[Home](Home)

## Ownership boundaries

One shared Kristal charter (`urn:kristal:state:charte-universelle`, candidate 0.1.0) defines four dimensions, sixteen domains and 128 themes. The 27 specialized notions are separate lexical targets. Kristal retains semantic identity; Médiathèque maintains documents, source preservation, occurrences and statistical links. No new Kristal identity is created from a statistical result.

The shared engine `mediatheque` contains reusable Python services, Streamlit UI, tools and tests. `mediatheque-catho` is a sibling private instance with its own data and opt-in configuration. `Corpus_Catholicum` owns the acquisition and Latin compilation pipeline. Textometry 1.0 extends the engine's existing contract (0.5.1 in the reference snapshot); it does not supersede the engine's independent versioning.

```mermaid
flowchart TD
    A[Kristal charter: 128 themes] --> B[Shared Médiathèque services]
    B --> C[Catholic instance: local configuration]
    C --> D[Read-only Latin index and statistics]
    C --> E[TEI catalog and receipts]
    D --> F[Verified original text objects]
    E --> F
    E --> G[Verified source XML]
```

## Storage and data contracts

| Location | Responsibility |
|---|---|
| `01_DB/koa_mediatheque.sqlite` | Native library catalog; no Textometry schema migration |
| `01_DB/thematic-local-la.sqlite` | Latin lexical postings and additive statistics |
| `01_DB/thematic-local.sqlite` | Existing independent English index |
| `textometry.instance.toml` | Explicit corpus-root selection |
| `04_EXPORTS/thematic-local-la/textometry/` | Local statistical, calibration and TEI reports |
| Corpus `02_STORAGE/catholiccorpus-latin/` | Local text objects, XML, receipts and TEI catalog |

The consultation engine opens SQLite read-only with query-only protection. Acquisition and compilation are explicit offline operations. The normal UI does not rewrite the source objects or rebuild the index.

## Main source modules

Paths relative to the shared engine: `06_GUI/koa_mediatheque_gui/pages/09_Textometrie.py` is the entry point. Under `06_GUI/koa_mediatheque_gui/koa_mediatheque/services/`, `textometry_service.py` handles validated access; `textometry_mesh.py`, `textometry_map.py`, `textometry_relations.py`, `textometry_bibliography.py` and `textometry_tei.py` support their respective research functions. `textometry_structure.py`, `textometry_structure_search.py` and `textometry_structure_compare.py` handle editorial statistics, intersection and comparison. Associated UI modules implement navigation. Audit tools live in `05_TOOLS/`, tests in `tests/python/`.

The `latin-mesh-0.1.0`, `textometry-0.2.0`, `tei-0.8.0` and editorial reference formats remain stable in release 1.0. No all-pairs document similarity matrix or permanent division-by-theme matrix is materialized.
