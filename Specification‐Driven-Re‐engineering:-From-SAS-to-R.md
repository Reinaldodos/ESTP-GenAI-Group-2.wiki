Migrating legacy statistical software should not be reduced to translating code from one programming language into another. Literal translation often reproduces historical technical choices, unnecessary complexity and undocumented assumptions.

An alternative is to introduce an intermediate specification layer between the original implementation and its replacement.

## 1. Reverse engineering

Analyse the existing SAS code to recover its technical and functional specifications: inputs, outputs, processing rules, dependencies and expected behaviour. The legacy code becomes a source of evidence rather than an architectural template.

## 2. Critical review

Challenge the recovered specifications to identify ambiguities, inconsistencies, obsolete constraints and potential improvements. Distinguish observed behaviour from inferred business intentions. Record unresolved questions rather than silently introducing corrections.

## 3. Specification-driven development

Rebuild the system in R from the specifications, using an architecture appropriate to the target language. Large language models can assist with specification extraction, code generation and documentation, provided their outputs are reviewed.

## 4. Behavioural equivalence

Compare the new implementation against a fixed reference version of the legacy system, using representative inputs, intermediate outputs and statistical invariants. Preserve existing behaviour during migration; address methodological improvements through a separate, explicitly validated process.

## The underlying principle

**Preserve the statistical logic, not the historical implementation.**

This approach turns software migration into an opportunity to recover and formalise institutional knowledge, reduce technical debt and create a more transparent, testable and maintainable statistical production system.

The objective is not merely to replace SAS with R, but to make the statistical process independent of the programming language in which it was originally implemented.
