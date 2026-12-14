[বাংলা সংস্করণ পড়ুন](README_BANGLA.md) · [বাংলা README খুলুন](https://github.com/sbdsuitesetup-byte/sbd-suite-setup-updates/blob/main/README_BANGLA.md)
## 5.0.4 release preparation

SBD RIP PRINT and SBD COLOR SEP source/build work is being prepared for version **5.0.4**, including an updated owner-only activation-key generator and backward-compatible license verification. The new Windows installer, signed update manifest, and physical-device validation have **not** been published yet. Until those steps are complete, the latest signed stable update remains the existing 5.0.3 package. Do not treat a source-code update as a customer download.


---

# SBD SUITE
## Screen-Printing Prepress, Color Separation & Screen-Film RIP

**Prepare color separations. Control halftone screening. Build film plates. Organize production output.**

SBD SUITE is a desktop prepress software suite for screen-printing businesses, film-positive production teams and prepress operators. It brings two applications into one workflow:

- **SBD COLOR SEP** — color separation, process and Spot Color channels, and optional additional ink channels.
- **SBD RIP PRINT** — artwork RIP processing, halftone controls, separate film plates, and production output workflows.

> **What this repository is:** This is the public product-information and software-update repository. It is not the private source-code repository. A repository clone or source archive is not a customer installer. Use only official installer and update links published by SBD.

---

## Explore the two applications

### SBD COLOR SEP — Color Separation

Prepare artwork channels for screen-printing jobs.

Documented workflows and tools include:

- Separation workflows for photographic, multi-color, vector-style, monochrome, grayscale, tonal and process-color artwork.
- Automatic color-slot selection based on the selected separation mode.
- Custom Spot Color selection with Color Picker and Eyedropper.
- Independent Spot Color channels.
- Optional **GRAY_INK** channel for gray and neutral tones.
- Optional **WHITE_HIGHLIGHT / LITE WHITE** channel for highlight and configurable gray-range coverage.
- Optional **SELECTED_COLORS_COMBINED** channel while retaining the individual selected Spot channels.
- PSD/PSB preview and separation using the saved merged composite; the original layered source is not intended to be modified by this workflow.
- **RGB Composite + Preserve PSD Channels** workflow for retaining supported existing named extra channels.
- Indexed Color and Color Range tools.

**Channel note:** The documented physical Spot Ink output engine is limited to 20 printable channels. Indexed Color, palette and dither tools are Photoshop-style workflows; they are not Adobe Photoshop and are not claimed to reproduce Adobe's algorithms pixel-for-pixel.

### SBD RIP PRINT — Screen-Film RIP

Prepare screen-film artwork with control over page size, plates and screening.

Documented workflows and tools include:

- Illustrator/PDF-first artwork workflow.
- Process CMYK and named Spot Color plates that can be selected independently.
- Composite preview and separate film-plate layout for selected channels.
- Halftone controls: frequency/LPI, angle, dot shape and dot size.
- Solid-vector mask workflow intended to help keep solid vector artwork separate from screened tonal image areas.
- **1200 DPI default** with **1200–3000 DPI selectable** output resolution.
- Physical artwork-size workflow based on PDF page boundaries: TrimBox first, then CropBox, then MediaBox.
- Shared ink-density adjustment for selected process and named Spot plates.
- Production Manager and preview/extraction caches.
- Documented Windows printer-queue detection, driver output and TIFF/external-RIP handoff routes.

**Solid Black workflow:** The documented \`SOLID BLACK (K ONLY · DPI)\` mode is intended for one-color solid black output. It bypasses LPI, angle and dot settings; output DPI remains relevant. It is not the intended mode for photographic or gradient artwork.

### Artwork formats

The documented RIP Add Job workflow is designed for PDF, AI, EPS, PS, SVG and common raster files including PNG, TIFF, JPG, BMP, WEBP, GIF, JP2, PCX, TGA, PPM, PGM and PBM.

PSD/PSB should be handled through the documented COLOR SEP workflow rather than assumed to be directly supported by RIP Add Job.

---

## Production workflow tools

The documented Production Manager includes:

| Tool | Purpose |
|---|---|
| Job Queue | Add, edit, remove, duplicate, move, hold and manage production jobs. |
| Auto Nest | Arrange ready jobs in a rectangular shelf-style layout using media width, gap and edge margin. |
| Tiling | Calculate tiles and export TIFF tiles with overlap. |
| Preflight | Run rule-based checks such as output DPI, halftone LPI, mesh count and plate count. |
| Devices & Setups | Save device, media, resolution, color-management and driver-related setup information. |
| Color & Spot Map | Import/export color and Spot mapping data. |
| RIP Preferences | Configure processing and performance-related preferences. |
| Estimate | Show approximate artwork pixel coverage by channel. |

**Estimate is not a measurement of actual ink volume, printer telemetry or guaranteed ink cost.** Auto Nest is rectangular shelf packing, not true-shape contour nesting. Review the final preview before output.

---

## Example jobs to evaluate

These are example evaluation workflows, not claims that the example files or physical prints are included in this repository. Use artwork you own or have permission to test.

1. **Photographic print:** Open a photo in COLOR SEP, select an appropriate Photo/Multi-Ink workflow, review the channel previews, and enable Gray or Lite White only when needed.
2. **Two- or three-color logo:** Use a suitable Spot or Vector Style workflow, pick the required inks, and inspect each independent Spot channel.
3. **CMYK plus a brand Spot:** Select the required process-color and named Spot plates, then inspect each plate before output.
4. **Vector text plus raster photo:** Open supported PDF/AI artwork in RIP PRIN, check the page boundary, inspect the solid-vector and halftone previews, and review the selected plates.
5. **Solid black artwork:** Use the intended K-only solid workflow for one-color solid black content; inspect the output and confirm unwanted channels are disabled.
6. **External RIP handoff:** Prepare a TIFF package and verify dimensions, DPI, polarity, compression, byte order and plate naming in the receiving RIP.

---

## Why evaluate SBD SUITE?

- Two connected prepress applications for separation and RIP workflows.
- Independent process CMYK and Spot Color plate selection.
- Optional Gray, Lite White and combined selected-color channels.
- Control over halftone LPI, angle, dot shape and dot size.
- A documented workflow for handling solid vector elements separately from screened tonal content.
- Artboard/page-boundary and physical-size controls.
- Production tools for job queues, nesting, tiling and preflight.
- Windows driver and TIFF handoff options.

The best way to evaluate the software is to run your own representative artwork through the workflow and inspect the preview, exported plates and physical film result.

---

## Printer and platform compatibility

Device detection is not the same as verified physical output. Results depend on the exact printer model, driver, connection, ink, media, resolution, polarity and calibration. Each model/driver/media combination should be tested before production use.

The project documents HP DesignJet Z6 24/44 roll-width and per-queue profile options. These options do **not** certify every Z6, driver or media combination.

TIFF handoff does not convert every vendor-specific TIFF format. Confirm the receiving RIP's specifications before production.

### Plotter and macOS notes

- The documented cutting feature exports basic HPGL/PLT files from supported SVG line geometry. It is an offline file export workflow, not universal direct cutter control. Vendor-specific protocols and machine controls require separate support and testing.
- The source includes a macOS \`.app\`/DMG build path, but native Mac hardware/build validation and direct macOS printer output must be verified separately. Do not interpret a build script as proof of tested Mac printing.

---

## Demo, licensing, pricing and support

For a software demonstration, trial availability, current pricing, licensing, installation assistance or a printer-compatibility discussion, contact the SBD team:

- **Email:** [sbdsuitesetup@gmail.com](mailto:sbdsuitesetup@gmail.com)
- **WhatsApp:** [+880 1989-125405](https://wa.me/8801989124505)

When requesting compatibility guidance, include your operating system, exact printer model, driver, ink/media and the type of artwork you need to process.

Only official SBD installer and update packages should be used. Do not treat this repository's source files, GitHub ZIP archive or a tag archive as a ready-to-install customer package.

---

## Screenshots and video demonstrations

Genuine SBD SUITE screenshots and recordings should be added here after capture and review. Recommended gallery:

1. COLOR SEP workspace and separation-mode controls.
2. Spot Color, Gray Ink and Lite White channel previews.
3. RIP PRIN workspace showing artwork dimensions and DPI.
4. Separate CMYK and Spot film-plate previews.
5. Halftone and solid-vector preview using the same artwork.
6. Production Manager job queue, nest/tile and preflight views.
7. A real film-positive output sample, with printer/media details.

Use only SBD application screenshots and artwork/prints you have permission to publish. Remove customer names, private artwork, activation keys, Machine IDs and personal file paths.

---

## Support requests and bug reports

To help investigate an issue, provide:

- SBD SUITE version and affected application (COLOR SEP or RIP PRIN).
- Windows/macOS version.
- Exact printer model, driver, connection, ink and media, when relevant.
- Artwork format and a minimal sample you are allowed to share.
- Steps to reproduce, expected result, actual result and error log.
- For output problems: DPI, media size, polarity, selected plates and a photo/scan of the test film.

Never post activation keys, private artwork, customer data, Machine IDs, private signing keys or license-issuer secrets in public issues.

---

## Product and ownership

**Product:** SBD SUITE  
**Applications:** SBD COLOR SEP + SBD RIP PRINT  
**Copyright:** Copyright (c) 2026 Md. Shahidul Islam. All Rights Reserved.  
**Software model:** Proprietary software. All Rights Reserved.

SBD SUITE is an independent software project. Adobe, HP and other product or printer names are used only to identify workflows or compatibility context; their respective owners retain their trademarks. SBD SUITE is not presented as an official product of those companies.
