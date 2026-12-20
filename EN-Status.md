# Test status

What each version has been through. "On a radio" means a UV-5R Mini **NRFB V0.05, Hardware V1.7**, flashed over the K1 cable with Python. The other types were not tested here.

| Version | How it was tested |
| --- | --- |
| 0.6 | tested on the computer and in the emulator; not yet on a radio |
| 0.1, 0.2, 0.2.1, 0.3, 0.3.1, 0.5 | **yes, on a radio** |
| 0.2.2, 0.4, 0.4.1 | **tested on a radio** |

## Site tools

| Tool | State |
| --- | --- |
| Browser installer (backup, install, restore) | **tested on a radio** |
| Channel editor: read, edit, export | tested on a computer (Node tests) |
| Channel editor: write to the radio | **tested on a radio** (same code as the installer) |
| Simulator | the real 0.5 firmware, no radio |

## CI

Every push to the `hacked-br` branch builds the firmware and runs the computer tests (transmit lock, keys, texts in the three languages). The badges below come straight from GitHub Actions.

[![HX CI](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/hx-ci.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/hx-ci.yml) [![Build](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/build.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/build.yml) [![Guard](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/guard.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/guard.yml) [![Pages](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/pages.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/pages.yml)

Found a problem on a real radio? Open an [issue](https://github.com/fernandofatech/uv5r-mini-hacked/issues) with the radio type (hold 8 at power-on) and the version.
