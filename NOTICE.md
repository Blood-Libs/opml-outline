# NOTICE

`opml_outline` (`Blood-Libs/opml-outline`) is an independent, clean-room pure-Blood
implementation of the **OPML 1.0, 1.1 & 2.0 (Outline Processor Markup Language)** standard.

## Upstream Reference Studied

- **Project:** `Holllo/opml` (crates.io package `opml` `1.1.6`)
  - **Repository:** <https://git.bauke.xyz/Holllo/opml>
  - **Crates.io `1.1.6` VCS commit SHA studied:** `57b6c64ea084c3a2938e7c83fe9985b2b57913cc` (`opml_api`, tag `Version 1.1.6!`)
  - **Original Author:** Holllo (`helllo@holllo.org`) and `opml` contributors
  - **Original License:** Dual-licensed under `MIT OR Apache-2.0` (`Copyright (c) 2020-2024 Holllo`)

## Specifications Implemented

- **OPML 2.0 Specification** (Dave Winer, Scripting News, Inc. — <http://opml.org/spec2.opml>):
  `<opml version="1.0|1.1|2.0">`, `<head>` metadata (`title`, `dateCreated`, `dateModified`,
  `ownerName`, `ownerEmail`, `ownerId`, `docs`, `expansionState`, `vertScrollState`,
  `windowTop`, `windowLeft`, `windowBottom`, `windowRight`), `<body>`, recursive `<outline>`
  hierarchies of arbitrary depth, standard attributes (`text`, `type`, `isComment`,
  `isBreakpoint`, `created`, `category`, `xmlUrl`, `htmlUrl`, `description`, `language`,
  `title`, `version`, `url`), custom extension attributes, and OPML 1.0 omitted-`text` compatibility.
- **XML 1.0 (Fifth Edition)** subset: UTF-8 BOM stripping, XML declarations / processing
  instructions, comments, CDATA sections, single- and double-quoted attributes, named and
  numeric (`&#...;` / `&#x...;`) character references, and unconditional rejection of
  `<!DOCTYPE` / `<!ENTITY` declarations (XXE defense).

This repository contains no code copied verbatim from upstream Rust sources; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the Apache
License, Version 2.0 (see [LICENSE](LICENSE)).
