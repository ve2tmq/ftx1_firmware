# Yaesu FTX-1 Firmware Research

This project documents reverse engineering, patch source code, and offline verification for the Yaesu FTX-1 firmware. The current combined build targets the **Japanese (JA) stock DISPLAY V01-10 and MAIN V01-13 base firmware**, implementing standalone on-radio FT8 RX/TX, CW Morse decoding, as well as SWR SCAN and paged softkeys based on the SQ9PD mod.

Start with the [Reproduction Guide](docs/reproduce.md). The guide provides PowerShell commands, pinned dependencies, input and output SHA-256 hashes, and task instructions ready to be handed directly to AI tools. [AGENTS.md](AGENTS.md) points to the same workflow.

| Contents | Entry Point |
| --- | --- |
| Patch source code, packaging tools, and regression tests | [patch](patch/) |
| FT8, CW_DEC, and SWR SCAN operation | [Operation Guide](docs/operation.md) |
| DISPLAY, MAIN, and IFDSP reverse engineering | [Analysis Guide](docs/analysis.md) |
| Softkey & SWR protocol, rendering, and state machine | [SQ9PD Mod Analysis](docs/sq9pd-swr-custom-button-analysis.md) |
| Robot 36 SSTV preliminary research | [SSTV Handover](docs/sstv/交接文档.md) |
| Dependency sources and licenses | [Third-Party Notices](third_party/README.md) |

Both combined firmware images are generated locally from stock inputs, and their build hashes match the fixed builds in the development workspace. Real-hardware flashing and RF measurements for this fixed build are still pending verification. SWR scanning transmits RF.

Original code and documentation in this repository are licensed under [GPLv3](LICENSE). Yaesu firmware, third-party firmware diffs, toolchains, and Ghidra projects are prepared or generated locally by the reproducer.

