# TEI and Editorial References

[Home](Home)

Text Encoding Initiative (TEI) XML provides source assertions and authentic editorial structures. The local corpus retains original XML, extraction receipts and a revision-specific catalog. The source XML and TXT hashes are verified when required by the consultation or audit operation. External entity resolution is disabled; internal DTDs are refused and XML size is limited to 128 MiB.

## Alignment

| Status | Meaning |
|---|---|
| `exact_whitespace` | Equality after whitespace normalization |
| `exact_substring` | Unique verified substring correspondence |
| `exact_insertion` | A verified isolated insertion, with crossing ranges excluded |
| `exact_xml_prefix` | A verified extra initial nonlexical XML character |
| `mismatch` | Unresolved divergence; no fabricated positions |
| `parse_error` | XML rejected or malformed; no structural statistics |

The qualified corpus has 8,691 documents with accepted alignments (8,656 whitespace, 34 substring, one XML-prefix). A document's accepted alignment is not proof that all its structures are aligned. Of 8,980,892 extracted structure elements, 4,450,589 ranges are mapped; five milestones are excluded, leaving 4,450,584 admissible ranges. The 19 mismatches and four parsing errors remain available for lexical analysis, not structural analysis. The hierarchy is based on actual XML paths, not inferred textual nesting.

## Persistent reference contracts

`koa.editorial-reference/1` identifies a division using the local document ID, source reference, index version, XML revision, text and XML SHA-256 hashes, TEI path and tag, and zero-based exclusive word/character bounds (`first`, `end`, `start_char`, `end_char`). The system validates identity and bounds before reopening.

`koa.editorial-selection/1` contains one to four editorial references. A valid selection can be exported and imported again. The comparison and related-result exports are not themselves importable selection bundles.

Typical downloads:

- `koa-editorial-selection.json`
- `koa-editorial-comparison.json`
- `koa-editorial-related.json`

No original source passage is embedded in these exports. Nevertheless, references and derived data may still be subject to access or redistribution constraints. A changed source, index or invalid reference must not be silently accepted.
