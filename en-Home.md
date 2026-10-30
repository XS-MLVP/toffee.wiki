[源文档 / Source](https://github.com/XS-MLVP/toffee/blob/main/docs/en/index.md) · [中文](https://github.com/XS-MLVP/toffee/wiki/zh-Home)

# Toffee user manual

This manual describes Toffee 2, migrated from XReactor. Legacy Toffee remains on
[`master`](https://github.com/XS-MLVP/toffee/tree/master); see the [migration guide](https://github.com/XS-MLVP/toffee/wiki/en-guides-toffee-v2-migration).

A hardware test supplies inputs, waits for results, and checks them against the specification.
Toffee expresses these operations as Python tests and helps organize repeated behavior into reusable components.
Choose the section that matches your current task; each section can be read independently.

| Your goal | Start here | What you will learn |
| --- | --- | --- |
| Follow a first exercise | [Tutorials](https://github.com/XS-MLVP/toffee/wiki/en-getting-started-index) | Test an 8-bit accumulator with assertions, drivers, automatic checking, and coverage |
| Complete a project task | [How-to guides](https://github.com/XS-MLVP/toffee/wiki/en-guides-index) | Connect a DUT, assemble verification components, run regressions, or migrate a project |
| Look up an interface | [Reference](https://github.com/XS-MLVP/toffee/wiki/en-reference-index) | Find APIs, defaults, CLI options, and supported behavior |
| Understand the design | [Explanation](https://github.com/XS-MLVP/toffee/wiki/en-explanation-index) | Understand simulation progress, resource ownership, and what coverage proves |

## Write your first test

Start with [installation](https://github.com/XS-MLVP/toffee/wiki/en-getting-started-installation) and [your first PASS and FAIL](https://github.com/XS-MLVP/toffee/wiki/en-getting-started-first-test).
The first exercises use Python without an RTL simulator. Every lesson identifies its source file,
command, and expected result, introducing concepts as the exercise needs them.

## Common tasks

- [Configure simulation](https://github.com/XS-MLVP/toffee/wiki/en-guides-execution-and-backend): create a backend and release its resources.
- [Drive inputs](https://github.com/XS-MLVP/toffee/wiki/en-guides-drivers) and [capture outputs](https://github.com/XS-MLVP/toffee/wiki/en-guides-monitors): reuse interface timing.
- [Connect a reference model](https://github.com/XS-MLVP/toffee/wiki/en-guides-agents-and-reference-models): advance it at acceptance and compare responses.
- [Run regressions](https://github.com/XS-MLVP/toffee/wiki/en-guides-runner): select tests, use multiple workers, and diagnose collection failures.

See [runnable examples](https://github.com/XS-MLVP/toffee/wiki/en-examples) for complete programs and the [feature map](https://github.com/XS-MLVP/toffee/wiki/en-reference-feature-map) for implementation and regression links.
