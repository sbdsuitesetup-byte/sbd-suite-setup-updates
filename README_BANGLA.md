[Read this page in English](README.md) · [View English README](https://github.com/sbdsuitesetup-byte/sbd-suite-setup-updates/blob/main/README.md)

## 5.0.5 Source Update — Release প্রস্তুতির বর্তমান অবস্থা (১৫ ডিসেম্বর ২০২৬)

## 5.0.5 Source Update — Release প্রস্তুতির বর্তমান অবস্থা (১৫ ডিসেম্বর ২০২৬)

SBD SUITE 5.0.5-এর Source Update Private Source Repository-এর `main` Branch-এ Merge হয়েছে (Merge Commit: `526d8f4`)। এটি **Source Code Update; Customer Release নয়**।

### যেসব পরীক্ষা সফল হয়েছে
- Windows x64 / Python 3.10 Validation Workflow সফল হয়েছে।
- Application ও Owner License Manager Source Compile হয়েছে।
- Shared License-এর Focused Regression Test পাস করেছে।
- Standalone Owner License Manager EXE তৈরি ও GitHub Actions-এ Upload হয়েছে।
- RSA-3072 Public Verification Record যাচাই করা হয়েছে। Key ID: `sbd-suite-5-0-5-primary`; Product ID: `OUTPUT_RIP_PRO_4`।

### যেগুলো এখনো Release হয়নি
- Customer-এর জন্য Combined Installer `SBD_SUITE_SETUP_5_0_5.exe` এখনো এই Release-এর জন্য Build ও Validate করা হয়নি।
- এই Public Repository-তে 5.0.5 Installer Asset বা 5.0.5 Signed Stable Update Manifest প্রকাশ করা হয়নি।
- Windows-এ সম্পূর্ণ Install/Upgrade Acceptance, macOS DMG Validation এবং বাস্তব Printer/Film Output Test এখনো বাকি।

### বর্তমানে Customer Download
সর্বশেষ প্রকাশিত Stable Installer হলো **SBD SUITE 5.0.3**। Official Release Asset এখান থেকে নিন: [SBD_SUITE_SETUP_5_0_3.exe ডাউনলোড](https://github.com/sbdsuitesetup-byte/sbd-suite-setup-updates/releases/download/v5.0.3/SBD_SUITE_SETUP_5_0_3.exe)।

স্বাক্ষরিত `updates/stable-manifest.json` বর্তমানে 5.0.3 Stable Package-এর তথ্য বহন করছে। `updates/latest.json` আলাদা একটি স্বাক্ষরিত Legacy Manifest, যেখানে RIP 4.0.13 / COLOR SEP 2.3.11-এর তথ্য আছে। **Owner-only Update Signing Key দিয়ে নতুন বৈধ Signature তৈরি না করে এই দুই JSON ফাইল হাতে Edit করবেন না; Version, Hash বা Signature পরিবর্তন করবেন না।**

### 5.0.5 License পরিবর্তন
5.0.5-এ Owner-generated RSA-3072 Public Verifier Record `SBD_LICENSE_ISSUER_PUBLIC.json` ব্যবহার হয় (Key ID: `sbd-suite-5-0-5-primary`)। 5.0.5 Verifier-এ **Full Replacement Key Policy** কার্যকর: আগের Verifier Key দিয়ে তৈরি Activation Key নতুন 5.0.5 Build-এ গ্রহণ করা হবে না। 5.0.5 প্রকাশের পর পুরোনো Customer-দের নতুন Application-এ দেখানো Hardware ID অনুযায়ী নতুন Activation Key দিতে হবে। Private Signing PEM, Update-Signing Private Key, Gmail OAuth Credentials/Token, Customer Activation Key এবং Owner History কখনো Public Repository-তে Upload করবেন না।

নিরাপদে 5.0.5 প্রকাশের আগে প্রকৃত Installer Build ও Test করতে হবে; Windows Install/Upgrade এবং Activation পরীক্ষা, প্রতিনিধি Printer/Film Output যাচাই, সঠিক Installer-টি `v5.0.5` Release Asset হিসেবে Upload, তারপর সেই একই Installer থেকে SHA-256 নিয়ে Owner-only Update Signing Key দিয়ে নতুন Signed Stable Manifest তৈরি ও Publish করতে হবে। Source ZIP কখনো Customer Installer নয়।

---

# SBD SUITE
## Screen Printing Prepress, Color Separation ও Screen-Film RIP Software

**Color Separation প্রস্তুত করুন। Halftone নিয়ন্ত্রণ করুন। আলাদা Film Plate তৈরি করুন। Production Output পরিচালনা করুন।**

SBD SUITE হলো Screen Printing ব্যবসা, Film Positive Production এবং Prepress Operator-দের জন্য তৈরি একটি Desktop Software Suite। এতে দুটি প্রধান Application রয়েছে:

- **SBD COLOR SEP** — Artwork Color Separation, Process CMYK, Spot Color এবং প্রয়োজনীয় অতিরিক্ত Ink Channel তৈরি ও Preview।
- **SBD RIP PRINTT** — Illustrator/PDF Artwork RIP Processing, Halftone Control, আলাদা Film Plate এবং Production Output Workflow।

> **এই GitHub Repository সম্পর্কে:** এটি SBD SUITE-এর Public Product Information ও Software Update Repository। এটি Private Source Code Repository নয়। GitHub-এর ZIP/Source Archive কোনো Customer Installer নয়। সফটওয়্যার ইনস্টল করতে শুধুমাত্র SBD-এর Official Installer ও Update Package ব্যবহার করুন।

---

## ১. SBD COLOR SEP — Color Separation

Screen Printing-এর জন্য Artwork-এর রঙ আলাদা Channel বা Plate হিসেবে প্রস্তুত করার Workflow।

ডকুমেন্টেড Feature ও Tool:

- Photo, Multi-Color, Vector Style, Monochrome, Grayscale, Tonal এবং Process-Color Artwork-এর জন্য বিভিন্ন Separation Workflow।
- Separation Mode অনুযায়ী Automatic Color-Slot Selection।
- Color Picker ও Eyedropper দিয়ে নিজের Spot Color নির্বাচন।
- প্রতিটি নির্বাচিত Spot Color-এর আলাদা Channel।
- Gray ও Neutral Tone-এর জন্য ঐচ্ছিক **GRAY_INK** Channel।
- Highlight ও configurable Gray-Range Coverage-এর জন্য ঐচ্ছিক **WHITE_HIGHLIGHT / LITE WHITE** Channel।
- নির্বাচিত Spot Channel একত্র করার ঐচ্ছিক **SELECTED_COLORS_COMBINED** Channel; individual Spot Channel-ও রাখা যায়।
- PSD/PSB-এর Saved Merged Composite থেকে Preview ও Separation Workflow।
- **RGB Composite + Preserve PSD Channels** Workflow-এ সমর্থিত Existing Named Extra Channel সংরক্ষণ।
- Indexed Color ও Color Range Tool।

**Channel সংক্রান্ত তথ্য:** ডকুমেন্টেড Physical Spot Ink Output Engine-এ সর্বোচ্চ ২০টি Printable Channel রয়েছে। Indexed Color, Palette ও Dither Tool হলো Photoshop-style Workflow; এগুলো Adobe Photoshop নয় এবং Adobe-এর Algorithm হুবহু Pixel-by-Pixel অনুকরণ করে—এমন দাবি করা হয় না।

---

## ২. SBD RIP PRINTT — Screen-Film RIP

Film Positive Production-এর জন্য Artwork, Page Size, Color Plate ও Halftone নিয়ন্ত্রণের Workflow।

ডকুমেন্টেড Feature ও Tool:

- Illustrator/PDF-first Artwork Workflow।
- Process CMYK এবং Named Spot Color Plate আলাদাভাবে নির্বাচন।
- Composite Preview এবং নির্বাচিত Channel-এর পৃথক Film-Plate Layout।
- Halftone Frequency/LPI, Angle, Dot Shape ও Dot Size নিয়ন্ত্রণ।
- Solid-Vector Mask Workflow, যাতে Solid Vector Artwork-কে Screen করা Tonal Image Area থেকে আলাদাভাবে রাখার ব্যবস্থা থাকে।
- Default Output Resolution **1200 DPI**।
- Selectable Output Resolution **1200–3000 DPI**।
- PDF Page Boundary অনুযায়ী Physical Artwork Size Workflow: TrimBox, না থাকলে CropBox, এরপর MediaBox।
- Selected Process ও Named Spot Plate-এর জন্য Shared Ink-Density Adjustment।
- Production Manager এবং Preview/Extraction Cache।
- Windows Printer Queue Detection, Driver Output এবং TIFF/External-RIP Handoff Workflow।

### Solid Black Workflow

ডকুমেন্টেড **SOLID BLACK (K ONLY · DPI)** Mode এক রঙের Solid Black Output-এর জন্য তৈরি। এই Mode-এ LPI, Angle ও Dot Setting প্রয়োগ করা হয় না; Output DPI গুরুত্বপূর্ণ। Photo, Gradient বা Tonal Artwork-এর জন্য Halftone Workflow ব্যবহার করুন।

### RIP Add Job-এর Documented Artwork Format

PDF, AI, EPS, PS, SVG এবং সাধারণ Raster Format—PNG, TIFF, JPG, BMP, WEBP, GIF, JP2, PCX, TGA, PPM, PGM ও PBM।

PSD/PSB সরাসরি RIP Add Job-এ সমর্থিত ধরে নেবেন না; এগুলোর জন্য COLOR SEP-এর Documented Workflow ব্যবহার করুন।

---

## ৩. Production Manager

Production Job পরিচালনার জন্য ডকুমেন্টেড Tool:

| Tool | কাজ |
|---|---|
| Job Queue | Job Add, Edit, Remove, Duplicate, Move, Hold ও Manage। |
| Auto Nest | Media Width, Gap ও Edge Margin ব্যবহার করে Rectangular Shelf-Style Layout। |
| Tiling | Tile হিসাব ও Overlap-সহ TIFF Tile Export। |
| Preflight | DPI, Halftone LPI, Mesh Count ও Plate Count-এর Rule-Based Check। |
| Devices & Setups | Device, Media, Resolution, Color Management ও Driver-সংক্রান্ত Setup সংরক্ষণ। |
| Color & Spot Map | Color ও Spot Mapping Data Import/Export। |
| RIP Preferences | Processing ও Performance-সংক্রান্ত Preference। |
| Estimate | Channel অনুযায়ী Artwork-এর আনুমানিক Pixel Coverage। |

**সীমাবদ্ধতা:** Estimate বাস্তব Ink Volume, Printer Telemetry বা নিশ্চিত Ink Cost নয়। Auto Nest হলো Rectangular Shelf Packing; এটি True-Shape Contour Nesting নয়। Output-এর আগে Final Preview পরীক্ষা করুন।

---

## ৪. কোন ধরনের কাজে ব্যবহার করা যায়?

নিচেরগুলো Demo/Evaluation-এর জন্য উদাহরণ Workflow। এই Repository-তে উদাহরণ Artwork বা বাস্তব Film Print Sample অন্তর্ভুক্ত আছে—এমন দাবি করা হচ্ছে না। নিজের বা ব্যবহারের অনুমতিপ্রাপ্ত Artwork দিয়ে পরীক্ষা করুন।

### Sample A — Photo Screen Printing

1. COLOR SEP-এ একটি Photograph খুলুন।
2. উপযুক্ত Photo/Multi-Ink Separation Workflow বেছে নিন।
3. প্রতিটি Color Channel Preview পরীক্ষা করুন।
4. প্রয়োজন থাকলে Gray বা Lite White Channel চালু করুন।
5. সব Channel যাচাই করে Plate প্রস্তুত করুন।

**Demo-তে দেখাবেন:** Original Photo, আলাদা Channel Preview এবং Final Plate।

### Sample B — Two/Three Color Logo

1. Logo Artwork খুলুন।
2. উপযুক্ত Spot বা Vector Style Workflow নির্বাচন করুন।
3. Eyedropper/Color Picker দিয়ে Ink Color বেছে নিন।
4. প্রতিটি Spot Channel আলাদাভাবে পরীক্ষা করুন।
5. প্রয়োজনীয় Plate Export করুন।

**Demo-তে দেখাবেন:** Original Logo, Spot Color Selection এবং পৃথক Plate।

### Sample C — CMYK + Spot Color

1. Artwork-এর প্রয়োজনীয় Process Color ও Named Spot নির্বাচন করুন।
2. CMYK এবং Spot Plate আলাদা করে দেখুন।
3. প্রতিটি Plate-এর Preview ও On/Off পরীক্ষা করুন।
4. Final Output-এর আগে Plate সংখ্যা যাচাই করুন।

**Demo-তে দেখাবেন:** CMYK Plate ও অতিরিক্ত Spot Plate।

### Sample D — Vector Text + Raster Photo

1. সমর্থিত PDF/AI Artwork RIP PRINT-এ খুলুন।
2. Artboard/Page Boundary ও Physical Size পরীক্ষা করুন।
3. Solid-Vector এবং Halftone Preview দেখুন।
4. LPI, Angle, Dot Shape ও Dot Size প্রয়োজন অনুযায়ী ঠিক করুন।
5. Selected Plate যাচাই করে ছোট Test Film তৈরি করুন।

**Demo-তে দেখাবেন:** একই Artwork-এর Solid Vector Text, Raster Photo এবং পৃথক Film Plate।

### Sample E — Solid Black Film

1. সমর্থিত Artwork খুলুন।
2. এক রঙের Solid Black কাজের জন্য K-only Solid Workflow নির্বাচন করুন।
3. অপ্রয়োজনীয় Color Plate বন্ধ আছে কি না দেখুন।
4. DPI নির্বাচন করে Preview পরীক্ষা করুন।
5. বাস্তব Film Output দিয়ে ছোট লেখা ও Solid Area যাচাই করুন।

### Sample F — External RIP TIFF Handoff

1. প্রয়োজনীয় TIFF Plate তৈরি করুন।
2. TIFF Package প্রস্তুত করুন।
3. Dimension, DPI, Polarity, Compression, Byte Order ও Plate Name যাচাই করুন।
4. Receiving RIP-এ Import করুন।
5. ছোট Test Output দিন।

---

## ৫. কেন SBD SUITE বিবেচনা করবেন?

- Color Separation ও RIP-এর জন্য একই Product Family-তে দুটি Desktop Application।
- Process CMYK এবং Spot Color Plate আলাদাভাবে নির্বাচন।
- প্রয়োজন অনুযায়ী Gray, Lite White ও Combined Selected-Color Channel।
- Halftone LPI, Angle, Dot Shape ও Dot Size নিয়ন্ত্রণ।
- Solid Vector ও Tonal Image-এর জন্য পৃথক Workflow।
- Artboard/Page Boundary ও Physical Size নিয়ন্ত্রণ।
- Job Queue, Nest, Tile ও Preflight-এর মতো Production Tool।
- Windows Driver এবং TIFF Handoff Workflow।

আপনার নিজের Artwork দিয়ে Preview, Exported Plate এবং বাস্তব Film Output পরীক্ষা করাই সফটওয়্যার মূল্যায়নের সবচেয়ে ভালো উপায়।

---

## ৬. Printer ও Platform Compatibility

Printer Queue Detect হওয়া মানেই Physical Printer Verified নয়। Exact Printer Model, Driver, Connection, Ink, Media, Resolution, Polarity ও Calibration অনুযায়ী ফলাফল ভিন্ন হতে পারে। Production-এর আগে নির্দিষ্ট Model/Driver/Media Combination বাস্তবে পরীক্ষা করা প্রয়োজন।

Project Documentation-এ HP DesignJet Z6 24/44 Roll-Width ও Per-Queue Profile Option উল্লেখ আছে। এটি প্রতিটি Z6 Model, Driver বা Media-এর জন্য Certification নয়।

TIFF Handoff সব Vendor-Specific TIFF Format Convert করে না। Receiving RIP-এর Specification মিলিয়ে নিন।

### Plotter ও macOS সম্পর্কে

- Documented Cutting Feature সমর্থিত SVG Line Geometry থেকে Basic HPGL/PLT File Export করে। এটি Offline File Export; সরাসরি Universal Cutter Control নয়। Vendor-Specific Protocol ও Machine Control-এর জন্য আলাদা Support এবং Test প্রয়োজন।
- Source-এ macOS APP ও DMG Build Path আছে। কিন্তু Mac Hardware/Build Validation এবং Direct macOS Printer Output আলাদাভাবে পরীক্ষা করতে হবে। শুধু Build Script থাকাকে Tested Mac Printing হিসেবে ধরা যাবে না।

---

## ৭. Demo, License, মূল্য ও যোগাযোগ

Software Demonstration, Trial Availability, বর্তমান মূল্য, License, Installation Assistance অথবা Printer Compatibility সম্পর্কে জানতে SBD Team-এর সঙ্গে যোগাযোগ করুন।

- **Email:** [sbdsuitesetup@gmail.com](mailto:sbdsuitesetup@gmail.com)
- **WhatsApp:** [+880 1989-124505](https://wa.me/8801989124505)

Compatibility সম্পর্কে জানতে আপনার Operating System, Exact Printer Model, Driver, Ink/Media এবং কী ধরনের Artwork Process করতে চান তা জানান।

শুধুমাত্র Official SBD Installer ও Update Package ব্যবহার করুন। এই Repository-এর Source File, GitHub ZIP বা Tag Archive-কে Ready-to-Install Customer Package মনে করবেন না।

---

## ৮. Screenshot ও Video Demo

নিজের SBD SUITE Application থেকে বাস্তব Screenshot ও Video Record করে Review-এর পর এখানে যোগ করুন।

প্রস্তাবিত Gallery:

1. COLOR SEP Workspace এবং Separation Mode।
2. Spot Color, Gray Ink ও Lite White Channel Preview।
3. RIP PRINT Workspace, Artwork Dimension ও DPI।
4. পৃথক CMYK এবং Spot Film-Plate Preview।
5. একই Artwork-এ Halftone ও Solid-Vector Preview।
6. Production Manager Job Queue, Nest/Tile ও Preflight।
7. বাস্তব Film Positive Output Sample; সঙ্গে Printer ও Media Details।

শুধু নিজের SBD Application Screenshot এবং প্রকাশের অনুমতি আছে এমন Artwork/Print ব্যবহার করুন। Customer Name, Private Artwork, Activation Key, Machine ID ও ব্যক্তিগত File Path সরিয়ে দিন।

---

## ৯. Support ও Bug Report

সমস্যা জানাতে নিচের তথ্য দিন:

- SBD SUITE Version ও কোন Application (COLOR SEP/RIP PRINT)।
- Windows/macOS Version।
- প্রযোজ্য হলে Exact Printer Model, Driver, Connection, Ink ও Media।
- Artwork Format এবং শেয়ার করার অনুমতিপ্রাপ্ত ছোট Sample।
- সমস্যা পুনরায় ঘটানোর ধাপ, Expected Result, Actual Result ও Error Log।
- Output সমস্যা হলে DPI, Media Size, Polarity, Selected Plate এবং Test Film-এর ছবি/Scan।

Public Issue-এ Activation Key, Private Artwork, Customer Data, Machine ID, Private Signing Key বা License-Issuer Secret দেবেন না।

---

## Product ও Ownership

**Product:** SBD SUITE  
**Applications:** SBD COLOR SEP + SBD RIP PRINTT  
**Copyright:** Copyright (c) 2026 Md. Shahidul Islam. All Rights Reserved.  
**Software Model:** Proprietary Software. All Rights Reserved.

SBD SUITE একটি Independent Software Project। Adobe, HP এবং অন্যান্য Product/Printer Name শুধুমাত্র Workflow বা Compatibility চিহ্নিত করার প্রয়োজনে উল্লেখ করা হয়েছে; সংশ্লিষ্ট Trademark তাদের নিজ নিজ মালিকের।
