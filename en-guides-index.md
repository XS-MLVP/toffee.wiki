[源文档 / Source](https://github.com/XS-MLVP/toffee/blob/main/docs/en/guides/index.md) · [中文](https://github.com/XS-MLVP/toffee/wiki/zh-guides-index)

# How-to guides

These guides are organized around project tasks. New users should start with the
[accumulator tutorial](https://github.com/XS-MLVP/toffee/wiki/en-getting-started-index); defaults and constraints belong in the [reference](https://github.com/XS-MLVP/toffee/wiki/en-reference-index).

## Connect and run simulation

| Task | Guide |
| --- | --- |
| Create a backend, start tests, and reuse fixtures | [Execution and Backend](https://github.com/XS-MLVP/toffee/wiki/en-guides-execution-and-backend) |
| Wait for clocks, signals, timeouts, or external events | [Triggers](https://github.com/XS-MLVP/toffee/wiki/en-guides-triggers) |
| Recognize conditions across cycles | [Compiled triggers, Sequence, and FSM](https://github.com/XS-MLVP/toffee/wiki/en-guides-compiled-triggers) |
| Receive persistent notifications and capture snapshots | [Subscriptions](https://github.com/XS-MLVP/toffee/wiki/en-guides-subscriptions) |
| Integrate HTTP, queues, and background services | [asyncio and pytest](https://github.com/XS-MLVP/toffee/wiki/en-guides-asyncio-and-pytest) |

## Organize verification components

| Task | Guide |
| --- | --- |
| Start a project or check component dependencies and inheritance | [Initialize and check a verification project](https://github.com/XS-MLVP/toffee/wiki/en-guides-project-layout) |
| Bind signals, structured Bundles, and fixed unpacked arrays | [Signals, Bundles, and arrays](https://github.com/XS-MLVP/toffee/wiki/en-guides-data) |
| Drive single-cycle, multicycle, or overlapping inputs | [Drivers](https://github.com/XS-MLVP/toffee/wiki/en-guides-drivers) |
| Capture outputs without missing brief responses | [Monitors](https://github.com/XS-MLVP/toffee/wiki/en-guides-monitors) |
| Connect components and stateful models | [Agents and reference models](https://github.com/XS-MLVP/toffee/wiki/en-guides-agents-and-reference-models) |
| Compare and associate transactions | [Scoreboards](https://github.com/XS-MLVP/toffee/wiki/en-guides-scoreboard) |
| Use ready/valid channel views | [Protocols](https://github.com/XS-MLVP/toffee/wiki/en-guides-protocols) |
| Run consecutive and overlapping input stages | [Pipeline examples](https://github.com/XS-MLVP/toffee/wiki/en-guides-pipeline-examples) |

## Coverage and regression

| Task | Guide |
| --- | --- |
| Define bins, crosses, and goals | [Functional coverage](https://github.com/XS-MLVP/toffee/wiki/en-guides-coverage) |
| Reuse class-based coverage models | [Coverage classes](https://github.com/XS-MLVP/toffee/wiki/en-guides-coverage-classes) |
| Measure latency and reordering | [Transaction coverage](https://github.com/XS-MLVP/toffee/wiki/en-guides-coverage-transactions) |
| Count temporal events | [Temporal coverage](https://github.com/XS-MLVP/toffee/wiki/en-guides-coverage-patterns) |
| Turn requirements into observable scenarios | [Functional points](https://github.com/XS-MLVP/toffee/wiki/en-guides-functional-points) |
| Connect checks and coverage to an environment | [Verification flow](https://github.com/XS-MLVP/toffee/wiki/en-guides-verification-flow) |
| Run parallel tests and diagnose reports | [Runner](https://github.com/XS-MLVP/toffee/wiki/en-guides-runner) |

## Migration and maintenance

- [Migrate to Toffee 2](https://github.com/XS-MLVP/toffee/wiki/en-guides-toffee-v2-migration) from XReactor or Toffee Legacy.
- [Versions, CI, and releases](https://github.com/XS-MLVP/toffee/wiki/en-guides-versioning-and-releases) describes version selection and publication checks.

For complete programs, use the [example index](https://github.com/XS-MLVP/toffee/wiki/en-examples).
