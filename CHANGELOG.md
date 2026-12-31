# Changelog

All notable changes to `opml_outline` (`Blood-Libs/opml-outline`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **OPML 1.0, 1.1 & 2.0 Data Model & Utilities (`types.blood`, `error.blood`):**
  - `Opml`, `Head` (all 13 spec metadata fields plus `is_empty` and `expansion_indices`), `Body`, recursive `Outline` (all 13 standard attributes plus ordered `extra_attrs: Vec<CustomAttr>`), `CustomAttr`, `FlattenedFeed`, `OpmlSummary`, `OpmlLimits`, and `OpmlError`.
  - Feed subscription helpers: `flatten_feeds` (DFS pre-order extraction with ancestor `folder_path` and inherited `is_comment`), `add_feed`, `find_by_xml_url`, and `dedup_feeds` (keyed SipHash `std.SecureMap` preserving first occurrence order).
- **Specialized DOM-less Streaming XML Parser (`parser.blood`):**
  - Direct `[u8]` scanner built on `std.bytes.find_byte`, supporting UTF-8 BOM, XML declarations/PIs, comments, CDATA sections, single/double quotes, self-closing and nested `<outline>` tags, named and decimal/hex numeric XML entities (`&amp;`, `&lt;`, `&gt;`, `&quot;`, `&apos;`, `&#...;`, `&#x...;`), and reusable scratch-buffer entity decoding (`parse_opml`, `parse_opml_str`, `parse_opml_with_limits`).
  - Defensive security enforcement: unconditional `<!DOCTYPE` / `<!ENTITY` XXE rejection, `max_input_bytes`, `max_depth`, `max_outlines`, `max_attrs_per_outline`, and configurable `allow_empty_body`.
- **Strictly Zero-Allocation Streaming Parser & Scanner (`stream.blood`):**
  - Pull-based `OpmlStream` emitting zero-copy `OpmlEvent` values (`OpmlStart`, `HeadStart`, `HeadField`, `HeadIntField`, `HeadEnd`, `BodyStart`, `OutlineStart`, `OutlineEnd` with exact `children_count`, `BodyEnd`, `OpmlEnd`) over a fixed stack frame with zero heap allocations.
  - Zero-copy views `HeadView` and `OutlineAttrsView` (`parse_outline_attrs_view`), streaming entity/CDATA chunkers (`next_decoded_segment`, `next_element_decoded_segment`), `fold_opml_stream`, and `scan_opml_summary` — all proven under `@budget(max_heap_allocs: 0)`.
- **Canonical XML Writer (`writer.blood`):**
  - `OpmlWriter`, `WriteOptions`, `to_xml`, `to_xml_pretty`, `to_xml_with_options`, `write_opml_into`, `escape_xml_text_into`, and `escape_xml_attr_into` with full entity/control-character escaping and 100% lossless round-trip fidelity.
- **Verification Suite (`opml_tests.blood`, `property_tests.blood`):**
  - 39 tests passing on the Blood BIR VM (`failed=0`, `refused=0`, `0 lint findings`), including OPML 1.0/1.1/2.0 spec samples, 6-level hierarchies, XXE and anti-DoS rejection, `@budget(max_heap_allocs: 0)` proofs on >128 KiB OPML, `std.Tape` property round-trip tests, and mutation-fuzzing zero-trap tests.
