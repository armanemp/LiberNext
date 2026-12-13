# Third-Party Software and Asset Register

**Status:** Starter register only — not a completed SBOM or legal audit.  
**Rule:** No component is approved for release solely because it appears in this document.

## How to use this register

Create one row per independently licensed component and, where necessary, one row per file or asset. Record immutable source revision, exact SPDX expression, copyright holders, modifications, notices, distribution form and review evidence. If a licence cannot be verified, mark the item **BLOCKED**.

| Component / source family | Evidence currently present | Initial licence understanding | Required action | Status |
|---|---|---|---|---|
| LiberNT project changes | Root COPYING, README and CREDITS | README states GPL-3.0 for LiberNT changes | Verify all locally added/modified files and contributor rights | OPEN |
| ReactOS inherited code | CREDITS, per-file headers, COPYING2 | ReactOS-originated files carry file-level terms; do not assume one uniform expression | Scan every file; distinguish GPL-2.0-only from GPL-2.0-or-later and non-GPL exceptions | OPEN |
| Wine-synchronised/forked code | media/doc/WINESYNC.txt, file headers | Wine components may carry LGPL/GPL or other file-specific terms | Map each component to exact Wine source revision and licence | OPEN |
| Artwork and icon themes | CREDITS lists Fluent UI System Icons, Papirus, Fluent icon theme, MoreWaita, Adwaita and Oxygen | Credit listing is not sufficient proof of the licence for every shipped file | Inventory exact files, versions, licences, attribution and trademark restrictions; remove any uncleared asset | BLOCKED |
| External build sources | README says configure/build fetches submodule and external sources | Unknown until all fetch scripts and CMake ExternalProject/FetchContent declarations are enumerated | Pin immutable revisions/hashes; produce transitive SBOM and licence review | BLOCKED |
| Firmware, blobs and board support | Source tree includes platform/board drivers | Some firmware or binary blobs may have separate redistribution terms | Identify every binary, firmware image and vendor SDK input | BLOCKED |
| Fonts, codecs and media | Not yet fully inventoried | May involve separate copyright, patent, codec-pool or redistribution restrictions | Inventory installed and bundled assets, codecs and fonts | BLOCKED |
| Toolchain and SDK | Build scripts and toolchain configuration | Tool licences do not automatically become OS runtime licences, but distribution of toolchain binaries has separate terms | Record exact compiler, linker, SDK, WDK and build-host tools; separate build-only from shipped items | OPEN |

## Required record fields

For each item, capture:

- component_id
- name
- component_type (source, library, binary, firmware, font, icon, documentation, test data, build tool)
- source_url
- source_revision (commit SHA, tag plus verified hash, or immutable archive hash)
- copyright
- license_expression (SPDX)
- license_evidence
- files_or_paths
- modified (yes/no and description)
- linking_or_combination_model
- distribution_scope (build-only, installer, live image, installed system, SDK)
- required_notices
- source_offer_or_corresponding_source
- patent_terms
- trademark_or_asset_restrictions
- reviewer
- review_date
- decision (approved, conditional, blocked)

## Audit policy

1. A scanner finding is a lead, not a final licence determination.
2. A repository-level badge is not sufficient evidence for individual files.
3. Preserve upstream headers and notices exactly unless the rights holder authorises a correction.
4. Do not combine GPL-2.0-only code with GPL-3.0-only code in one covered work unless a valid additional permission or other legal basis exists.
5. Do not infer that dynamic linking automatically avoids copyleft obligations.
6. Do not ship icons, fonts, wallpapers, screenshots, logos, firmware or codecs without verifying the exact asset and redistribution terms.
7. Attach the generated SBOM and human-reviewed exception report to each release.

## First audit run

The first audit must cover the entire Git tree, including hidden files and generated/vendor directories, and all external sources fetched by configure/build scripts. It must not be limited to files that appear in the GitHub language statistics.
