# Branding and Trademark Separation

**LiberNext is a provisional working name pending formal trademark clearance.**

## Relationship to upstream

This repository is a fork of the LiberNT source tree. It is an independent project and must not imply that LiberNT maintainers endorse, certify or sponsor LiberNext.

The upstream repository contains a TRADEMARK.md policy and brand assets. That policy belongs to the upstream project; it is not a LiberNext trademark policy and must not be presented as one. The upstream policy states that modified builds must use a different name and must not ship the LiberNT logo without permission.

Upstream reference: https://github.com/LiberNT/LiberNT/blob/master/TRADEMARK.md

## Brand separation requirements

- Do not ship the LiberNT logo, banner, boot artwork, wallpapers, icons or derived artwork in a LiberNext-branded release without written permission.
- Do not make a recolour, redraw, derivative wordmark or lookalike of upstream artwork.
- Do not describe LiberNext as an official LiberNT build or imply endorsement.
- Preserve source-code copyright notices and legally required attribution.
- Factual attribution to upstream projects is permitted where accurate and not misleading; it does not grant permission to use their marks as the product identity.
- Use only original LiberNext artwork or third-party assets whose exact licence and attribution requirements have been recorded.
- Do not add ™ or ® claims until reviewed. A domain or GitHub repository name does not establish trademark rights.

## Name status

The name LiberNext has not been cleared. A preliminary web search surfaced a Polish company using the exact name LIBERNEXT; its current status, relevant goods/services, trademark filings and scope of rights have not been established. This is not a legal finding, but it is enough to require a professional clearance search before commercial use.

Search and review:
- EUIPO/TMview: https://www.euipo.europa.eu/en/trade-marks/before-applying/availability
- DPMAregister: https://www.dpma.de/recherchieren/datenbanken/dpmaregister
- WIPO Global Brand Database: https://www.wipo.int/en/web/global-brand-database


## Concrete inherited branding found in this fork

The current source tree still contains the following upstream-branded material:

- `media/graphics/branding/libernt-banner.png`
- `media/graphics/branding/libernt-logo.png`
- `media/graphics/branding/libernt-mark.svg`
- `media/graphics/branding/LICENSE.md`, which states that these assets are all rights reserved and may only be used as the upstream policy permits
- `base/setup/libernt/res/libernt.ico` and `base/setup/libernt/res/watermark.bmp`, referenced by the setup resource script and requiring separate provenance/permission verification
- The current README embeds the LiberNT banner and links to the upstream LiberNT releases, build status, sponsor page, Discord and Matrix community.

These items are **not cleared for a LiberNext-branded modified distribution**. Do not copy them into new artwork or ship them in a LiberNext image. Before removing or replacing setup resources, trace every resource identifier and runtime use so that the build remains correct. Keep original upstream attribution and source history intact.

The build configuration also still uses upstream product identifiers and filenames (for example, the setup executable and image names). A complete product rebrand must be a separate, tested engineering change; it must not rewrite source copyright notices, upstream component names or provenance records.

## No legal warranty

This document records project controls, not a legal opinion. Do not claim that the name is available, registered, owned or risk-free until the relevant searches and counsel review are complete.
