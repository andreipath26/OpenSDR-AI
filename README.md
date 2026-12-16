# OpenSDR-AI

Research and development of an open, modular software-defined radio platform that improves on the original HackRF One through a stronger RF front end, higher usable bandwidth, better clocking and data movement, and local AI-assisted analysis.

This is an independent project. It is not affiliated with or endorsed by Great Scott Gadgets, HackRF, Analog Devices, Lime Microsystems, Ettus Research, or other referenced projects and vendors.

## Project status

**Stage:** Research and requirements definition. No hardware design has been selected or validated yet.

## Start here

- [Master roadmap](ROADMAP.md) — goals, research findings, candidate architectures, work phases, and decision gates.

## Working principles

- Compare measured capability, not headline frequency range alone.
- Keep RF capture and core DSP deterministic, inspectable, and usable offline.
- Use small signal models for bounded RF tasks and an optional local SLM for explanation and workflow assistance.
- Preserve raw captures, provenance, confidence, and reproducible analysis outputs.
- Treat every architecture and performance figure as a hypothesis until verified on hardware.
- Prefer modular, open interfaces and document licensing before reusing designs or code.
