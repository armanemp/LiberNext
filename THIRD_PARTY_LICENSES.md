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


## Evidence found in the current upstream-derived inventory

The existing `media/doc/3rd Party Files.txt` is a valuable starting manifest. It already records source versions, paths and licence identifiers for a number of imported components. It is not proof that every file in those directories is covered by the stated licence, and it is not a complete SBOM.

Examples explicitly listed there include:

| Component | Recorded licence / terms | Audit concern |
|---|---|---|
| glmark2 | GPL-3.0-or-later, with a separate SGI notice for scene ideas | Confirm every retained file and the nested zlib/other notices. |
| libjpeg | Custom BSD-like terms | Review the actual IJG licence text and modifications. |
| libpng | PNG Reference Library version 2 | Preserve its exact notice. |
| libtiff | libtiff licence | Verify the current licence text and included files. |
| Public Suffix List | MPL-2.0 | Preserve MPL notices and any modified-file source obligations. |
| DirectX-Headers | MIT | Preserve copyright and permission notice. |
| JPEG XR reference codec | BSD-2-Clause | Preserve attribution and notice. |
| mbed TLS | Apache-2.0 OR GPL-2.0-or-later | Confirm the selected licensing path and exact release terms. |
| Mesa3D | GPL-2.0-or-later (as recorded) | Component/build configuration needs review; do not infer every Mesa file or driver has one licence. |
| ACPICA | GPL-2.0 (as recorded) | Verify the actual source revision and licence file; treat as a compatibility review item. |
| Linux PowerVR DRM driver | GPL-2.0-only OR MIT (as recorded) | Verify the dual-licence headers and that the project is entitled to rely on the MIT alternative for every imported file. |
| Linux DRM GPU VA manager/scheduler | MIT for listed parts; GPL-2.0-only OR MIT for named files | Verify each file's SPDX header and the exact licensing option selected. |
| lwext4 | BSD-3-Clause, with GPL-2.0-or-later for two named source files | Confirm the two GPL files are not included in an incompatible combined work. |
| Microsoft CDFS and fastfat samples | MS-PL (as recorded) | Review the Microsoft Public License terms, notices and patent grant for the exact sample revisions. |
| PowerVR, Ralink and Realtek firmware | Separate vendor redistribution licences | Verify each binary's own licence file, redistribution scope and whether modifications/redistribution are permitted. |

The manifest also lists a Linux i915 data-only import under MIT and Linux-derived code under dual MIT/GPL expressions. The engineering rules prohibit copying GPL Linux implementation code. Any dual-licensed import must be reviewed file by file to confirm that the MIT option is genuinely available and that the project has selected and documented that option; do not assume that a directory-level label resolves the issue.

## Build-feed reproducibility finding

The current `feeds.conf.default` describes some external feeds using moving branch names, including the FEX `main-ros` branch and Mesa `ros-dev` branch. Its own comments say feeds track branch heads. Other entries use tags (for example FFmpeg and DXC). A branch name is not an immutable source identity.

Before a release:
- replace moving branch references with reviewed commit SHAs or immutable, hash-verified source archives;
- record nested submodule SHAs, not just parent branch names;
- archive the exact feed manifest used for the build;
- generate the SBOM from the resolved checkout, not from the intended manifest alone.

This matters for both reproducible builds and proving which licence/version was actually shipped.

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
