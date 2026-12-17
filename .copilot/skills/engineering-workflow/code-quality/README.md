# Code quality principles

Excellent engineers solve sophisticated problems with simple code. Write code that a junior engineer familiar with the language can understand, safely modify, and verify.

Required behavior, correctness, and safety come first. Optimize the combined cost of understanding, changing, and verifying code. Apply the principles together; do not sacrifice one quality goal merely to conform to a particular technique.

The table below is an index for selecting principles, not their complete definitions.

The linked documents define concrete judgment criteria, trade-offs, exceptions and examples.

Read the individual principles relevant to the code, decisions and plausible effects being created, changed or evaluated.

Do not limit reference selection to defects already discovered. Use the index to identify principles that could reveal overlooked risks.

The summaries and general engineering knowledge do not replace applicable criteria.

No fixed reading sequence, exhaustive reading or per-principle reporting is required.

| Principle | Decision guide |
| --- | --- |
| [Correctness](correctness.md) | Preserve required behavior, data semantics, invariants, evaluation order, and safety. |
| [Simplicity](simplicity.md) | Choose the simplest sufficient representation of intent; remove unnecessary complexity. |
| [Self-descriptiveness](self-descriptiveness.md) | Make names, types, conditions, and structure reveal meaning without decoding implementation details. |
| [Semantic grouping](semantic-grouping.md) | Group related operations into meaningful, visually distinct units. |
| [Locality](locality.md) | Keep related code and declarations close; minimize scope and unnecessary navigation. |
| [Responsibility](responsibility.md) | Give each unit a coherent responsibility and put behavior with its natural owner. |
| [Abstraction](abstraction.md) | Extract or generalize only when the benefit exceeds the added indirection. |
| [Predictability](predictability.md) | Make interfaces, data flow, side effects, and error behavior unsurprising. |
| [Minimal state](minimal-state.md) | Avoid redundant mutable state; derive values where practical. |
| [Maintainability](maintainability.md) | Respect project conventions, localize changes, and make behavior verifiable. |

Examples illustrate judgment, not mandatory syntax, formatting, or decomposition. A principle may justify keeping code as it is. Judge the actual design or diff, not a claimed list of applied principles. Adapt them to the language, contracts, and codebase. Do not enforce arbitrary limits on lines, function or file size, name length, comment counts, or abstraction depth. Do not turn these principles into a mandatory checklist, additional review gate, or permission grant. Keep adequate code unchanged.
