# Technical evidence review

Use for repository comparisons and code-backed claims. This is a read-only research procedure.

1. Identify the repository, revision, scope, and question. Inspect the relevant implementation and its callers or tests, alongside the README and release information. Record exact file and line links where possible.
2. For each decision-changing finding, record the triggering scenario, observed code or test evidence, impact, and remaining uncertainty. Separate confirmed defects from questions and recommendations. Do not infer runtime behavior from a description alone.
3. If a focused existing test was actually run, record the command and result. Otherwise mark the conclusion as a static assessment. Avoid changes, live probing, or broad scans during research.
4. Compare candidates against the same criteria. State what would change the recommendation and give the next verification step for material unknowns.

Adapted from the local Agent Workflow Kit's `repository-code-review` formulation for research use.
