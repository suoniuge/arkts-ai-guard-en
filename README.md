# ArkTS AI Guard

A Codex skill that helps AI write and repair ArkTS/ETS code with fewer HarmonyOS compile errors and ArkTSCheck rule violations.

Author/Maintainer: `suoniuge` (independent developer)

## Problem

AI-generated ArkTS often accidentally imports habits from Python, C, C++, Java, JavaScript, or loose TypeScript:

- using `any`, `unknown`, or `var`;
- adding or deleting object fields at runtime;
- using `delete`, `in`, `for...in`, `prototype`, or `Symbol()`;
- generating JSX, DOM, React, or Vue style UI instead of ArkUI;
- omitting types for object literals, arrays, function returns, callbacks, and component state;
- guessing fixes for ArkTS error codes instead of mapping them to official rule names.

This skill turns Huawei's ArkTS adaptation rules into a practical AI guardrail, error catalog, and repair workflow.

## Recommended Models

Recommended usage:

- `GPT-5.5`: best for complex ArkTS/ArkUI page generation, cross-file repair, and migration from Python/C/C++/Java into ArkTS.
- `GPT-5.4`: good for everyday ArkTS code generation, diagnostics, and single-file or small-module fixes.
- `GPT-5.4-mini`: useful for quick syntax checks and simple error-code-to-fix lookup.

Other models can use the skill, but they should be able to:

- understand TypeScript/ArkTS static typing;
- handle code contexts above 1,000 lines;
- follow rule names, error codes, and self-review checklists;
- avoid mixing React/Vue/DOM/Node.js patterns into ArkUI `.ets` pages.

## How To Use

### Explicit Codex Invocation

```text
Use $arkts-ai-guard-en to write a HarmonyOS ArkTS page and self-review it before answering.
```

```text
Use $arkts-ai-guard-en to fix this ArkTS error: 10605005 / arkts-no-var.
```

```text
Use $arkts-ai-guard-en to rewrite this Java/Python/C++ logic into ArkTS without ArkTSCheck violations.
```

### Automatic Triggering

The skill is relevant when the task mentions:

- ArkTS, ETS, HarmonyOS NEXT, native HarmonyOS;
- ArkUI pages, `.ets` components, state management;
- ArkTSCheck, ArkTS error codes, TypeScript-to-ArkTS migration;
- rewriting Python/C/C++/Java code into ArkTS.

### Repairing Compiler Logs

Paste the build log and ask:

```text
Use $arkts-ai-guard-en to map the error code or rule name to the root cause, repair the code, and run the self-review checklist.
```

## Repository Layout

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── error-catalog.en.md
│   ├── language-comparison.en.md
│   └── self-review.en.md
├── docs/
│   ├── skill-design.md
│   └── sources.md
├── examples/
│   └── bad-to-good.ets
└── scripts/
    └── validate-skill.sh
```

## Install Locally

```bash
mkdir -p ~/.codex/skills
cp -R . ~/.codex/skills/arkts-ai-guard-en
```

Restart Codex after installation.

You can also clone from GitHub and install:

```bash
git clone https://github.com/suoniuge/arkts-ai-guard-en.git
cp -R arkts-ai-guard-en ~/.codex/skills/arkts-ai-guard-en
```

## Validate

```bash
./scripts/validate-skill.sh
```

## Sources

The skill is based on Huawei Developer's official ArkTS pages and the TypeScript-to-ArkTS adaptation rules. Rule names and error codes are preserved; explanations, repair strategies, and cross-language migration guidance are original summaries for AI coding workflows.
