# sparkmaxxer

Keeps your NVIDIA DGX Spark busy: a self-hosted runner for overnight jobs on open-weight models.

> **Early planning, not usable yet.** There's a design and a benchmark plan, but no runner code.

A DGX Spark has the memory for large models but writes slowly on them, which makes live use frustrating and the machine easy to leave idle. sparkmaxxer gives it a to-do list and works through it while nobody is watching.

## Milestones

1. **GitHub issues to draft PRs.** Label an issue in the evening and review a draft PR in the morning.
2. **3D print design.** Make many versions of a part and keep the best one that meets its dimensions.
3. **A non-code job on a public dataset.**

GitHub issues come first because they're the most straightforward job, not because they're the point.

## Docs

- [Design](docs/design.md)
- [Benchmark plan](docs/benchmark-plan.md): what to measure on a real Spark before building

## License

[MIT](LICENSE)
