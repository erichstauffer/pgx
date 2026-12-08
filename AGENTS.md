# PGX · Physical Goods Exchange

PGX has no Erich OS project of its own. Its work belongs to `physical-goods` (personal). Use the erich-os-projects skill at `~/.agents/skills/erich-os-projects/SKILL.md` from `~/Downloads/physical-goods`, or pass `--project physical-goods`. Check access and read existing project and task records before substantive work. Track requested work in Erich OS with an owner and done-when condition; mark it in progress before execution. Update records at milestones and before reporting, log actual agent time, and read updates back. Include project/task links and statuses in final reports. If tracking fails, report the blocker and stop execution.

Erich OS is authoritative. Keep tasks out of repository files and GitHub Issues. Store documents and code only; no credentials, backups, patient records, or raw client downloads. Link external files. Scan the entire Git history for credentials before the first push and each new import.

## Rules

- **Only a standard.** This repository holds the spec and its example exchanges, never code, a server or a library. Implementations live in each app's repository. [ECOSYSTEM.md](https://github.com/erichstauffer/physical-goods/blob/main/ECOSYSTEM.md) in Physical Goods says what each part is for.
- **The spec changes here first.** A change to PGX goes into `PGX.md` and `v1/examples/`, then into its Google Doc in the same piece of work, then into each app that implements it. Each app's `web/test/fixtures/protocol-v1/` folder is a copy.
- **Versions follow PGX.md, section 10.** Within version 1, only add: a new optional field, kind, event type, health key or error code. Anything else is version 2, with its own address.
- **Nothing here says washer, laundry or home.** Device-specific signals and settings belong to the device's own repository.
- **No keys in examples.** A real key (`pgd1_…`) never goes into this repository.
- **The Laundry Monitor architecture diagram** (https://claude.ai/artifact/SC7ZYVJQ85KTjSdjniAhUw) changes with any change to the protocol it shows. Read it, edit it, and publish to the same address, with a new version, date and change-log line.
- **Brand.** Anything made to be seen uses the Physical Goods brand (`BRAND.md` in physical-goods).
