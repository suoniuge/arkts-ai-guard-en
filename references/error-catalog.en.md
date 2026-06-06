# ArkTS Error Catalog English

Use this catalog to map ArkTS/ETS compiler diagnostics, rule names, or symptoms to root causes and repair actions. Rule identifiers and error codes are from Huawei's TypeScript-to-ArkTS adaptation rules; the explanations below are condensed guidance for this skill.

## Repair Order

1. Locate the error code or rule name, for example `10605005` or `arkts-no-var`.
2. If no code is available, classify the symptom: object/type, function/class, module, operator, runtime feature, or ArkUI style.
3. Prefer repairs that make the code more static, explicit, and class/interface based.
4. Re-scan the whole file after the fix because one ArkTS repair can expose another rule violation.

## Objects, Types, And Static Layout

| Rule | Level | Code | Common Cause | Repair |
|---|---:|---:|---|---|
| `arkts-identifiers-as-prop-names` | error | 10605001 | Numeric, string, or dynamic property names on object models. | Use legal field identifiers; use `Map<K,V>` for dynamic keys; use array indexes for arrays. |
| `arkts-no-symbol` | error | 10605002 | Using `Symbol()` to create dynamic properties. | Avoid symbol properties except supported iterator patterns. |
| `arkts-unique-names` | error | 10605004 | Type, namespace, variable, or function names collide. | Keep type names and value names distinct; avoid TS declaration-merging habits. |
| `arkts-no-var` | error | 10605005 | `var` declaration. | Use block-scoped `let` or immutable `const`. |
| `arkts-no-any-unknown` | error | 10605008 | `any` or `unknown` used as an escape hatch. | Design `interface`, `class`, union, generic, `Record`, or `Map` types. |
| `arkts-no-untyped-obj-literals` | error | 10605038 | Object literal has no contextual type. | Declare `interface`/`class` first, then write `let item: Item = { ... }`. |
| `arkts-no-noninferrable-arr-literals` | error | 10605043 | Array element types are mixed or cannot be inferred. | Write `Array<T>` / `T[]`; use a class or union for heterogeneous data. |
| `arkts-no-definite-assignment` | warning | 10605134 | Definite assignment assertion such as `let v!: T`. | Initialize at declaration, or use `T | null` and check before use. |
| `arkts-strict-typing-required` | error | 10605146 | `@ts-ignore` or `@ts-nocheck` attempts to silence typing. | Remove the ignore comment and fix the real type issue. |
| `arkts-no-props-by-index` | error | 10605029 | Dynamic field access like `obj['field']`. | Use `obj.field`; use `Map` if keys must be dynamic. |
| `arkts-no-delete` | error | 10605059 | `delete obj.field`. | Keep the field and set `undefined`/`null`, use optional fields, state enums, or `Map.delete()`. |

## Functions, Classes, And OOP

| Rule | Level | Code | Common Cause | Repair |
|---|---:|---:|---|---|
| `arkts-no-func-expressions` | error | 10605046 | `let f = function (...) {}`. | Use a typed arrow function. |
| `arkts-no-implicit-return-types` | error | 10605090 | Return type depends on a function call without explicit return typing. | Add return types to functions, methods, and callbacks. |
| `arkts-no-destruct-params` | error | 10605091 | Destructured function parameters. | Pass a typed object and access fields inside the function. |
| `arkts-no-nested-funcs` | error | 10605092 | Normal function declarations inside functions. | Move the function outward or use a local arrow function. |
| `arkts-no-standalone-this` | error | 10605093 | `this` in a plain function or static method. | Use `this` only in instance methods; use class names or explicit parameters otherwise. |
| `arkts-no-generators` | error | 10605094 | `function*` or `yield`. | Use arrays, iterator classes, `async/await`, or explicit state machines. |
| `arkts-no-func-props` | error | 10605139 | Attaching properties to a function object. | Define a class and store behavior/state in fields and methods. |
| `arkts-no-func-apply-call` | error | 10605152 | `Function.apply` or `Function.call`. | Call directly; use class instance methods if context is required. |
| `arkts-no-func-bind` | warning | 10605140 | `Function.bind`. | Use arrow functions or explicit closure parameters. |
| `arkts-no-private-identifiers` | error | 10605003 | `#privateField`. | Use `private fieldName: T`. |
| `arkts-no-multiple-static-blocks` | error | 10605016 | More than one `static {}` block in a class. | Merge them. |
| `arkts-no-ctor-prop-decls` | error | 10605025 | Declaring fields in constructor parameters. | Declare fields in class scope and assign inside the constructor. |
| `arkts-no-class-literals` | error | 10605050 | Class expressions. | Use named class declarations. |
| `arkts-implements-only-iface` | error | 10605051 | `implements` targets a class. | `implements` only interfaces; use `extends` for classes. |
| `arkts-no-method-reassignment` | error | 10605052 | Replacing object methods at runtime. | Use inheritance, polymorphism, strategy classes, or function parameters. |
| `arkts-no-classes-as-obj` | warning | 10605149 | Treating a class declaration as a runtime object. | Pass an instance, factory function, or type parameter explicitly. |
| `arkts-no-call-signatures` | error | 10605014 | Call signatures in object types. | Use class methods or arrow function types. |
| `arkts-no-ctor-signatures-type` | error | 10605015 | Constructor signatures in object types. | Use concrete classes or factories. |
| `arkts-no-ctor-signatures-funcs` | error | 10605106 | Constructor function types. | Use classes, factory functions, or lambda types. |
| `arkts-no-prototype-assignment` | error | 10605136 | Assigning to `prototype`. | Declare methods directly in the class. |

## Type System, Guards, And Generics

| Rule | Level | Code | Common Cause | Repair |
|---|---:|---:|---|---|
| `arkts-no-indexed-signatures` | error | 10605017 | Index signatures like `[key: string]: T`. | Use `Map<string,T>`, arrays, or explicit fields. |
| `arkts-no-obj-literals-as-types` | error | 10605040 | Type declarations like `{ a: number }`. | Use `interface` or `class`. |
| `arkts-no-inferred-generic-params` | error | 10605034 | Generic type argument inferred only from return type. | Write explicit type arguments such as `foo<string>()`. |
| `arkts-no-intersection-types` | error | 10605019 | `A & B`. | Use interface inheritance or composition. |
| `arkts-no-typing-with-this` | error | 10605021 | `this` type. | Use the concrete class or interface name. |
| `arkts-no-conditional-types` | error | 10605022 | Conditional types or `infer`. | Use explicit type hierarchies, overload design, or generic constraints. |
| `arkts-no-aliases-by-index` | error | 10605028 | Indexed access types such as `T['x']`. | Extract a named type. |
| `arkts-no-structural-typing` | error | 10605030 | Depending on shape-based compatibility. | Use nominal thinking: interface implementation, inheritance, or explicit conversion. |
| `arkts-no-mapped-types` | error | 10605083 | Mapped types. | Handwrite the interface or use limited supported utility types. |
| `arkts-no-is` | error | 10605096 | TypeScript `x is T` predicate. | Use `instanceof` and `as` together. |
| `arkts-no-utility-types` | error | 10605138 | Unsupported TypeScript utility types. | Use only supported `Partial`, `Required`, `Readonly`, `Record`, or write the type manually. |
| `arkts-no-as-const` | error | 10605142 | `as const` or literal-type habits. | Use enum, readonly fields, constant objects, or explicit types. |
| `arkts-as-casts` | error | 10605053 | `<T>x` casts or unsafe casts. | Use only `x as T`; validate reference casts; use `new` for primitive wrapper conversions. |
| `arkts-no-types-in-catch` | error | 10605079 | `catch (e: unknown)` or `catch (e: any)`. | Omit the catch parameter type and narrow safely inside. |

## Statements, Operators, And Runtime Features

| Rule | Level | Code | Common Cause | Repair |
|---|---:|---:|---|---|
| `arkts-no-destruct-assignment` | error | 10605069 | Object or array destructuring assignment. | Use temporary variables and dot access. |
| `arkts-no-destruct-decls` | error | 10605074 | Destructured variable declarations. | Declare the object first, then assign fields one by one. |
| `arkts-no-for-in` | error | 10605080 | `for ... in` over object properties. | Use `for`/`for...of` for arrays; use `Map` for key-value collections. |
| `arkts-no-with` | error | 10605084 | `with`. | Write the object name or local variable explicitly. |
| `arkts-limited-throw` | error | 10605087 | Throwing a string, number, or plain object. | `throw new Error(message)` or define an Error subclass. |
| `arkts-no-comma-outside-loops` | error | 10605071 | Comma operator in ordinary expressions. | Split into statements; use comma only in `for` control sections. |
| `arkts-no-polymorphic-unops` | error | 10605055 | Unary `+`, `-`, `~` on non-numeric values. | Convert to `number` explicitly first. |
| `arkts-no-type-query` | error | 10605060 | `typeof` as a type query. | Use `typeof` only in expressions; write explicit type declarations. |
| `arkts-instanceof-ref-types` | error | 10605065 | `instanceof` on primitive values. | Left operand must be a reference instance; use `typeof` expression checks for primitives. |
| `arkts-no-in` | error | 10605066 | `in` property checks. | Design types so fields are known; use `instanceof` for polymorphism. |
| `arkts-no-spread` | error | 10605099 | Spreading ordinary objects. | Spread only arrays, Array subclasses, and TypedArray in supported contexts; assign object fields manually. |

## Modules, Namespaces, Interfaces, Enums, And Standard Library

| Rule | Level | Code | Common Cause | Repair |
|---|---:|---:|---|---|
| `arkts-no-require` | error | 10605121 | `require()` or import assignment. | Use standard `import`. |
| `arkts-no-export-assignment` | error | 10605126 | `export = ...`. | Use named or default exports. |
| `arkts-no-ambient-decls` | error | 10605128 | Ambient module declarations. | Use ArkTS/JS interop or real modules. |
| `arkts-no-module-wildcards` | error | 10605129 | Wildcards in module names. | Use concrete module paths. |
| `arkts-no-umd` | error | 10605130 | UMD definitions. | Use ES modules. |
| `arkts-no-import-assertions` | error | 10605143 | Import assertions. | Use normal imports. |
| `arkts-no-ts-deps` | error | 10605147 | `.ts/.js` importing `.ets`. | Let `.ets` import `.ets/.ts/.js`; keep shared logic in `.ts` and UI in `.ets`. |
| `arkts-no-misplaced-imports` | error | 10605150 | Statements before static imports. | Move static imports to the top. |
| `arkts-no-ns-as-obj` | error | 10605114 | Treating namespace as a runtime object. | Use modules or classes. |
| `arkts-no-ns-statements` | error | 10605116 | Non-declaration statements inside a namespace. | Move executable statements into functions or module-level logic. |
| `arkts-no-ctor-signatures-iface` | error | 10605027 | Constructor signatures in interfaces. | Use methods, factories, or classes. |
| `arkts-no-extend-same-prop` | error | 106050102 | Interface inherits conflicting same-name methods. | Split interfaces or unify signatures. |
| `arkts-extends-only-class` | error | 10605104 | Interface extends a class. | Interfaces extend interfaces; classes extend classes. |
| `arkts-no-enum-mixed-types` | error | 10605111 | Enum members use mixed or runtime-computed initializers. | Use same-type compile-time constants. |
| `arkts-no-enum-merging` | error | 10605113 | Enum declaration merging. | Merge into one enum block. |
| `arkts-no-decl-merging` | error | 10605103 | Class or interface declaration merging. | Keep one definition; use inheritance or composition. |
| `arkts-no-globalthis` | warning | 10605137 | `globalThis` or mutable global state. | Use module variables, singleton classes, or dependency injection. |
| `arkts-no-new-target` | error | 10605132 | `new.target`. | Use explicit constructor parameters or factories. |
| `arkts-limited-stdlib` | error | 10605144 | JS/TS standard library APIs tied to dynamic behavior, such as `eval`, prototype reflection, or parts of `Proxy/Reflect`. | Use statically analyzable classes, functions, and collection APIs. |
| `arkts-limited-esobj` | warning | 10605151 | Overusing cross JS/TS dynamic `ESObject` in `.ets`. | Convert to concrete ArkTS types quickly and keep scope narrow. |
| `arkts-no-jsx` | error | 10605054 | JSX or React-style UI. | Use ArkUI declarative component syntax. |

## High-Frequency AI Mistakes

- Python-like dictionaries that keep gaining fields: use `interface/class` or `Map`.
- C/C++ pointers, macros, or manual memory management in ArkTS: keep those behind NAPI/C++ boundaries; use references and classes in ArkTS.
- Over-Java-style boilerplate: Java-like classes are acceptable, but types and ArkUI state must be explicit and idiomatic.
- JavaScript dynamic prototype, `this` binding, `delete`, `in`, or `for...in`: replace with the static object model.
- React/Vue JSX, DOM, or lifecycle output: replace with ArkUI `struct` + `build()` + decorators.

