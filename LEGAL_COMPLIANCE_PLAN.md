# LiberNext — Legal, Licensing and Project Governance Plan

**Status:** Initial compliance plan; not a legal opinion or a completed audit.  
**Working project name:** LiberNext (provisional pending trademark clearance).  
**Upstream:** LiberNT, with inherited ReactOS and Wine-derived components.

## 1. Objectives

Make every distributed source file, binary, asset, build input and release traceable to a lawful source and a licence that permits the intended use. Preserve upstream attribution and licence notices. Separate the LiberNext identity from upstream names, logos and other protected branding. Make release compliance repeatable in CI.

No document in this repository can guarantee that infringement or third-party claims are impossible. Trademark clearance, patent/FTO review and any final distribution decision require qualified counsel in the relevant markets.

## 2. Non-negotiable rules

1. Never remove, rewrite or obscure existing copyright, licence, patent or attribution notices.
2. Never import leaked, unlawfully obtained, proprietary or otherwise unauthorised source code. Do not inspect it.
3. Do not copy GPL-licensed Linux implementation code into this project. Hardware specifications and lawful documentation are the primary sources; any permitted study of other implementations must follow the repository's engineering rules.
4. Do not copy LiberNT logos, banners, artwork, product icons, name-derived artwork or other assets unless the rights holder grants written permission. A source-code licence does not grant trademark or artwork rights.
5. Every new third-party component must be reviewed before it is added, not after release.
6. Do not claim that the entire tree has one licence merely because GitHub detects a root-level licence. File-level and component-level terms control where they differ.
7. Do not distribute a binary until its exact source revision, build inputs, notices and corresponding-source obligations have been checked.

## 3. Workstreams and sequence

### Phase 0 — Preserve and establish a baseline

- Keep the upstream remote, fork relationship and original commit history intact.
- Record the exact upstream repository, source commit, fork point and current LiberNext commit.
- Create a read-only baseline inventory before changing branding or source files.
- Keep compliance work on a dedicated branch until reviewed; do not rewrite history or force-push.
- Preserve all inherited legal files and headers while their provenance is being assessed.

**Deliverables:** repository provenance record, source revision record, initial file inventory.

### Phase 1 — Brand and trademark clearance

- Search exact and similar forms: LiberNext, Liber Next, Liber-Nex(t), phonetic equivalents and logo concepts.
- Search EUIPO/TMview, DPMAregister, WIPO Global Brand Database and relevant national registers in intended markets.
- Review classes and goods/services relevant to operating systems, downloadable software, computer hardware, SaaS, support and software development.
- Search company names, product listings, domains, app stores, package registries, social handles, common-law use and unregistered earlier rights.
- Identify any existing company or product using the same or confusingly similar name, especially in software/IT.
- Obtain a professional similarity/clearance search and legal opinion before filing or commercial launch.
- Secure domains and social identifiers only after the risk assessment. Domain availability is not trademark clearance.
- Keep the name provisional until written clearance. Do not use ™ or ® as a substitute for clearance or registration.

**Current preliminary issue:** public search results surfaced a Polish company named “LIBERNEXT” (registered in 2019). Its current status, business scope, geographic rights and any trademark portfolio have not yet been established. This is a risk flag, not a finding of infringement. Resolve it before adopting the name commercially.

### Phase 2 — Upstream identity separation

- Keep a clear statement that LiberNext is an independent fork/derivative project based on LiberNT sources.
- Do not use the LiberNT name as the product name for modified builds.
- Remove upstream logos, banners, wallpapers, boot artwork, icons and other assets from LiberNext-branded releases unless written permission is obtained.
- Replace them only with original LiberNext-created assets or assets with documented redistribution and modification rights.
- Keep factual attribution such as “Based on the LiberNT source tree” where appropriate and legally reviewed; do not imply endorsement or official status.
- Review repository description, README, website, installer, boot splash, package metadata, executable resources, file properties, screenshots and release names for misleading affiliation.
- Retain the upstream trademark policy as an upstream notice, not as a policy authored by LiberNext.

### Phase 3 — Source-code provenance and licence inventory

For every tracked file and every generated/downloaded build input, record:

- path and component;
- origin repository and immutable commit/tag or source URL;
- original copyright holder(s);
- SPDX licence expression and the evidence supporting it;
- whether the file is modified, generated, vendored or locally authored;
- required notices, source-disclosure and offer obligations;
- patent, attribution, trademark or redistribution conditions;
- review owner, review date and approval status.

Review, at minimum:

- ReactOS-originated files and their file-level licence headers;
- Wine-synchronised and Wine-forked components;
- all third-party libraries and imported source trees;
- compiler, linker, SDK, WDK, firmware and build-tool inputs;
- generated code, protocol definitions, tables and code copied from examples;
- tests, sample data, documentation and translations.

Do not infer a licence from a repository badge alone. Verify the actual licence file and the headers for the files being used. Treat missing, ambiguous, conflicting or unverifiable provenance as **BLOCKED**.

### Phase 4 — Licence compatibility and distribution design

- Build a compatibility matrix for every component and every intended distribution form.
- Explicitly review GPL-2.0-only versus GPL-2.0-or-later versus GPL-3.0; do not assume they are interchangeable.
- Review LGPL static/dynamic linking, relinking and notice requirements.
- Review BSD/MIT/Apache notices, Apache patent clauses, MPL file-level copyleft, and any source-available/non-OSI terms.
- Check whether a component is part of a combined/derivative work or a genuinely separate program. Process boundaries alone do not automatically settle the legal analysis.
- Check firmware, fonts, codecs, media assets, patent pools and cryptographic export restrictions independently of source-code licences.
- Decide whether the project remains GPL-based and how independent applications are distributed. Do not promise proprietary relicensing or commercial exceptions without obtaining the necessary rights from every relevant copyright holder.
- Prepare the exact Corresponding Source, installation information where applicable, licence texts and notices for each release.

**Release blocker:** any unresolved incompatible licence combination, missing permission, unknown source origin or unfulfilled GPL/LGPL condition.

### Phase 5 — Copyright and contribution governance

- Preserve all upstream copyright notices.
- Add new copyright notices only for original work actually authored by the named contributors.
- Do not change upstream copyright ownership to “LiberNext” merely because files were forked or renamed.
- Require contributors to confirm that their submissions are original or properly licensed and that they have not used leaked/proprietary source.
- Adopt a Developer Certificate of Origin (DCO) sign-off or a carefully reviewed contributor agreement. Do not introduce a CLA that grants broader rights than contributors knowingly intend.
- Record AI-assisted contributions and require human review, source citations and tests. AI output is not proof of clean provenance.
- Establish a process for receiving, investigating and removing credible infringement reports.

### Phase 6 — Automated compliance and release controls

- Generate an SPDX or CycloneDX SBOM for each release, including transitive and build-time dependencies.
- Use ScanCode Toolkit for source/package licence and copyright detection, followed by human review of findings.
- Use a dependency/SBOM policy tool (for example, OSS Review Toolkit) for policy enforcement where its inputs cover the build.
- Maintain allowlists only with a documented rationale and reviewer.
- Fail CI for unknown licences, forbidden licences, missing notices, unapproved new dependencies and unpinned downloads.
- Pin external source dependencies to immutable commits or cryptographic hashes; verify downloaded artifacts.
- Archive SBOMs, source manifests, licence texts, build logs, toolchain versions and release checksums with every release.
- Scan both source and final images; binary-only firmware and assets need their own inventory.

### Phase 7 — Release gate

A release is **NO-GO** unless all are true:

- name and visual identity have passed the required clearance for the target markets;
- all shipped files and assets have a known origin and compatible permission;
- all required copyright and licence notices are present;
- GPL/LGPL source and installation obligations are satisfied;
- third-party notices and SBOM are included;
- no prohibited upstream branding or unauthorised artwork is shipped;
- no unresolved legal blocker remains;
- release source revision exactly matches the audited build.

## 4. Initial status (14 December 2026)

| Area | Status | Notes |
|---|---|---|
| Project name | **OPEN / PROVISIONAL** | Exact-name search surfaced a Polish company called LIBERNEXT; official trademark-register clearance is not complete. |
| Upstream identity | **ACTION REQUIRED** | The fork contains upstream LiberNT branding references and an upstream trademark policy. |
| Root licence | **PARTIALLY KNOWN** | GitHub identifies GPL-3.0 at repository level; file-level and component-level licences vary. |
| ReactOS/Wine provenance | **DOCUMENTED, NOT AUDITED** | CREDITS and WINESYNC provide starting points, not a file-by-file audit. |
| Third-party assets | **NOT CLEARED** | Credits list several icon/artwork sources; asset-level licences and exact shipped files need verification. |
| Build-time dependencies | **NOT CLEARED** | Configure/build scripts fetch external sources; pinning and licence inventory are required. |
| Patent/FTO | **NOT REVIEWED** | Separate review needed for drivers, codecs, graphics, networking and other technical areas. |
| Release compliance | **NOT APPROVED** | No release should be described as fully audited yet. |

## 5. Governance

- Compliance owner: project maintainer.
- Engineering owner: component maintainer.
- Each dependency has one named reviewer.
- Review on every dependency/version change and before each release.
- Re-run the complete audit at least annually and whenever the distribution model or target markets change.
- Store evidence and decisions in version control. A green scanner result is evidence, not a legal conclusion.

## 6. Authoritative starting points

- GNU GPL v3: https://www.gnu.org/licenses/gpl-3.0.html
- GNU LGPL v2.1: https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html
- GNU LGPL v3: https://www.gnu.org/licenses/lgpl-3.0.html
- SPDX licence list: https://spdx.org/licenses/
- REUSE specification: https://reuse.software/spec/
- ScanCode Toolkit: https://github.com/aboutcode-org/scancode-toolkit
- OSS Review Toolkit: https://github.com/oss-review-toolkit/ort
- EUIPO availability guidance: https://www.euipo.europa.eu/en/trade-marks/before-applying/availability
- DPMA register: https://www.dpma.de/recherchieren/datenbanken/dpmaregister
- WIPO Global Brand Database: https://www.wipo.int/en/web/global-brand-database

---

**Important:** This plan is a control framework. It does not certify that the current repository or any binary is legally compliant.
