# Test quality principles

A good test provides credible, maintainable evidence about a meaningful contract. The eight properties below are DANDORI's synthesis of public testing research and engineering practice, not a mandated sequence or a claim that a source proposed this exact taxonomy.

| Principle | Desired quality |
| --- | --- |
| Validity | Expected behavior comes from a justified contract, requirement, invariant or independent oracle, not the implementation under test alone. |
| Fault detection | Detects credible regressions and important failure modes; each case adds distinct value rather than inflating counts. |
| Resilience | Behavior-preserving changes do not unnecessarily break tests; internal details matter only when part of the contract. |
| Precision | A failure makes the violated behavior and relevant cause understandable. |
| Repeatability | Equivalent controlled conditions produce stable results; nondeterministic behavior is evaluated with appropriate reproducible properties or statistical evidence. |
| Readability | The guaranteed behavior, setup and expectation are easy to understand; expectations do not duplicate opaque production logic. |
| Representativeness | Tests faithfully exercise meaningful contracts, relevant boundaries and failure behavior; fakes or mocks do not hide the risk being tested. |
| Cost-effectiveness | Confidence and defect detection justify creation, execution and maintenance costs, without unnecessary infrastructure or production abstractions. |

A suite should address material risks rather than maximize test count or coverage. Existing checks may be sufficient; a diagnostic experiment need not become a permanent regression test. For a defect, evidence that a regression check distinguishes broken and corrected behavior strengthens confidence when practical. Performance evidence requires comparable conditions, correct outputs, actual work and attention to noise. Static evidence can support a defect independently of execution.

A passing check with weakened assertions, fixtures, baselines or validation rules is not sufficient evidence. Legitimate verification-criteria changes need justification against requirements and independent evaluation where required. Required checks remain mandatory; disclose material untested risk and unavailable checks instead of claiming success.

Test level, methods, tools and case selection are delegated decisions subject to project rules and permissions. See [sources](../REFERENCES.md).
