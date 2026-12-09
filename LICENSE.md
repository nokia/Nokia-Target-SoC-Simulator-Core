# Licensing

The Nokia Target SoC Simulator (tss-core) project contains components licensed under different open-source licenses to allow third-party and proprietary simulation models to interface with TSS.

**There is no single license for the whole repository.** Use the component matrix below to see which license applies to each part of the tree.

The **full, unmodified license texts** are the only authoritative legal wording. They live under [`LICENSES/`](LICENSES/):

- [`LICENSES/GPL-2.0-only.txt`](LICENSES/GPL-2.0-only.txt)
- [`LICENSES/LGPL-2.1-only.txt`](LICENSES/LGPL-2.1-only.txt)

This document is a guide only. It does not replace those files.

**Copyright** (c) Nokia. See per-file notices in the source tree when present.

---

## 1. LGPL v2.1 (`LGPL-2.1-only`)

The **public client API library (`libtssapi`)** is licensed under the **GNU Lesser General Public License, version 2.1 only**.

This license allows proprietary, commercial, and third-party simulation models to dynamically link against `libtssapi` without triggering the copyleft requirements of the GPL on the simulation models themselves.

- **Components**: `libtssapi`
- **Location**: `src/tssapi/` (including public headers in `src/tssapi/include/`)
- **License Text**: [`LICENSES/LGPL-2.1-only.txt`](LICENSES/LGPL-2.1-only.txt)
- **SPDX Identifier**: `LGPL-2.1-only`

---

## 2. GPL v2.0 (`GPL-2.0-only`)

All **server binaries, tools, utilities, and test suites** are licensed under the **GNU General Public License, version 2.0 only**.

- **Components**:
  - `tss-server` (`src/tss_server/`) — TSS central orchestration server
  - `tss-initiator` (`src/tss-initiator/`) — Command-line transaction utility
  - `tss-logparser` (`src/tsslogparser/`) — Transaction log parser and handlers
  - Test suites and test fixtures (`test/api/`, `test/ft/`, `test/ut/`)
  - Build helper scripts
- **License Text**: [`LICENSES/GPL-2.0-only.txt`](LICENSES/GPL-2.0-only.txt)
- **SPDX Identifier**: `GPL-2.0-only`

---

## Summary Matrix

| Component | Path | License | SPDX Identifier | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **`libtssapi`** | `src/tssapi/` | LGPL v2.1 only | `LGPL-2.1-only` | Linking seam for models & applications |
| **`tss-server`** | `src/tss_server/` | GPL v2.0 only | `GPL-2.0-only` | Central simulation daemon |
| **`tss-initiator`** | `src/tss-initiator/` | GPL v2.0 only | `GPL-2.0-only` | CLI test initiator tool |
| **`tss-logparser`** | `src/tsslogparser/` | GPL v2.0 only | `GPL-2.0-only` | Log parsing tool and built-in plugins |
| **Test Suites** | `test/` | GPL v2.0 only | `GPL-2.0-only` | Unit, functional, and API test suites |
