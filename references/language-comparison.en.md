# ArkTS Compared With Python, C, C++, And Java

Use this when a request asks for ArkTS code using another language's habits, or when the draft code looks like Python, C, C++, Java, JavaScript, or loose TypeScript instead of ArkTS.

## One-Line Model

ArkTS is closest to a statically checked TypeScript-derived language constrained for HarmonyOS and ArkUI. It is not Python, not C/C++, not Java on the JVM, and not unrestricted JavaScript. It supports classes, interfaces, modules, generics, async patterns, and declarative UI, but strongly limits dynamic objects, dynamic types, prototypes, runtime reflection, and loose conversions.

## Python

Similarities:

- Both can express application logic compactly.
- Both provide high-level collections, strings, and async/concurrency-related capabilities.
- Both can encapsulate data and behavior in objects.

Differences:

- Python is dynamically typed at runtime; ArkTS expects types to be clear at compile time.
- Python `dict` can gain keys freely; ArkTS object layouts are fixed, so dynamic keys should use `Map`.
- Python `None` must become explicit `T | null` or `T | undefined`.
- Python monkey patching does not translate to ArkTS.
- Python destructuring is common; ArkTS restricts destructuring assignment and destructured parameters.

AI guardrails:

- Do not translate Python dictionaries into untyped object literals.
- Do not create empty objects and add fields step by step.
- Do not replace explicit type/null checks with Python-style truthiness.

## C

Similarities:

- Both benefit from clear data structures and function boundaries.
- Both discourage arbitrary layout changes, though for different reasons.

Differences:

- C is procedural with manual memory management; ArkTS is managed, typed, object-oriented, and ArkUI-oriented.
- C `struct` is a memory-layout construct; ArkUI `struct` is a component declaration form.
- C pointers, macros, and header files do not exist in ArkTS.
- C often reports errors with return codes; ArkTS exceptions should throw `Error` instances.

AI guardrails:

- Do not generate pointers, addresses, `malloc/free`, macros, or header-file patterns.
- Do not write ArkUI `struct` like a C struct.
- Keep C/C++ interop behind NAPI/native boundaries; expose typed ArkTS APIs.

## C++

Similarities:

- Both have classes, access modifiers, constructors, and typed abstractions.
- Both can model complex domains with types.

Differences:

- C++ templates, operator overloads, RAII, macros, and manual resource ownership do not map directly to ArkTS.
- ArkTS generics are type-level constraints, not C++ template expansion.
- ArkTS is stricter about casts, `instanceof`, and dynamic runtime behavior.

AI guardrails:

- Do not output destructors, references/pointers, template specialization, operator overloads, or macros.
- Avoid C++ multiple-inheritance habits; use interfaces, single inheritance, and composition.
- Express cleanup through framework lifecycle, explicit methods, or Promise flows.

## Java

Similarities:

- Both favor static typing, classes, interfaces, access control, exceptions, and modular organization.
- Java's habit of modeling types before instantiation is useful in ArkTS.

Differences:

- ArkTS syntax comes from TypeScript, not Java; declarations, function types, generics, and imports differ.
- Java reflection, annotations, and thread models do not transfer directly.
- ArkTS UI uses ArkUI declarative components, not Android XML/View or Swing.
- ArkTS does not support interface-extending-class patterns, declaration merging, structural typing, or several constructor-signature patterns.

AI guardrails:

- Do not output Java package declarations, `public class Main`, `new Thread()`, or Java collection APIs.
- Borrow Java's type-modeling discipline, but write ArkTS with `let`, `interface`, `class`, `import`, and ArkUI syntax.
- Use HarmonyOS concurrency options such as TaskPool, Worker, Promise, or async/await instead of Java thread models.

## TypeScript/JavaScript

Similarities:

- ArkTS keeps much of TypeScript's basic syntax and style.
- Classes, interfaces, generics, modules, arrow functions, Promise, and async patterns are familiar.

Differences:

- ArkTS strengthens static checks; many dynamic TypeScript snippets fail in ArkTS.
- ArkTS restricts `any/unknown`, dynamic object layout, structural typing, prototypes, `delete`, `in`, `for...in`, JSX, UMD, and `require`.
- Object literals usually need a contextual type.

AI guardrails:

- "Valid TypeScript" does not mean "valid ArkTS".
- Check `error-catalog.en.md`, then refactor dynamic TS into static ArkTS.

## Migration Order

1. Shape: define `interface` or `class` first.
2. State: use explicit fields, union types, and initialized values.
3. Collections: arrays for fixed sequences, `Map` for dynamic keys.
4. Behavior: use methods or typed arrow functions.
5. UI: use ArkUI `struct`, `build()`, decorators, and declarative components.
6. Concurrency: use HarmonyOS TaskPool, Worker, Promise, or async/await rather than threads, pointers, or monkey patching.

