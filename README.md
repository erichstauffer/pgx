# PGX · Physical Goods Exchange

PGX is the protocol Physical Goods devices use to check in to a server. A device sends who it is, how it is, what its sensors read and what happened. The server answers with what it stored, the time, the device's settings and any firmware update. It is a sibling of EOX (Erich OS Exchange) and AOX (Anatta OS Exchange).

Version 1 was accepted on December 8, 2026. The Laundry Monitor app and Home OS both serve it, at `POST /api/device/v1/checkin`. No board speaks it yet: the laundry boards' firmware will be the first.

| File | Contents |
|---|---|
| [PGX.md](PGX.md) | The spec, version 1 |
| [`v1/examples/`](v1/examples/) | Seven example exchanges, each a request and the answer it should get (PGX.md, section 12). No file holds a key |

## Where it is used

| Repository | What it holds |
|---|---|
| [physical-goods](https://github.com/erichstauffer/physical-goods) | The plans PGX came from: the [Home OS plan](https://github.com/erichstauffer/physical-goods/blob/main/HOME-OS-PLAN.md) (section 4 set its rules) and the [long-term plan](https://github.com/erichstauffer/physical-goods/blob/main/LONG-TERM-PLAN.md) |
| [laundry-monitor](https://github.com/erichstauffer/laundry-monitor) | A server (`web/src/lib/device/`) and, later, the first firmware |
| [home-os](https://github.com/erichstauffer/home-os) | A server, from the same code (`web/src/lib/device/`) |

Each server's tests run a copy of `v1/examples/` (`web/test/fixtures/protocol-v1/`). These files are the originals: when they change, copy them again.

- [Google Doc copy of the spec](https://docs.google.com/document/d/1IFC2eTsC9EM9ceYJ2Cl1c0PEhXzSsAqMcaCdGVTW52c/edit)
- Tracked in Erich OS under [Physical Goods](https://os.erichstauffer.com/projects/physical-goods)
