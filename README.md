# 10 Industry-Standard Schematic Diagram References

Curated for testing a JSON → SVG schematic converter. Each entry is from a
recognized standards body, regulator, vendor, or industry-leading reference
so that the visual conventions you target stay aligned with what real engineers,
architects, and operators expect to see.

The list deliberately spans different domains so the JSON schema you're
designing is stress-tested against very different layout and symbol needs:
dense small-symbol electronics, hierarchical power one-lines, process plant
P&IDs with instrument circles and signal-line styles, fluid-power valve
diagrams, software/cloud architecture, and process / data modeling notations.

---

## 1. Arduino UNO Rev3 — Electronic Circuit Schematic
**Standard / convention:** IEEE 315 / IEC 60617 component symbols, hierarchical net labels
**Why it's representative:** Canonical maker/embedded schematic — small symbols, dense pin labeling, multi-block layout (power supply, MCU, USB bridge, headers), CC-licensed and reproducible.
**Local file:** `01_arduino_uno_rev3_schematic.pdf`
**Source:** https://docs.arduino.cc/resources/schematics/A000066-schematics.pdf
**Hardware page:** https://docs.arduino.cc/hardware/uno-rev3

## 2. DOE / NRC Electrical Schematics Fundamentals Handbook
**Standard / convention:** ANSI Y32.2 (IEEE 315), DOE-HDBK-1016/1-93
**Why it's representative:** US Nuclear Regulatory Commission–hosted reference covering 19 different schematic types in one document — overall plant 1-line, 7.2 kV / 4.16 kV / 600 V / 480 V single-lines, three-line diagrams, MCC, AOV/MOV schematics, panel diagrams, wiring/connection diagrams, conduit/tray layout, and instrument loop diagrams. This is the closest thing to "every industrial electrical schematic flavor in one PDF."
**Local file:** `02_doe_nrc_electrical_schematics_handbook.pdf`
**Source:** https://www.nrc.gov/docs/ML1025/ML102530301.pdf

## 3. Eaton — NEMA vs IEC Schematic Diagram Symbols (Motor Control)
**Standard / convention:** NEMA ICS, IEC 60617
**Why it's representative:** Vendor-published cross-reference of the two dominant motor-control schematic conventions — across-the-line non-reversing starters, reversing starters with forward-reverse-stop, combination starters with fused disconnect. Critical if your JSON spec needs to handle both NEMA and IEC symbol variants.
**Local file:** _(Eaton CDN blocks scripted downloads — open the URL in a browser)_
**Source:** https://www.eaton.com/content/dam/eaton/products/electrical-circuit-protection/medium-voltage-vacuum-circuit-breakers/comparison-nema-iec-schematic-diagrams-mz081001en.pdf

## 4. P&ID — ISA 5.1 Symbols & Loop Diagrams
**Standard / convention:** ANSI/ISA 5.1, ISO 14617-6
**Why it's representative:** Concise reference for the four ISA 5.1 graphical elements (discrete instruments, shared control/display, computer function, PLC) across the three location categories (primary, auxiliary, field). Covers tag identifiers (FIC045-style), signal-line styles (pneumatic, electrical, hydraulic, capillary, software), and loop diagrams.
**Local file:** `04_pid_isa_symbols_loop_diagrams.pdf`
**Source:** https://kh.aquaenergyexpo.com/wp-content/uploads/2024/01/PID-Symbols-ISA-Symbols-And-Loop-Diagram.pdf
**ANSI overview:** https://blog.ansi.org/ansi/ansi-isa-5-1-2024-instrumentation-symbols/

## 5. P&ID — Honeywell-style Process Overview Deck
**Standard / convention:** ANSI/ISA 5.1
**Why it's representative:** 54-slide deck stepping from process flow diagrams (PFDs) up through full P&IDs, including ISA instrument identification letters A–Z, control schemes, and interlock/logic notation. Useful as test data because it shows the same process at different levels of abstraction.
**Local file:** `05_pid_honeywell_overview.pdf`
**Source:** https://kh.aquaenergyexpo.com/wp-content/uploads/2023/02/PIDs-Piping-and-Instrument-Diagrams.pdf
**Lucidchart guide:** https://www.lucidchart.com/pages/tutorial/p-and-id

## 6. BPMN 2.0 — Business Process Model & Notation
**Standard / convention:** OMG BPMN 2.0 / ISO/IEC 19510
**Why it's representative:** Global de-facto standard for business process diagrams. Tests pool/lane (swimlane) layout, four element categories (events, activities, gateways, flow connectors), 116 element types, message flows, and choreography vs collaboration vs process diagrams.
**Local file:** `06_bpmn_2.0_reference_diagrams.pdf`
**Source (mirror):** https://www.globaluniversityalliance.org/wp-content/uploads/2017/10/Business-Process-Model-and-Notation.pdf
**Official spec home:** https://www.omg.org/spec/BPMN/2.0/PDF
**Live examples:** https://www.bpmn.org/

## 7. CED Engineering — Electrical Drawings, Controls, PLC Ladder Logic
**Standard / convention:** NEC, NEMA, IEC, IEEE 315
**Why it's representative:** 147-page training document specifically structured around three drawing types: one-line power distribution schematics, wiring diagrams, and control drawings. Includes a standalone PLC relay ladder logic section — useful because ladder logic is a unique schematic style (rails, rungs, normally-open/closed contacts, output coils) that most converters get wrong.
**Local file:** `07_ced_electrical_drawings_oneline_ladder_plc.pdf`
**Source:** https://www.cedengineering.com/userfiles/Intro%20to%20Electrical%20Codes,%20Drawings,%20Controls%20&%20Lighting%20Systems.pdf

## 8. ISO 1219 — Hydraulic & Pneumatic Circuit Diagrams
**Standard / convention:** ISO 1219-1:2012 (symbols), ISO 1219-2:2011 (circuits)
**Why it's representative:** International standard for fluid-power schematics — covers directional valves drawn as multi-position boxes (a layout pattern unique to fluid power), single-/double-acting cylinders, pumps, accumulators, filters, with strict rules about flow direction and connection points.
**Local file:** `08_iso_1219_pneumatic_hydraulic_symbols.pdf`
**Source:** https://maredu.hcg.gr/modules/document/file.php/ASP335/SIMBOLOGIA-PNEUMATICA-ISO-1219-1.pdf
**ISO catalog page:** https://www.iso.org/standard/60184.html
**Practical reading guide:** https://stauff.com/en/blog/products/correctly-reading-circuit-symbols-according-to-din-iso-1219

## 9. UML Class Diagrams — Reference Examples Library
**Standard / convention:** OMG UML 2.5 (ISO/IEC 19505)
**Why it's representative:** Tests three-compartment class boxes (name / attributes / operations), visibility markers (+, -, #, ~), and six relationship arrow styles (association, dependency, aggregation, composition, generalization, realization). The site below has worked examples for online shopping, library management, hospital management, DICOM medical imaging, and Android — different sizes, all UML-conforming.
**Local file:** _(interactive web pages — no single canonical PDF)_
**Source:** https://www.uml-diagrams.org/class-diagrams-examples.html
**Companion (Wikipedia / spec):** https://en.wikipedia.org/wiki/Class_diagram

## 10. AWS Three-Tier Reference Architecture
**Standard / convention:** AWS Architecture Iconography v2024
**Why it's representative:** Cloud reference architectures use branded service icons, region/AZ/VPC nested-container layout, and labeled connectors with security-group annotations. AWS publishes the SRA as an editable source you can dissect, which is rare.
**Local file:** _(AWS hosts source as PowerPoint/SVG inside an authenticated S3 link — open the URL)_
**SRA whitepaper + downloadable diagram source:** https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/architecture.html
**Sample workshop with diagrams:** https://github.com/aws-samples/aws-three-tier-web-architecture-workshop
**Azure equivalent (alternate):** https://learn.microsoft.com/en-us/azure/architecture/browse/

# 10 More Industry-Standard Reference Schematics

A second batch — this time all real products, sister-set to the first batch's
Arduino UNO entry. Each is the actual published schematic of a board, board
family, or vendor reference design that engineers use as a starting point for
their own work.

The mix targets **schematic styles your JSON → SVG converter should handle
gracefully**: small two-page reduced schematics, full multi-sheet board
designs with hierarchical blocks, learning-guide layouts that embed schematics
inside narrative documents, vendor reference-design app notes, and historic
hand-drawn-to-CAD legacy schematics. All are publicly distributed by their
authors.

---

## 11. Raspberry Pi 4 Model B — Reduced Schematic
**Publisher:** Raspberry Pi Ltd.
**Why it's representative:** The single-board-computer schematic many engineers know best — BCM2711 SoC, LPDDR4 memory, dual-band WiFi/BT module, gigabit Ethernet, dual micro-HDMI, USB 3.0, and the 40-pin GPIO header. "Reduced" means proprietary RF and DDR routing details are stripped, but the digital schematic is fully readable.
**Local file:** `11_raspberry_pi_4_model_b_schematic.pdf`
**Source:** https://datasheets.raspberrypi.com/rpi4/raspberry-pi-4-reduced-schematics.pdf

## 12. Raspberry Pi 3 Model B+ — Reduced Schematic
**Publisher:** Raspberry Pi Ltd.
**Why it's representative:** Earlier-generation Pi (BCM2837B0) — useful as a comparison sheet to the Pi 4 since the layout grammar (power tree at top, USB hub, SoC core block, GPIO breakout) is the same family but the components differ. Good test for handling near-but-not-identical designs.
**Local file:** `12_raspberry_pi_3b_plus_schematic.pdf`
**Source:** https://datasheets.raspberrypi.com/rpi3/raspberry-pi-3-b-plus-reduced-schematics.pdf

## 13. Raspberry Pi Pico — Datasheet with Full Board Schematic
**Publisher:** Raspberry Pi Ltd.
**Why it's representative:** Microcontroller-class board built on RP2040 — much simpler than the Pi 4 SBC, but published in the datasheet alongside mechanical drawings, pinout tables, and the full SCH. Good test case for converters that need to render schematic sheets *embedded in larger technical documents* rather than as standalone pages.
**Local file:** `13_raspberry_pi_pico_datasheet.pdf`
**Source:** https://datasheets.raspberrypi.com/pico/pico-datasheet.pdf
**Hardware design guide (companion):** https://datasheets.raspberrypi.com/rp2040/hardware-design-with-rp2040.pdf

## 14. BeagleBone Black Rev C — Full Schematic
**Publisher:** BeagleBoard.org Foundation (mirrored at SparkFun)
**Why it's representative:** 10-page hierarchical schematic — cover page → power management → DDR3L memory → AM3358 Sitara processor → Ethernet/USB/HDMI → expansion headers → eMMC/microSD → debug/JTAG → user IO. Excellent example of a properly partitioned multi-sheet design with cross-sheet net references.
**Local file:** `14_beaglebone_black_rev_c_schematic.pdf`
**Source:** https://cdn.sparkfun.com/datasheets/Dev/Beagle/BBB_SCH_C.pdf
**System Reference Manual (companion):** https://cdn.sparkfun.com/datasheets/Dev/Beagle/BBB_SRM_C.pdf

## 15. ESP32-S3-DevKitC-1 — Espressif Reference Schematic
**Publisher:** Espressif Systems
**Why it's representative:** WiFi/Bluetooth/Thread microcontroller dev board with the auto-program circuit (DTR/RTS → EN/IO0 logic table is printed right on the schematic), USB Type-C, USB-to-UART bridge, and the WROOM-1 module. Two-sheet condensed format — common for modern IoT dev boards.
**Local file:** `15_esp32_s3_devkitc_1_schematic.pdf`
**Source:** https://dl.espressif.com/dl/schematics/SCH_ESP32-S3-DevKitC-1_V1.1_20220413.pdf
**Espressif schematics directory:** https://www.espressif.com/en/support/download/documents

## 16. STM32 Nucleo-64 (MB1136) — UM1724 User Manual with Schematics
**Publisher:** STMicroelectronics
**Why it's representative:** ST's Nucleo line is the de facto "STM32 Arduino-form-factor" reference. The UM1724 user manual carries the full 4-sheet schematic for the MB1136 board family covering 30+ different STM32 MCU variants on the same PCB layout — interesting test for diff-aware rendering across schematic revisions.
**Local file:** `16_stm32_nucleo64_um1724.pdf`
**Source (Farnell mirror; ST.com blocks scripted access):** https://www.farnell.com/datasheets/1948962.pdf
**Original ST page:** https://www.st.com/en/evaluation-tools/stm32-nucleo-boards/documentation.html

## 17. Adafruit HUZZAH32 — ESP32 Feather Learning Guide (incl. schematic)
**Publisher:** Adafruit Industries (CC BY-SA 3.0)
**Why it's representative:** Adafruit's "Feather" is one of the most popular small-form-factor microcontroller standards (50.8 × 22.86 mm, 28-pin pinout). The learning guide PDF embeds the schematic alongside pinout, fabrication print, and tutorial — useful for testing whether your renderer can extract a schematic page from a mixed-content document.
**Local file:** `17_adafruit_huzzah32_esp32_feather.pdf`
**Source:** https://cdn-learn.adafruit.com/downloads/pdf/adafruit-huzzah32-esp32-feather.pdf

## 18. Adafruit Feather RP2040 — Learning Guide with Schematic
**Publisher:** Adafruit Industries (CC BY-SA 3.0)
**Why it's representative:** Adafruit's take on the RP2040, with LiPo charging, USB-C, STEMMA QT (Qwiic) I²C, and NeoPixel. Side-by-side with the official Pico (#13), this is a "same chip, different reference design" comparison — the kind of pair that tests whether your converter is identifying common subblocks across designs.
**Local file:** `18_adafruit_feather_rp2040.pdf`
**Source:** https://cdn-learn.adafruit.com/downloads/pdf/adafruit-feather-rp2040-pico.pdf

## 19. Apple II — Historic Schematic
**Publisher:** Apple Computer (1977 era), preserved by ReactiveMicro
**Why it's representative:** The schematic Steve Wozniak drew that defined the personal computer industry. CPU section (6502), video generator, system timing, RAM bank, expansion slots — drawn in a notation style that predates modern EDA conventions. Good torture-test for any converter that aims to be neutral across schematic eras and styles.
**Local file:** `19_apple_ii_historic_schematic.pdf`
**Source (preservation mirror):** https://downloads.reactivemicro.com/Apple%20II%20Items/Hardware/II_&_II+/Schematic/Apple%20II%20Schematics.pdf
**More Apple II hardware archives:** https://downloads.reactivemicro.com/Apple%20II%20Items/Hardware/

## 20. TI TPS40055 Wide-VIN Buck Converter — Reference Design
**Publisher:** Texas Instruments (Application Report SLVA432)
**Why it's representative:** Pure power-electronics schematic — no MCU, no digital logic. Wide-input synchronous buck converter with Type-III compensation. Tests whether your converter handles *analog-density* schematics (op-amp networks, RC compensation chains, current-sense networks, MOSFET gate-drive circuits) which look very different from microcontroller-board schematics dominated by digital nets.
**Local file:** `20_ti_tps40055_buck_converter_reference_design.pdf`
**Source:** https://www.ti.com/lit/an/slva432/slva432.pdf
**TI Reference Design library (browse for more):** https://www.ti.com/reference-designs/

---

## How this batch complements the first ten

The first batch (1–10) was about **standards and conventions** — the symbol
libraries and layout grammars. This batch (11–20) is about **real designs
expressed in those conventions**. If you imagine your converter producing
output, batch 1 tells you what symbols and layout rules to support; batch 2 is
the test corpus you actually want to render.

A few patterns specifically worth catching:

- **Reduced vs. full schematics.** Pi 4 and Pi 3B+ are "reduced" — DDR/RF removed. BeagleBone Black is "full." A good schema should mark unrouted nets explicitly.
- **Single-sheet vs. multi-sheet.** Pico and ESP32-S3-DevKitC-1 fit on 1–2 pages; BeagleBone Black is 10 pages with cross-sheet net labels. Schema needs hierarchy support.
- **Schematic-in-document vs. standalone.** Adafruit guides embed schematics in tutorial PDFs. STM32 Nucleo embeds them in user manuals. Standalone schematics like ESP32-S3-DevKitC are pure SCH PDFs. Detection step matters.
- **Era-specific drawing conventions.** Apple II uses 1970s notation (74-series IC blocks with tabular pinouts, hand-drawn layout style). Modern Adafruit/ESP designs use rectangular-block pin grids and net labels. Both are valid; tests the breadth of your symbol library.
- **Digital-dense vs. analog-dense.** TI TPS40055 is almost entirely passives, op-amps, and a controller IC — very different topology from any of the digital boards. If your renderer handles all of #11–20, it's not over-fitted to MCU-style schematics.

All ten downloaded successfully and are bundled in the ZIP.
