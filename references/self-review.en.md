# ArkTS Self-Review Checklist English

Before returning ArkTS/ETS code, run this checklist. If a violation is found, fix the code first and only then answer the user.

## Before Generation

- Identify the file type: `.ets` page/component, ordinary `.ets` module, shared `.ts` logic, or Native/NAPI boundary.
- Identify the HarmonyOS scenario: ArkUI page, service API call, data model, concurrency task, component abstraction, or error repair.
- If package names or HarmonyOS API versions are uncertain, do not invent them; state the assumption and keep the code structurally and syntactically ArkTS-safe.

## Syntax Check

- No `var`, `any`, `unknown`, `delete`, `in`, `for...in`, `with`, `require`, `export =`, or JSX.
- No object/parameter destructuring; no normal function expressions; no `Function.apply/call/bind`.
- No runtime field additions/removals, method replacement, prototype mutation, or `Symbol()` dynamic properties.
- Static `import` statements are at the top.
- `throw` uses `new Error(...)` or an Error subclass.
- `catch` parameters do not use `any` or `unknown` annotations.

## Type Check

- Every object literal has a contextual type.
- Arrays are inferable or explicitly typed.
- Function and callback return types are clear, especially when returning another function call.
- Nullability uses `T | null` or `T | undefined`.
- Dynamic keys use `Map`, not `{ [key: string]: T }` or `obj[key]`.
- Type guards use `instanceof`, `as`, and explicit branches, not `is` predicates.

## ArkUI Check

- Page entries and components use `@Entry`, `@Component`, `struct`, and `build()`.
- State fields have decorators and initial values.
- UI uses ArkUI component chaining, not HTML/JSX/CSS.
- Event handlers use arrow functions and avoid standalone `this`.
- Component props, state, and list data have concrete types.

## Repair Response Check

If the user provides a compiler error, the answer should include:

- Error code or rule name.
- Root cause.
- Fix strategy.
- Corrected ArkTS/ETS code.
- Any unverified system API or version assumptions.

