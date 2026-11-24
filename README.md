# mneme-claude-ship-unavailable-lab (synthetic)

Disposable fixture repository for case CS1-07 of the CS1 Claude Ship
coexistence experiment. Everything here is synthetic: no customer data,
credentials or proprietary fixtures.

It carries the same application and the same `mneme trusted gate` workflow as
`mneme-claude-ship-lab`, but deliberately **no decision memory**: there is no
`.mneme/project_memory.json` on `main`. The gate therefore cannot evaluate any
pull request here, and under the `closed` availability posture every ordinary
change must fail the required check as UNEVALUATED.
