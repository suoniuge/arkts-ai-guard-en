---
name: arkts-ai-guard-en
description: Use this skill when writing, reviewing, translating, or debugging ArkTS or ETS code for HarmonyOS NEXT, especially to prevent ArkTS compile errors, fix ArkTSCheck rule violations, migrate TypeScript or habits from Python, C, C++, or Java into ArkTS, or explain ArkTS syntax differences in English.
---

# ArkTS AI Guard English

## Goal

Use this skill to help an AI produce ArkTS/ETS code that is closer to HarmonyOS expectations and less likely to fail compilation. The focus is practical prevention and repair of ArkTS syntax mistakes, not a general language overview.

## Core Rule

Treat ArkTS as a statically checked, fixed-object-layout, HarmonyOS-oriented TypeScript-derived language. Do not carry over dynamic Python, JavaScript, loose TypeScript, C, C++, or Java habits unless they fit ArkTS rules.

Before producing code, prefer:

- `let` or `const`, never `var`.
- Explicit types for object literals, arrays, function returns, component state, and callback parameters.
- Concrete `class`, `interface`, union, generic, or `Map` types instead of `any`, `unknown`, `Object`, or `object`.
- Fixed object layouts: do not add/delete fields or replace methods at runtime; avoid `delete`, `in`, `obj['field']`, `Symbol()`, and `prototype`.
- No destructuring assignments, destructured parameters, function expressions, generators, `Function.apply/call/bind`, `require`, `export =`, or JSX.
- Put all static `import` statements before any other statement.
- Throw only `Error` instances or subclasses.
- In `.ets`, use ArkUI declarative components, not DOM, React JSX, browser event models, or web-framework lifecycles.

## Workflow

1. Identify the target: `.ets` page/component, logic module, NAPI/C++ bridge, migration code, or compiler-error repair.
2. If the user provides an error code, rule name, or build log, read `references/error-catalog.en.md` and map the error to a fix.
3. If the task translates habits from Python/C/C++/Java, read `references/language-comparison.en.md` before writing code.
4. After drafting code, run the self-review in `references/self-review.en.md`; fix violations before answering.
5. When repairing code, report the ArkTS rule, root cause, fix strategy, and corrected code.

## Common Fix Patterns

Replace dynamic objects with fixed models:

```ts
interface UserProfile {
  id: number;
  name: string;
  nickname?: string;
}

let user: UserProfile = { id: 1, name: 'Ada' };
user.nickname = 'coder';
```

Use `Map` for dynamic keys:

```ts
let scores: Map<string, number> = new Map<string, number>();
scores.set('math', 96);
let mathScore: number | undefined = scores.get('math');
```

Represent nullability explicitly:

```ts
let title: string | null = null;
title = 'Home';
```

Prefer typed arrow functions:

```ts
let formatName: (name: string) => string = (name: string): string => {
  return name.trim();
};
```

Annotate object literals:

```ts
class Point {
  x: number = 0;
  y: number = 0;
}

let point: Point = { x: 1, y: 2 };
```

## ArkUI Generation Rules

When generating ArkUI UI code:

- Use `@Entry` and `@Component` for page entry components, and `struct` for components.
- Use appropriate decorators such as `@State`; initialize state fields.
- Put the UI tree inside `build()` with declarative components such as `Column() { ... }`, `Row() { ... }`, `Text()`, and `Button()`.
- Use arrow callbacks; avoid function expressions and standalone `this`.
- Do not output JSX, HTML, DOM APIs, CSS-file mental models, or React/Vue lifecycles.

## References

- `references/error-catalog.en.md`: compressed ArkTS rule catalog with rule names, error codes, causes, and repair directions.
- `references/language-comparison.en.md`: ArkTS differences from Python, C, C++, and Java for migration-aware coding.
- `references/self-review.en.md`: self-review checklist before and after producing ArkTS.

