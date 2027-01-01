# `opml_outline`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/opml-outline/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/opml-outline/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/opml-outline@v0.1.0 --name opml_outline`
> **Docs & Benchmarks:** [blood-libs.github.io/opml-outline/](https://blood-libs.github.io/opml-outline/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.325 ms | 0.953 ms | **Blood 2.93× faster** |
| WASM32 `Oz` gz | 15.0 KiB | 31.5 KiB | -52% |
| Native ELF / RSS | 190.9 KiB / 1932 KiB | 380.7 KiB / 3264 KiB | -50% ELF |
| LLVM Tests | 39/39 passed (0.92s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood (`v0.0.26`) codec for **OPML 1.0, 1.1 & 2.0 (Outline Processor Markup Language)** —
used for podcast subscription lists, RSS/Atom feed directories, blogrolls, and hierarchical outline
documents.

- **Zero capabilities (`caps: []`)** — zero I/O, zero `unsafe`, zero `extern service`, zero external dependencies (uses only Blood `std`).
- **Portable everywhere** — runs identically on native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (**0 host imports**).
- **Zero-allocation streaming parser (`@budget(max_heap_allocs: 0)`)** — `OpmlStream`, `HeadView`, `OutlineAttrsView`, `scan_opml_summary`, and `fold_opml_stream` traverse full multi-level OPML documents (including XML entities and CDATA) over `[u8]` via `std.bytes.find_byte` with **0 heap allocations**.
- **Security-first parsing** — unconditionally rejects `<!DOCTYPE` / `<!ENTITY` declarations (XXE / billion-laughs protection) and enforces `OpmlLimits` (`max_input_bytes`, `max_depth`, `max_outlines`, `max_attrs_per_outline`).
- **Canonical Writer with lossless round-trip** — `OpmlWriter`, `to_xml`, and `to_xml_pretty` emit deterministic XML with full text/attribute escaping (including `\t`, `\n`, `\r` numeric escapes) and preserve custom extension attributes (`extra_attrs`).

## Feature & Parity Matrix vs `opml 1.1.6`

| Feature | `opml_outline` (Blood `v0.1.0`) | `opml` (Rust `1.1.6`) | Notes |
|---|---|---|---|
| OPML versions (`1.0`, `1.1`, `2.0`) | Full validation + omitted `text` in OPML 1.0 | Full validation + omitted `text` in OPML 1.0 | Rejects unsupported versions |
| `<head>` metadata (all 13 fields) | `title`, `dateCreated`, `dateModified`, `ownerName`, `ownerEmail`, `ownerId`, `docs`, `expansionState`, `vertScrollState`, `windowTop/Left/Bottom/Right` | All 13 fields (`Option<String>` / `Option<i32>`) | Plus `Head.expansion_indices()` parser |
| Recursive `<outline>` + 13 standard attrs | Arbitrary depth + `text`, `type`, `isComment`, `isBreakpoint`, `created`, `category`, `xmlUrl`, `htmlUrl`, `description`, `language`, `title`, `version`, `url` | Recursive `Vec<Outline>` + all 13 standard attrs | `outline_type` maps XML `type` |
| Custom extension attributes | Preserved in `Outline.extra_attrs` + round-trip | Ignored during parse | `get_extra_attr` / `set_extra_attr` |
| XML entities, CDATA, BOM, comments | Named (`&amp;`, `&lt;`, `&gt;`, `&quot;`, `&apos;`), decimal & hex char refs, CDATA, UTF-8 BOM | Via `hard-xml 1.34` + `xmlparser 0.13` | Rejects surrogates & `&#0;` |
| XXE & anti-DoS limits | Rejects `<!DOCTYPE`/`<!ENTITY`; `OpmlLimits` (`max_depth`, `max_outlines`, `max_attrs_per_outline`, `max_input_bytes`) | No depth/outline limits | Configurable `allow_empty_body` |
| Zero-alloc streaming parser | `OpmlStream`, `scan_opml_summary`, `fold_opml_stream` (`@budget(max_heap_allocs: 0)`) | DOM-only (`OPML::from_str`) | Exact `depth` & `children_count` with 0 heap allocs |
| Feed directory utilities | `flatten_feeds`, `add_feed`, `find_by_xml_url`, `dedup_feeds` | `OPML::add_feed`, `Outline::add_feed` | Propagates folder paths & inherited `is_comment` |
| Canonical XML writer | `OpmlWriter`, `to_xml`, `to_xml_pretty`, `to_xml_with_options`, `write_opml_into` | `OPML::to_string`, `OPML::to_writer` | Compact & indented output with lossless round-trip |

## Quick Start

```blood
namespace example

pub fn build_and_flatten() -> Vec<opml_outline.FlattenedFeed> fails { opml_outline.OpmlError } {
    let w: opml_outline.OpmlWriter = opml_outline.OpmlWriter.new()
    w.set_title("Engineering Podcasts & Blogs")
    w.set_owner("Editorial Team", "editor@example.org")

    let tech: opml_outline.Outline = opml_outline.Outline.folder("Systems")
    tech.add_feed("Compilers Weekly", "https://feeds.example.org/compilers.xml")
    tech.add_feed("Kernel Notes", "https://feeds.example.org/kernel.xml")
    w.add_outline(move tech)

    let xml: str = w.finish_pretty()
    let parsed: opml_outline.Opml = opml_outline.parse_opml_str(xml)?
    opml_outline.dedup_feeds(parsed)
}

pub fn summarize_zero_alloc(raw_xml: [u8]) -> opml_outline.OpmlSummary fails { opml_outline.OpmlError } {
    opml_outline.scan_opml_summary(raw_xml, opml_outline.OpmlLimits.default())?
}
```

## Public API Overview

- **Errors & Limits (`error.blood`):** `OpmlError`, `OpmlLimits` (`default`), `STREAM_MAX_DEPTH`.
- **Model & Utilities (`types.blood`):** `Opml` (`new`, `with_title`, `add_feed`, `add_outline`, `outline_count`, `max_depth`), `Head` (`new`, `is_empty`, `expansion_indices`), `Body` (`new`), `Outline` (`new`, `feed`, `folder`, `add_feed`, `add_child`, `is_feed`, `is_folder`, `get_extra_attr`, `set_extra_attr`, `total_count`, `max_depth`), `CustomAttr`, `FlattenedFeed`, `OpmlSummary`, `flatten_feeds`, `add_feed`, `find_by_xml_url`, `dedup_feeds`.
- **DOM Parser & XML Primitives (`parser.blood`):** `parse_opml`, `parse_opml_str`, `parse_opml_with_limits`, `XmlTagHeader`, `XmlAttrSlice`, `DecodedSegment`, `xml_strip_bom`, `next_xml_tag_pos`, `scan_open_tag`, `scan_close_tag`, `next_xml_attr`, `skip_xml_element`, `decoded_xml_bytes_len`, `next_decoded_segment`, `unescape_xml_into`, `unescape_xml_to_str`, `scan_leaf_element_span`, `decoded_element_content_len`, `decode_element_content_into`, `decode_element_content_to_str`, `next_element_decoded_segment`, `parse_xml_bool`, `parse_xml_i32`, `is_valid_opml_version`.
- **Zero-Allocation Streaming (`stream.blood`):** `HeadFieldKind`, `HeadView` (`new`, `apply_field`, `apply_int_field`), `OutlineAttrsView`, `parse_outline_attrs_view`, `OpmlEvent`, `OpmlStream` (`new`, `next`, `total_outlines`), `fold_opml_stream`, `scan_opml_summary`.
- **Canonical Writer (`writer.blood`):** `WriteOptions` (`default`, `pretty`), `OpmlWriter` (`new`, `from_opml`, `set_version`, `set_title`, `set_owner`, `set_head`, `set_options`, `add_feed`, `add_outline`, `finish`, `finish_pretty`, `write_into`), `to_xml`, `to_xml_pretty`, `to_xml_with_options`, `write_opml_into`, `escape_xml_text_into`, `escape_xml_attr_into`.

## Known Limitations

- Input must be valid UTF-8 (non-UTF-8 byte encodings such as raw ISO-8859-1 with high bytes require prior transcoding to UTF-8; ASCII-compatible `encoding="ISO-8859-1"` declarations over valid UTF-8 are accepted).
- The zero-allocation pull parser `OpmlStream` tracks up to `STREAM_MAX_DEPTH` (`128`) nested `<outline>` levels on its fixed stack frame; deeper nesting fails cleanly with `DepthExceeded`.
- External OPML inclusion (`type="include"` `url="..."`) is parsed and preserved as structured data without performing network I/O (`caps: []`).

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `opml` 1.1.6 using identical fixtures, identical FNV-1a 64-bit output checksums (`4022437072322966238`), ABBA interleaving, and `5×` liveness gates. Full harness and all 237 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 237-opml-outline Benchmark Workload (OPML 1.0/1.1/2.0 Podcast & Feed Directory Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.325 ms/call | 0.953 ms/call | **Blood 2.93× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1932 KiB | 3264 KiB | -41% |
| **Native ELF binary** (stripped release) | 190.9 KiB | 380.7 KiB | -50% |
| **Release build time** (cold) | 2.3s | 7.2s | 3.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.442 ms/call | 1.206 ms/call | **Blood 2.73× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 60.8 KiB / **18.7 KiB** | 107.9 KiB / 38.1 KiB | -51% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 33.8 KiB / **15.0 KiB** | 76.1 KiB / 31.5 KiB | -52% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=39 executed=39 passed=39 failed=0 skipped=0 refused=0` (0.92s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.93× faster natively** (`0.325 ms` vs `0.953 ms`) and **Blood is 2.73× faster in WASM32** (-52% `Oz` gz), with `0 unsafe`, `caps: []`, -50% native ELF, and -41% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
