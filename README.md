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

## Validate

```bash
./scripts/validate-skill.sh
```

## Sources

The skill is based on Huawei Developer's official ArkTS pages and the TypeScript-to-ArkTS adaptation rules. Rule names and error codes are preserved; explanations, repair strategies, and cross-language migration guidance are original summaries for AI coding workflows.

