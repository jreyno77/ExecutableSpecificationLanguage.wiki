# Keyword index

Find a word, symbol or writing goal. Entries link directly to explanations and complete examples. Browser Find (Ctrl+F or Command+F) works on this page even before GitHub indexes the wiki.

This is a usage index, not a list of globally forbidden names. `result` is contextual; `Text`, `Number`, `Boolean`, `List` and `Nothing` are built-in names. `error`, `fails` and `with` also remain usable as names where the grammar expects a name. Backtick quoting permits names that would otherwise collide with reserved syntax.

## Words

| Word or phrase | Purpose | Reference |
| --- | --- | --- |
| `action` | Runtime action or composed action helper | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#reusable-helpers-and-checks) |
| `and` | Boolean conjunction | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Expressions-and-operators#operator-precedence) |
| `as` | Import alias or captured message result | [Import alias](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files#import-aliases) · [Message capture](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Interactions#save-and-confirm) |
| `assert` | A Boolean assertion inside a check body | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#reusable-helpers-and-checks) |
| `Boolean` | Built-in Boolean type | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Types#built-in-types) |
| `build` | Package requirement phase; also a CLI command | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Project-configuration-and-commands#commands) |
| `capability` | Operation inside a concept-like owner | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Capabilities-and-contracts#capability-syntax) |
| `check` | Reusable assertion operation; also a CLI command | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#reusable-helpers-and-checks) |
| `class` | Concept-like class declaration | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Concepts-and-construction) |
| `component` | Concept-like component declaration | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Concepts-and-construction) |
| `concept` | Group a named contract | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Concepts-and-construction) |
| `construction` | Construction inputs | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Concepts-and-construction#describe-a-component) |
| `depends on` | Reference existing concept/type dependencies | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files#import-a-cart) |
| `do` | Invoke a call in a helper/check body | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#reusable-helpers-and-checks) |
| `ensures` | Boolean postcondition | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Capabilities-and-contracts#preconditions-and-postconditions) |
| `error type` | Declare a domain error family | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Domain-errors#declare-an-error-family) |
| `example` | Short actual-to-expected example | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#short-examples) |
| `examples` | Group fixtures, operations and scenarios | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios) |
| `examples for` | Attach subject context inline or from a file | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files#separate-examples) |
| `extend` | Add members to an existing concept-like declaration | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Concepts-and-construction#extend-a-concept) |
| `fails with` | Declared exceptional outcomes | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Domain-errors#declare-an-error-family) |
| `false` | Boolean literal | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Lexical-syntax#literals-and-escapes) |
| `fixture` | Typed reusable example data | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#fixtures) |
| `for` | Subject in examples, or a package requirement phase | [Examples](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files#separate-examples) · [Package phase](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files#packages-and-phases) |
| `from` | Source locator in imports or examples attachments | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files) |
| `function` | Top-level callable contract | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Capabilities-and-contracts) |
| `given` | Scenario preparation step | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#scenario-order-and-roles) |
| `include` | Compose supplied source declarations | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files#include-declarations) |
| `interaction` | Authored communication sequence | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Interactions) |
| `interface` | Concept-like interface declaration | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Concepts-and-construction) |
| `let` | Ordered local helper/check value | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#reusable-helpers-and-checks) |
| `List` | Built-in generic list type | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Types#built-in-types) |
| `local` | Private owner-scoped declaration | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Concepts-and-construction#local-declarations) |
| `message` | An authored sender-to-receiver call | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Interactions#save-and-confirm) |
| `not` | Boolean negation | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Expressions-and-operators#operator-precedence) |
| `Nothing` | Explicitly valueless result | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Capabilities-and-contracts#returns-and-nothing) |
| `Number` | Built-in numeric type | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Types#built-in-types) |
| `observation` | Operation that obtains an actual value | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#a-readable-shopping-scenario) |
| `opaque type` | Type with no exposed record shape | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Types#opaque-types) |
| `or` | Boolean disjunction | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Expressions-and-operators#operator-precedence) |
| `package` | Package alias in requires package | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files#packages-and-phases) |
| `participant` | Named typed endpoint in an interaction | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Interactions#save-and-confirm) |
| `promises` | Human-readable contract obligation | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Capabilities-and-contracts#human-readable-promises) |
| `public` | Expose existing capabilities | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Concepts-and-construction#public-capabilities) |
| `requires` | Boolean precondition | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Capabilities-and-contracts#preconditions-and-postconditions) |
| `requires package` | Configured native requirement | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files#packages-and-phases) |
| `result` | Contextual postcondition result; ordinary name elsewhere | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Capabilities-and-contracts#preconditions-and-postconditions) |
| `return` | Return a value from a test helper body | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#reusable-helpers-and-checks) |
| `returns` | Declare a callable result | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Capabilities-and-contracts#returns-and-nothing) |
| `runtime` | Package requirement phase | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files#packages-and-phases) |
| `satisfies` | Prose expectation that still needs verification | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#prose-needs-verification) |
| `scenario` | Ordered concrete behavior example | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#a-readable-shopping-scenario) |
| `setup` | Runtime state preparation operation | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#a-readable-shopping-scenario) |
| `test` | Package requirement phase; also a CLI command | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Project-configuration-and-commands#commands) |
| `Text` | Built-in text type | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Types#built-in-types) |
| `then` | Scenario expectation | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#scenario-order-and-roles) |
| `true` | Boolean literal | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Lexical-syntax#literals-and-escapes) |
| `type` | Record or transparent alias declaration | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Types) |
| `use` | Select declarations from a source/library | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files#import-a-cart) |
| `when` | Scenario action | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#scenario-order-and-roles) |
| `with` | Part of fails with | [Read](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Domain-errors#declare-an-error-family) |

## Symbols

| Symbol | Purpose | Reference |
| --- | --- | --- |
| `=>` | Actual → expected in a short example | [Expressions and operators](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Expressions-and-operators#symbols-with-other-jobs) |
| `->` | Interaction message direction | [Interactions](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Interactions#save-and-confirm) |
| `?` | Optional type | [Types](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Types#optional-fields) |
| `\|` | Union type | [Types](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Types#tuples-unions-and-literal-types) |
| `<T>` | Generic type parameter/argument | [Types](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Types#aliases-and-generics) |
| `[A, B]` | Tuple type; brackets also enclose list/tuple values | [Types](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Types#tuples-unions-and-literal-types) |
| `:` / `=` | Types, defaults, data and captures | [Expressions and operators](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Expressions-and-operators#symbols-with-other-jobs) |
| `.` / `(...)` | Qualified selection, field access, calls or grouping | [Expressions and operators](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Expressions-and-operators#calls-and-field-access) |
| `+` `-` `*` `/` `%` | Numeric operators | [Expressions and operators](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Expressions-and-operators#operator-precedence) |
| `==` `!=` `<` `<=` `>` `>=` | Comparisons | [Expressions and operators](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Expressions-and-operators#operator-precedence) |
| `//` | Line comment | [Lexical syntax](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Lexical-syntax#comments) |
| Backticks / double quotes | Names / text | [Lexical syntax](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Lexical-syntax#names-and-text) |

## By writing goal

- [Optional field](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Types#optional-fields)
- [Default parameter](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Capabilities-and-contracts#parameters-and-defaults)
- [Expected return value](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#short-examples)
- [No return value](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Capabilities-and-contracts#returns-and-nothing)
- [Public method](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Concepts-and-construction#public-capabilities)
- [Reusable data](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#fixtures)
- [Reusable test operation](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Examples-and-scenarios#reusable-helpers-and-checks)
- [Separate examples file](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files#separate-examples)
- [Dependency or package](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Dependencies-and-files)
- [Exceptional outcome](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Domain-errors)
- [Relationship or sequence diagram](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Interactions)
- [Connected project and export format](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Project-configuration-and-commands)
- [Unknown or mismatched name](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Troubleshooting#missing-public-capability)

[Home](https://github.com/jreyno77/ExecutableSpecificationLanguage/wiki/Home)
