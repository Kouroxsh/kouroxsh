# Portfolio

A selection of existing projects. The sample data below is synthetic, and the recorded results are from local runs, not customer deployments.

| Project | Preview | Verification |
| --- | --- | --- |
| [Healflow](https://github.com/Kouroxsh/Healflow) | [Self-healing automation case study](https://github.com/Kouroxsh/Healflow/blob/main/docs/CASE_STUDY.md) | 58 tests passed against PostgreSQL 17.12; concurrent worker claims, transactional recovery and rollback; earlier browser verification |
| [shop-sync](https://github.com/Kouroxsh/shop-sync) | [Before and after](https://github.com/Kouroxsh/shop-sync/blob/main/docs/DEMO.md) | 14 tests passed; local sync demo ran |
| [watcher-bot](https://github.com/Kouroxsh/watcher-bot) | [Polling and notifications](https://github.com/Kouroxsh/watcher-bot/blob/main/docs/DEMO.md) | 46 tests passed; local mock demo ran |
| [api-admin](https://github.com/Kouroxsh/api-admin) | [Actual admin screenshots and walkthrough](https://github.com/Kouroxsh/api-admin/blob/main/docs/DEMO.md) | Go build, vet, 30 tests and separate HTTP smoke test passed locally; remote CI not confirmed |
| [subscription-theme](https://github.com/Kouroxsh/subscription-theme) | [Desktop and mobile previews](https://github.com/Kouroxsh/subscription-theme#previews) | Existing visual previews; not rerun |
| [Terrat](https://github.com/Kouroxsh/Terrat) | [Demo GIF](https://github.com/Kouroxsh/Terrat#readme) · [releases](https://github.com/Kouroxsh/Terrat/releases) | Existing demo and release documentation; not rerun |
| [corex-tunnel](https://github.com/Kouroxsh/corex-tunnel) | [Network architecture and documentation](https://github.com/Kouroxsh/corex-tunnel#readme) | Source documentation; deployment not tested |

## Readiness checklist

- [x] Add reproducible local demonstrations and verified outputs for the two Python tools.
- [x] Document the shop API architecture and its current verification gap.
- [x] Link existing previews and release documentation.
- [x] Diagnose the shop API source corruption, reproduce the build and run the test suite locally.
- [ ] Confirm remote GitHub Actions CI (latest result failed; job logs unavailable).
- [x] Capture actual shop admin screenshots after the build passes.
- [x] Validate the compiled shop API with a separate HTTP client and disposable local database.
- [ ] Validate real third-party integration in an authorized provider sandbox.
- [ ] Add safe, isolated online demos where hosting is available (private browser simulation created; deployment pending).
- [ ] Add these case links to the personal website.

For project inquiries: [Telegram](https://t.me/itz_kouroxsh) or [email](mailto:nightlandcompany@proton.me).
