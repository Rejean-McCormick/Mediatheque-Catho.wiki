# Research Workflow

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The acquisition workspace, common Médiathèque engine and mediatheque-catho instance have separate roles. Private text/XML objects and receipts are not source code or wiki attachments. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


[Home](Home)

## Research spaces

| UI label | Purpose |
|---|---|
| Recherche simple | Select a theme, candidate lemma or specialized notion; filter and rank positive document profiles |
| Recherche croisée | Intersect two to eight targets in a document or a fixed 200-word block |
| Explorer un document | Inspect a multitheme profile and highlighted local source occurrences |
| Références et historique | Reopen persistent passage references and recent session navigation |
| Cartographie | Explore universal theme maps, co-occurrence links and local profiles |
| Relations | Inspect communities, paths and related documents or passages |
| Bibliographie | Browse source metadata, candidate groups, work families and TEI assertions |
| Structure | Navigate real editorial hierarchy, run cross-theme division searches and compare divisions |

## A research session

1. Select a target and start with Exhaustive search to see all positive documents. Use calibrated presets only when available.
2. Open a result and inspect original spellings, context and alternative lexical associations. A highlight is a lexical match, not a contextual interpretation.
3. Open the authentic editorial context where alignment is available. Navigate the parent, children or neighboring divisions by XML path.
4. To find passages with several themes, use structural cross-search with two to eight themes, a minimum count, a minimum length and chosen TEI tags. It examines all eligible candidate documents, reports the total number of matching divisions, and retains up to 1,000 best results in the UI.
5. Add two to four divisions to the comparison selection. Compare the 128-theme profiles, including zero-valued themes. Related-division retrieval is bounded by a document shortlist, not a corpus-wide exhaustive nearest-neighbor search.
6. Export a selection JSON and reopen it in a later session. Review the original context before citing or drawing historical conclusions.

The same position can satisfy multiple selected themes. Intersections, co-occurrence statistics and semantic equivalence are different concepts. Nested editorial ranges are independent search results, not additive occurrence totals.

Bibliographic labels and work families are source-derived candidates, not resolved author identities. TEI assertions may provide stronger source evidence; a date recorded in a source is not necessarily a date of composition. Human review remains essential.
