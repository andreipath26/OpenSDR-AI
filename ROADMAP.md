# OpenSDR-AI Master Roadmap

**Version:** 0.2 — portable-host research update  
**Last updated:** 2026-12-16  
**Status:** Research and requirements definition; no implementation or hardware design is yet validated.

## 1. Mission

Design an open, modular SDR platform and companion software that materially improves on the original HackRF One in practical RF performance, simultaneous analysis capability, data throughput, usability, and local signal interpretation.

The project will use AI where it is technically useful. It will not treat an LLM as a substitute for RF engineering, calibrated measurements, deterministic DSP, or hardware verification.

## 2. Initial research findings

### HackRF One baseline

The published HackRF One design is available as KiCad source in the [Great Scott Gadgets HackRF repository](https://github.com/greatscottgadgets/hackrf), including the [HackRF One schematic](https://github.com/greatscottgadgets/hackrf/blob/main/hardware/hackrf-one/hackrf-one.kicad_sch). The official documentation describes a four-layer PCB and the main signal chain: MAX2837/MAX2839 transceiver, MAX5864 ADC/DAC, RFFC5072 mixer/synthesizer, LPC43xx microcontroller, and a CPLD. Its ordinary host stream is 8-bit I/Q at up to 20 Msps, half-duplex.

### Existing successor: HackRF Pro

HackRF Pro is the current HackRF platform and must be treated as a primary benchmark. It retains backward compatibility while adding a TCXO, FPGA in place of the CPLD, improved RF performance and shielding, stronger RF-port protection, USB-C, extended-precision modes, and operation down to 100 kHz. Its standard mode remains 8-bit I/Q at up to 20 Msps, half-duplex; its special modes include 16-bit samples at lower rates and 4-bit samples up to 40 Msps.

### Candidate radio architectures

| Candidate | Published strengths | Important trade-off |
|---|---|---|
| HackRF Pro | Broad 100 kHz–6 GHz operating range, existing ecosystem, FPGA and clock/protection improvements | Half-duplex; standard stream remains 8-bit/20 Msps; no integrated Linux application host |
| AD9361-based design | 2×2 transceiver, 70 MHz–6 GHz, up to 56 MHz channel bandwidth | Does not cover the lower HF range without another path; requires a capable FPGA/data interface and careful RF design |
| ADRV9002-based design | 2×2, 30 MHz–6 GHz, 12 kHz–40 MHz bandwidth, low-power modes and integrated calibration/DPD features | Higher integration and software/board complexity; assess accessibility, cost, supply, and open tooling |
| LimeSDR Micro (LMS7002M + NXP LA9310) | 1T2R, full duplex, 30 MHz–3.8 GHz, 100 MHz RF bandwidth; onboard vector processor can offload DSP; compact M.2 module | Not continuous to 6 GHz; host integration, carrier board, power and thermal budget still matter; vendor lists it at US$600 |
| bladeRF 2.0 micro xA4 (AD9361 + Cyclone V) | 2×2 MIMO, 47 MHz–6 GHz, USB 3.0, programmable FPGA; listed at US$540 | Higher bandwidth and full duplex than HackRF, but needs a separate host for portable Linux UX; board-level power and enclosure remain |
| KrakenSDR | Five coherent receive channels, 24–1766 MHz, shared clock and Linux software | Specialized receive-only direction-finding platform, not a wideband TX/RX HackRF replacement |
| Direct RF-sampling RFSoC | Integrated fast converters, processing system, and programmable logic; high potential for onboard DSP | Much higher cost, power, heat, PCB complexity, and development burden; likely a bench/prototype tier rather than a small handheld baseline |

These are research candidates, not selected components. Published specifications are not interchangeable with board-level performance across all frequencies.

## 3. Provisional design goals

These goals are hypotheses for comparison and must be accepted, revised, or rejected at the requirements gate.

1. Improve **usable sensitivity, blocker tolerance, dynamic range, flatness, and calibration** across bands; do not optimize only for nominal tuning span.
2. Evaluate a modular architecture with a main RF path plus a separate low-frequency path if one RFIC cannot cover the target range well.
3. Evaluate one coherent receive channel as the baseline and a two-channel coherent receive option for phase comparison and direction-finding research.
4. Target materially more instantaneous bandwidth than HackRF One/Pro standard operation, subject to a measured data-path and power budget.
5. Use USB 3, PCIe, or another suitable high-throughput interface if the required I/Q throughput exceeds USB 2 capacity.
6. Provide switchable preselection/filtering, controlled attenuation, a bypassable LNA, and RF input protection as part of the front-end study.
7. Provide a stable internal reference clock, external synchronization, and a clear per-unit calibration path.
8. Keep capture, DSP, and analysis available offline. AI features must be optional and must not make core RF functions dependent on cloud services.
9. Keep the hardware and software modular, inspectable, and documented, with licenses checked before reuse.
10. Establish a product tier and cost target before committing to a compute-heavy architecture.
11. Treat the portable experience as a first-class system: compare an integrated low-power application processor against a detachable host module, and measure complete-system battery life, thermal behavior, boot time, and sustained streaming rather than judging the RF board alone.
12. Keep RF capture and time-critical DSP deterministic. A Linux host may run the UI, storage, GNU Radio/SoapySDR applications, and optional local AI, but it must not be required for safe low-level radio control or reliable capture.

## 4. AI and analysis concept

The radio data path should not send raw, continuous high-rate I/Q directly to a language model. The proposed flow is:

1. **RF and converter path:** capture signals with known gain, clock, and calibration metadata.
2. **FPGA/DSP path:** filter, channelize, decimate, detect candidate signals, and calculate measurable features.
3. **Signal-specific models:** run bounded low-latency tasks such as modulation hypotheses, signal detection, or anomaly scoring on short windows/features.
4. **Local SLM:** explain results, compare captures, answer questions, and select from explicit analysis tools.
5. **Evidence view:** expose the raw capture, waterfall/spectrogram, measurements, model version, confidence, and the operations used.

The SLM must label uncertain classifications as hypotheses, not facts. Supported-protocol decoders should be explicit modules. Preserve raw and processed data so model output can be checked. Initial AI work should focus on calibration support, signal triage, natural-language analysis, and report generation rather than autonomous transmission.

## 5. Work phases and gates

### Phase 0 — Scope and requirements

- Define target users, primary lawful use cases, handheld versus bench form factor, frequency bands, channel count, bandwidth, power, host platforms, budget, and desired openness.
- Define measurable comparisons against HackRF One, HackRF Pro, USRP B205mini-i, and LimeSDR.
- Define what “better” means per use case, including repeatable test conditions.
- **Gate 0:** approved requirements and measurable success criteria.

### Phase 1 — Source and ecosystem audit

- Inspect HackRF One and HackRF Pro schematics, PCB layouts, bills of materials, firmware, interfaces, revision history, and licenses.
- Inspect benchmark designs and existing open SDR hardware, drivers, APIs, and FPGA toolchains.
- Verify exact component availability, lifecycle, package, evaluation-board access, and development support.
- **Gate 1:** source/evidence ledger and component short list with open risks.

### Phase 2 — Architecture trade study

- Compare direct-conversion RFIC, mixer/converter, and direct RF-sampling options.
- Evaluate modular HF coverage, switchable RF filter banks, coherent RX channels, optional TX chain, and expansion connectors.
- Calculate I/Q throughput, USB/PCIe/Ethernet requirements, RAM/buffer needs, power, heat, shielding, and approximate BOM cost.
- **Gate 2:** selected architecture with documented rejected alternatives and reasons.

### Phase 3 — RF front-end and clock design

- Specify per-band filters, attenuation, LNA bypass/control, protection, gain staging, impedance, shielding, clocking, and calibration injection paths.
- Model expected noise figure, compression/blocker limits, image rejection, spurs, and frequency response.
- Design for test points and repeatable production calibration.
- **Gate 3:** reviewed RF requirements and simulation plan before schematic capture.

### Phase 4 — Digital, FPGA, and host data path

- Select MCU/SoC/FPGA and host interface based on throughput and power calculations.
- Define streaming, timestamping, triggering, buffering, firmware update/recovery, and stable host APIs.
- Build DSP blocks for channelization, filtering, detection, and signal measurements.
- Compare a separate smartphone-class application processor/compute module with an integrated baseband-plus-host design; include USB 3/PCIe throughput, suspend/resume, battery conversion losses, thermal limits, and Linux driver support.
- Prototype the portable Linux UI/software stack against an existing SDR before committing to a custom RF PCB; retain familiar SDR APIs where feasible.
- **Gate 4:** data-path design review and interface contract.

### Phase 5 — Local AI analysis stack

- Create reproducible, licensed datasets with simulated and real captures and explicit channel/hardware impairments.
- Benchmark signal-specific models for accuracy, robustness, latency, memory, and power on target hardware.
- Add an optional local SLM that calls only typed, observable analysis tools and links every claim to measurements/captures.
- Test out-of-distribution signals, overlapping signals, low SNR, and incorrect/ambiguous classifications.
- **Gate 5:** AI features meet documented reliability and resource targets; failures remain visible to users.

### Phase 6 — Prototype and verification

- Build prototype hardware only after the architecture and design reviews.
- Measure frequency response, sensitivity, noise figure, dynamic range, blocker tolerance, spurious responses, phase noise, clock drift, sample integrity, throughput, power, and temperature across frequency bands.
- Compare results to the same test protocol used for the benchmark hardware.
- Validate calibration repeatability and long-duration captures.
- **Gate 6:** published test report with raw measurements, setup, scripts, and known limitations.

### Phase 7 — Productization and release

- Finalize enclosure, connectors, thermal design, safety protections, manufacturing BOM, assembly and test fixtures, recovery/update process, documentation, and licensing.
- Review applicable EU/French radio and EMC requirements before any commercial or transmit-capable release.
- Publish reproducible hardware/software releases and a transparent compatibility matrix.
- **Gate 7:** release criteria, compliance plan, and manufacturing readiness review.

## 6. Benchmark metrics

Every hardware comparison should record, by frequency band and configuration:

- Tuning range and calibrated usable range.
- Instantaneous bandwidth and sustained lossless I/Q throughput.
- Effective number of bits/dynamic range, noise floor, sensitivity, and noise figure where measurable.
- Gain flatness, spurious-free dynamic range, image rejection, LO leakage, phase noise, and frequency error.
- Strong-signal blocking/compression behavior and recovery.
- Clock stability and multi-channel phase coherence.
- Power draw, temperature, and host CPU/FPGA utilization.
- Costed BOM, component lifecycle, and reproducibility of assembly/calibration.
- For AI: per-class precision/recall, calibrated confidence, false-positive rates, latency, memory, and performance under domain shift.

## 7. Research and decision log

| Topic | Current evidence | Status / next action |
|---|---|---|
| HackRF One hardware files | Public KiCad design and hardware notes in Great Scott Gadgets repository | Inspect schematic, PCB, BOM, revision-specific parts, and licensing in Phase 1 |
| HackRF Pro baseline | Official docs describe FPGA, TCXO, shielding, protection, precision modes, and backwards compatibility | Obtain/inspect full hardware sources and benchmark measured performance |
| AD9361 path | Vendor datasheet states 2×2, 70 MHz–6 GHz, up to 56 MHz bandwidth | Evaluate low-frequency companion path, board support, cost, supply, and performance |
| ADRV9002 path | Vendor describes 2×2, 30 MHz–6 GHz, 12 kHz–40 MHz, low-power modes | Verify design accessibility, evaluation support, lifecycle, costs, and host interface |
| LMS7002M path | Vendor states 100 kHz–3.8 GHz and up to 120 MHz RF bandwidth | Candidate only if sub-6 GHz coverage is acceptable or paired with another path |
| Portable Linux host concept (user-supplied Reddit discussion, r/hackrf) | Thread argues the gap is a portable Linux host/compute carrier for an SDR, with battery draw as a key constraint. This is a product hypothesis, not a validated engineering result. | Add a complete-system trade study: integrated application processor vs detachable host module; prototype software on existing radios before custom hardware |
| Current portable/embedded comparison | LimeSDR Micro integrates an LA9310 baseband/VSPA but uses an M.2 module; bladeRF xA4 provides 2×2 full-duplex SDR with USB 3; KrakenSDR targets coherent multi-channel direction finding; HackRF Pro remains half-duplex and is compatible with most PortaPacks per vendor Q&A | Compare whole-system portability, host software, power, RF capability and cost; these products are complements/benchmarks, not all direct substitutes |
| AI RF processing | Recent work demonstrates streaming FPGA CNN modulation classification; RFML surveys flag generalization/robustness limits | Use compact specialist models; evaluate on realistic captures, not only public synthetic sets |
| SLM interface | Proposed structured-measurement/tool-calling layer; not yet prototyped | Specify tool schema, local model/runtime, evidence citations, and failure handling in Phase 5 |

## 8. Open decisions

- Project name is currently **OpenSDR-AI**; confirm whether to retain it as the public brand.
- Public repository is requested; settle license and contribution policy before publishing reusable design/code.
- Target form factor: handheld, portable with a host, or bench instrument.
- Portable compute design: integrated Linux-capable application processor, low-power companion host module, or tethered phone/tablet; set a system power/battery target and thermal envelope.
- Required lower frequency edge and whether coverage must be continuous to 6 GHz.
- Required channel count and whether simultaneous TX/RX is a must-have.
- Target instantaneous bandwidth, usable dynamic range, and acceptable power draw.
- Target BOM and retail cost, manufacturing volume, and repairability.
- Whether a PortaPack-compatible interface is a priority or whether a new UI/accessory ecosystem is preferable.
- Whether TX is included in the first hardware revision, and which hardware-level constraints and jurisdictional requirements apply.

## 9. Update policy

Update this roadmap as research or measurements change project decisions. Each change should state the date, evidence/source, decision or hypothesis changed, impact on phases, and any remaining uncertainty. Clearly distinguish **measured**, **vendor-specified**, **research-reported**, and **inferred** claims.

## 10. HackRF One reference build cost estimate (research update)

**Estimate date:** 2026-12-16. This is a rough one-off self-assembly estimate for reproducing the published HackRF One design using its KiCad board/layout files. It is not a supplier quote, and it does not include engineering labor or RF test equipment.

The current KiCad-derived bill of materials listing reports **307 populated placements across 93 unique parts**. The official project README specifies a four-layer, 1.6 mm board with 50-ohm controlled-impedance routing. The central parts include the RFFC5072, MAX2837, MAX5864, LPC4320, and XC2C64A CPLD. Several costs are orderable through European distributors, but sourcing and stock for the legacy MAX2837/CPLD variants is not uniform across distributors. The exact board revision must be confirmed before purchasing; HackRF One revisions substitute some parts.

| Cost item | Preliminary range | Basis / uncertainty |
|---|---:|---|
| Components for one build | €120–€220 | One-off distributor pricing for the 93-part BOM; includes passives, RF switches, ICs, connectors, and allowance for small-quantity packaging/spares. MAX2837 and CPLD sourcing may change this materially. |
| Four-layer PCB order | €30–€100 | Prototype quantity, controlled-impedance stackup and finish; assumes ordering a small panel/quantity rather than one specially expedited board. Exact Gerbers, outline and fab options required for a quote. |
| Shipping, VAT and order fragmentation | €30–€100 | Assumes one-off sourcing split across suppliers. Some quoted distributor prices are ex-VAT; shipping minima vary. |
| Assembly consumables and programming adapter | €30–€100 | Stencil/paste or flux, soldering consumables, and suitable programming/debug connection; excludes an existing bench setup. |
| **Likely first-build cash outlay, with basic bench tools already owned** | **€210–€520** | Broad range reflects unavailable/restricted parts, small-quantity purchasing and shipping. A successful build is not guaranteed on the first PCB. |
| Bench tools, if starting from zero | add **€150–€500+** | Hot-air or reflow capability, temperature-controlled soldering, microscope/magnification and basic measurement/debug tools. |
| RF validation equipment | excluded | Reliable 1–6 GHz performance verification can require a suitable spectrum analyzer, signal source and/or VNA; existing lab access or borrowing can avoid this purchase. |

A genuine assembled HackRF One reseller listing is around €329 including VAT, though stock status varies. That is a useful price reference, not a guarantee of current availability. Building one clone is therefore a learning/research exercise, not a reliable way to save money. The most likely blockers are sourcing the exact parts and getting fine-pitch RF assembly and calibration right, rather than the bare PCB price.

**Next action before any order:** export the BOM for a chosen exact hardware revision from the KiCad project, match every MPN and footprint, check authorized stock and packaging, generate the board fabrication files, and obtain a live quote with France delivery/VAT. Do not substitute the MAX2837, CPLD, RF switches, or RF filters without checking both electrical performance and firmware compatibility.

## 11. Portable-host research update

**Update date:** 2026-12-16. The user supplied the text of a Reddit thread asking whether newer/better SDRs exist and proposing that the missing product may be a portable Linux host paired with an SDR. The original post is from roughly 2024, so its product comparisons are historical; the architecture idea is retained as a hypothesis for OpenSDR-AI.

Current manufacturer pages change the comparison materially. HackRF Pro is now the direct HackRF successor: 100 kHz–6 GHz, half duplex, USB 2.0, standard 8-bit I/Q at 20 Msps, plus optional 16-bit low-rate and 4-bit up-to-40-Msps modes. The vendor states it supports most PortaPacks. This weakens the claim that there is no newer HackRF, while leaving the Linux-host/software-platform question open. LimeSDR Micro demonstrates an embedded DSP direction with an NXP LA9310/VSPA, but it is a 30 MHz–3.8 GHz, 1T2R M.2 module rather than a finished handheld computer. bladeRF 2.0 micro xA4 is a compact 47 MHz–6 GHz, 2×2, USB 3.0 platform with FPGA processing. KrakenSDR’s five coherent channels and Linux/Pi software target direction finding, but its 24–1766 MHz tuning range and receive-only specialization make it a different category.

**Design implication (inference):** do not merely attach a general-purpose SBC to a radio and assume the result is better. Treat radio, compute host, battery/power conversion, thermal design, storage, controls/display, enclosure and software as one portable system. Compare (a) a detachable low-power host module connected to an SDR over USB 3/PCIe, (b) an integrated application/baseband processor architecture, and (c) a phone/tablet as the host. First prototype the software and workflow on available radios, then use measured energy per captured gigabyte, sustained lossless throughput, battery runtime, temperature, boot/resume time, and total cost to select the hardware direction. Keep the SLM on the host side of an explicit analysis API; it should interpret DSP measurements/captures without being placed in the real-time sample loop.

**Primary references:** [HackRF Pro specifications](https://greatscottgadgets.com/hackrf/pro/), [HackRF Pro Q&A](https://www.greatscottgadgets.com/2025/06-27-hackrf-pro-q-a/), [LimeSDR Micro specifications](https://limemicro.com/sdr/limesdr-micro/), [bladeRF 2.0 micro xA4](https://www.nuand.com/product/bladeRF-xA4/), and [KrakenSDR specifications](https://www.krakenrf.com/product-page/krakensdr). Reddit discussion supplied by the user: [r/hackrf thread](https://www.reddit.com/r/hackrf/s/b8p4KMhsQv).
