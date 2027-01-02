<!-- markdownlint-disable MD013 -->

# Reader Profile: Terraform Writing Style

## Metadata

- **Status:** Active
- **Owner:** Repository Maintainers
- **Last Updated:** 2027-01-02
- **Scope:** Expected reader contribution for Terraform Writing Style work in `.tf`, `.tfvars`, `.tftest.hcl`, `.tf.json`, `.tftpl` and `.tfbackend` files, including assigned supporting operations.

## Profile Scope

- **Rubric:** [Reader Capability Rubric for Technical Style Guides](reader-skill-rating-scale.md), Version 1.0.20270102.0. The canonical PSStyleGuide file is `docs/reader-skill-rating-scale.md`, SHA-256 `9A0970EDC140E652CCDFBA5CDCCD32437B032346A52427F44D06B9D7E4C379DF`.
- **Guide sources:** [STYLE_GUIDE.md](../STYLE_GUIDE.md), version 2.9.20261130.0; commit `48bcb8166d9e451fb03c06c6e763a23aa0e77d3e`, tree `79ccb6b5d226979f13d0f07052644c8beee7d603`.
- **Incorporated external sources:** [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html), incorporated under **Keywords**; [HashiCorp `terraform validate`](https://developer.hashicorp.com/terraform/cli/commands/validate), supplied as a lookup summary; and the [TFLint Ruleset Registry](https://github.com/terraform-linters), directed for provider-plugin versions. For a major upgrade, locate and review the applicable official guide. The profile rates the review task. The pinned guide supplies no specific edition or additional implementation duty. Provider recovery references are identified in the relevant skills.
- **Reader audience:** Human authors of Terraform code. The guide also applies to AI assistants. It establishes no separate guide-contributor audience. See `STYLE_GUIDE.md`, Quick Reference Checklist and Code Authoring Guidelines (Quick Reference).
- **Audience interpretations considered:** Minimal baseline only.
- **Applicability conditions:** A means guide-wide Terraform work; M means reusable-module work; R means root configurations or deployments; T means Terraform test files; P means production use; C means completing a Terraform change. A task may also have a narrower condition stated on its skill.
- **Shared baseline:** Minimal baseline: read the guide, open and edit covered files, run a supplied command and view its output, and follow an explicit reference. No whole-audience Terraform, HCL, Git, cloud, shell, testing, recovery or CI prerequisite is assumed.
- **Permitted lookups:** Guide sources and available materials, visible assigned check output, and official public documentation (including built-in help) for named languages, formats and tools. Under rubric §5, these are default lookups where sources are silent; explicit restrictions govern their scope. Named organization and project records are inputs where specified; their contents are not supplied by this guide.
- **Lookups not permitted:** None stated generally. The guide imposes specific handling restrictions for state, recovery, credential and output material.
- **Mandatory methods and workflow constraints:** Follow the local format, validate, pre-commit, fix-review, commit and push sequence. Apply the separate completion and adopting-project CI checks, and the specialized workflows cited under each skill.

## Skills

- **Skill fields:** Each skill heading gives its name and applicability. Its outcome and Home line give the rating and grouping basis. Bold task IDs determine the rating; every Insufficient evidence row is an evidence gap.
- **Citation keys:** `G` means `STYLE_GUIDE.md`. L counts from document start, H from the named heading and B from the named bold subheading or step. Quick Reference headings: QA Code Authoring Guidelines, QC Continuous Validation, QD Cross-Stack Data Sharing, QF Formatting and Style, QK Security, QM Module Design, QN Naming Conventions, QO File Organization, QP Provider Management, QR Resource Configuration, QS State Management, QT Testing, QV Variable and Output Design, QW Documentation, QX Refactoring. The Home citation applies unless a row specifies a different source.

Each skill below has the stated condition and home unit. Multiple tasks within a home remain separate independently assessable results. Additional relationships are identified where applicable.

Unless explicitly marked otherwise:

- Every task is **Guide-based**, with its cited guide requirement supplying the assignment and substantive criteria.
- A numeric entry is a level. **IE** means **Insufficient evidence, ceiling None established**. The unsettled matters prevent a supported narrower ceiling.
- **Bold task IDs** are the determining tasks for the skill.
- Every IE member is an evidence gap. A skill with no IE entry and no identified unresolved influence has no evidence gap.
- The RFC departure obligation is assessed separately under the Keywords home. The ordinary recommended practices retain their own content criteria.
- Narrower restatements and checklist repetitions are included in the corresponding complete requirement wherever its boundaries are established.

## Applicability, authoring and versions

### Applicability and Precedence — A

**Outcome: Insufficient evidence.** Home `G`, Applicability and Precedence, L14–20. The same unit assigns scope selection and the preservation of applicable outside requirements.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| AP1 Apply the guide's tags, explicit conditions and adopted surfaces | Level 2 | Guide-based | Classify the work against the supplied scope rules. L16–18 |
| **AP2** Preserve compliance with applicable repository-wide requirements | Insufficient evidence; ceiling None established | Guide-based | Their content, extent and acceptance criteria are unknown. L19–20 |

### Keywords and departures from recommendations — A, when departing from a recommended or discouraged practice

**Outcome: Level 4.** Home `G`, Keywords, L22–24, incorporating RFC 2119 §§3–4.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **KW1** Make a situation-specific departure only after understanding and carefully weighing its implications | Level 4 | Guide-based | Decide whether the circumstances and consequences justify departing from the recommendation. Neither incorporated section supplies a deciding threshold. |

The RFC evidence supports this trade-off. It does not establish that every undefined adjective in the guide is delegated.

### Code Authoring Guidelines — A

**Outcome: Insufficient evidence.** Home QA, L184–195.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **AU3** Default to minimal code | Insufficient evidence; ceiling None established | Guide-based | The guide supplies no criterion for minimality. L191 |
| **AU4** Default to reproducible code | Insufficient evidence; ceiling None established | Guide-based | The required reproduction conditions and equivalence standard are unknown. L191 |
| **AU5** Default to well-documented code | Insufficient evidence; ceiling None established | Guide-based | No complete standard for this additional general quality is established. L191 |
| AU7 Avoid assuming a default provider and use provider-independent examples when unspecified | Level 3 | Guide-based | Construct an example without an assumed provider. L193 |
| AU8 Document that provider selection remains necessary | Level 3 | Guide-based | Compose the specified notice. L193 |

The code-secret, sensitive marking, description and state-commit provisions are covered by their more complete requirements below.

### Terraform Version Requirements — A, adopting version-dependent features

**Outcome: Level 2.** Home `G`, Terraform Version Requirements, L199–218.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **VE1** Verify feature availability for older Terraform versions and respect the stated minimum versions | Level 2 | Guide-based | Identify the feature and compare the supported Terraform version with the supplied requirements. |

Illustrative example versions do not establish a universal Terraform 1.10 minimum.

### Version Upgrade Requirements — Terraform upgrades

**Outcome: Insufficient evidence.** Home `G`, Version Upgrade Requirements, L222–229. Backup responsibilities incorporate the separate manual procedure when its trigger applies.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **VU1** Test upgrades in a non-production environment first | Insufficient evidence; ceiling None established | Guide-based | Required test coverage and successful-upgrade criteria are unknown. L226 |
| VU2 Back up state before an upgrade | Level 3 | Guide-based | Arrange a recovery copy before changing versions. Major upgrades additionally invoke the specified manual procedure. L227 |
| **VU3** Update and commit the lock file after Terraform version changes | Insufficient evidence; ceiling None established | Guide-based | Terraform version changes require an update and commit. The guide does not specify what update meets this duty on a Terraform-only upgrade. L228 and `G`, Lock File Management, “When to regenerate,” B1–3 |

### Official upgrade-guide review — Major Terraform upgrades

**Outcome: Level 2.** Home `G`, Version Upgrade Requirements, L222–229.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **VU4** Review the applicable official upgrade guide | Level 2 | Guide-based | Locate the correct guide for the upgrade and review it. No separate implementation or report is assigned by this statement. |

## Formatting and style

### terraform fmt Compliance — A

**Outcome: Level 1.** Home G, terraform fmt Compliance, L235–249 and QF. This result applies to all covered Terraform code.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **C1** Make Terraform code pass the recursive formatting check without modifications | Level 1 | CI-only. Assignment: G, terraform fmt Compliance, L235–249; Workflow, L4346–4355; Done, Code Quality, L4403–4409. Criterion: the formatter reports no changes; its full rules are not supplied. | Verify `terraform fmt -check -recursive` passes. Use `terraform fmt -recursive` when formatting is needed. |

### Indentation Rules — A

**Outcome: Level 2.** Home `G`, Indentation Rules, H1–6, supported by QF.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **F1** Use two-space indentation | Level 2 | Guide-based | Recognize indentation levels and apply the width. H3 |
| **F3** Maintain nested indentation | Level 2 | Guide-based | Identify nested block boundaries and apply the given indentation unit. H5 |

The guide explicitly credits `terraform fmt` for equals-sign alignment. It does not establish full automation of every formatting requirement across every covered file type.

### File Encoding — A

**Outcome: Level 2.** Home `G`, File Encoding, H1–3, QF.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **F4** Save covered files as UTF-8 without BOM | Level 2 | Guide-based | Supply or retrieve the fixed encoding operation. The guide specifies the resulting encoding. |

### File Endings — A

**Outcome: Level 1.** Home `G`, File Endings, H1–3, QF.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **F5** End each file with exactly one newline and no trailing blank lines | Level 1 | Guide-based | Perform the fixed terminal-character edit on all covered files. |

### Line Length — A

**Outcome: Insufficient evidence.** Home `G`, Line Length, H1–7, QF.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **F6** Respect the 120-character recommendation with the stated string, URL and expression exceptions | Insufficient evidence; ceiling None established | Guide-based | Reasonable splitting and readability loss are undefined. The quick reference also lacks the detailed expression exception. |

### Blank Lines — A

**Outcome: Insufficient evidence.** Home `G`, Blank Lines, H1–9, QF.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **F8** Separate logical sections | Insufficient evidence; ceiling None established | Guide-based | Logical section boundaries are undefined. H5–7 |
| F9 Separate resource blocks | Level 2 | Guide-based | Recognize adjacent resource blocks and insert separation. H8 |
| **F10** Separate related argument groups | Insufficient evidence; ceiling None established | Guide-based | The grouping relationship is unspecified. H9 |

### Comment Style — A

**Outcome: Insufficient evidence.** Home `G`, Comment Style, H1–7 and “Multi-line comments,” B1–3. Supporting restatements occur in QF and `G`, Single-Line Comments and Block Comments, H1–3 each.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| F11 Use the prescribed single-line and multi-line comment delimiters | Level 2 | Guide-based | Classify the comment form and apply its delimiter. |
| F12 Place comments on their own line above the described code | Level 2 | Guide-based | Locate the code to which each comment refers. |
| **F13** Restrict block comments to sparing use and explanations inadequately served by a single-line comment | Insufficient evidence; ceiling None established | Guide-based | Neither sufficiency nor sparing use receives an acceptance standard. |

The formatter pass and mandatory change workflow are assessed together later.

## Naming conventions

### Resource Naming — A

**Outcome: Insufficient evidence.** Home `G`, Resource Naming, L340–357.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| N1 Use `snake_case` resource names | Level 2 | Guide-based | Identify resource name elements and apply the fixed convention. |
| **N2** Give resources descriptive, purpose-indicating names | IE | Guide-based | The primary, same-type and associated-resource patterns and rejected examples inform the same outcome. They leave descriptive alternatives and overlapping cases unsettled. |

### Variable Naming — A

**Outcome: Insufficient evidence.** Home `G`, Variable Naming, L359–369.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| N4 Use `snake_case` variable names | Level 2 | Guide-based | Identify variable identifiers and apply the convention. |
| **N5** Use descriptive variable names | IE | Guide-based | The noun, plural, map and reference table guides the same name. Some categories overlap, and acceptable descriptive alternatives are unspecified. N12 covers the separately stated Boolean convention. |

### Output Naming — A

**Outcome: Insufficient evidence.** Home `G`, Output Naming, H1–11, QN.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| N6 Use `snake_case` for outputs | Level 2 | Guide-based | Recognize output identifiers. |
| **N7** Match exposed attribute naming patterns | Insufficient evidence; ceiling None established | Guide-based | The table supplies specific ID, ARN, name, endpoint and collection forms. The governing pattern for other exposed attributes and overlapping categories is unknown. QN makes matching mandatory, while the detailed prose recommends it. |

### Module Naming — M

**Outcome: Level 2.** Home `G`, Module Naming, H1–12, QN.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **N8** Use hyphen-separated lowercase words for module directories | Level 2 | Guide-based | Identify module directories and word boundaries, then apply the form demonstrated by the compliant and non-compliant examples. |

### Data Source Naming — A

**Outcome: Insufficient evidence.** Home `G`, Data Source Naming, H1–3, “Multiple data sources,” B1–12, QN.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **N9** Prefix multiple data sources with their purpose | Insufficient evidence; ceiling None established | Guide-based | The detailed rule limits multiplicity to the same type. QN leaves that qualification unstated. The examples do not settle a complete purpose-prefix convention. |

### Local Value Naming — A

**Outcome: Insufficient evidence.** Home `G`, Local Value Naming, H1–3, QN.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| N10 Use `snake_case` for local names | Level 2 | Guide-based | Recognize local identifiers and apply the fixed convention. |
| **N11** Choose descriptive local names | Insufficient evidence; ceiling None established | Guide-based | No acceptance standard for descriptiveness. |

### Boolean Naming Patterns — A

**Outcome: Level 2.** Home `G`, Boolean Naming Patterns, H1–9, QN and `G`, Variable Naming, H5–11.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **N12** Use `enable_`, `is_` or `has_` according to boolean meaning | Level 2 | Guide-based | Distinguish feature flags, state checks and presence checks in variables and locals. |

### Globally Unique Resource Names — A, resources requiring global uniqueness

**Outcome: Level 3.** Homes QN and `G`, Globally Unique Resource Names → Recommended Patterns, H1–7. The pattern supplies the method for the checklist result.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **N13** Incorporate a stable random suffix or organization prefix in globally unique names | Level 3 | Guide-based | Identify the relevant resource and construct a conforming name. The random mechanism has a worked pattern, while the actual name remains open. |

## File and directory organization

### File Organization — A

**Outcome: Level 2.** Home QO, L58–63. These requirements share the checklist home because no more specific guide unit defines their entire guide-wide result.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **O1** Provide `versions.tf` in every Terraform directory | Level 2 | Guide-based | Identify Terraform directories and ensure the specified file exists. |
| **O2** Place input declarations in `variables.tf` | Level 2 | Guide-based | Locate input declarations and use the stated destination. |
| **O3** Place output declarations in `outputs.tf` | Level 2 | Guide-based | Locate outputs and use the stated destination. |

### Provider Configuration File — R

**Outcome: Level 3.** Home `G`, Provider Configuration File, H1–5, QO.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **O5** Configure the root providers in that file | Level 3 | Guide-based | Assemble provider configurations from actual deployment requirements. |

### Variable File Naming Conventions — adopting `.tfvars`

**Outcome: Level 2.** Home `G`, Variable File Naming Conventions, H1–7.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **O6** Select the automatic-default, environment-specific or automatic-environment filename pattern | Level 2 | Guide-based | Identify the loading purpose and substitute the applicable environment into the supplied form. |

### Variable File Content Guidelines — adopting `.tfvars`

**Outcome: Insufficient evidence.** Home `G`, Content Guidelines, H1–16.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| O7 Restrict variable-file content to environment, deployment and non-sensitive override values | Level 2 | Guide-based | Classify supplied values against the stated categories. |
| O8 Exclude secrets, passwords, hardcoded credentials and tokens | Level 2 | Guide-based | Recognize the prohibited categories and prevent their inclusion. Also `G`, “Done” → Security, H1–5 |
| **O9** Exclude any other value unsuitable for version control | Insufficient evidence; ceiling None established | Guide-based | The additional suitability standard is unknown. |

### Variable File Version Control Guidelines — adopting `.tfvars`

**Outcome: Level 3.** Home `G`, Version Control Guidelines, H1–12.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **O11** Supply templates in place of sensitive committed files | Level 3 | Guide-based | Construct a template without the actual sensitive values. |

### Terraform Cloud Variable Precedence — Terraform Cloud or Enterprise adoption

**Outcome: Level 3.** Home `G`, Terraform Cloud Variable Precedence, H1–17.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **O13** Document the organization's actual variable-management approach in Scope Exceptions | Level 3 | Guide-based | Determine the approach in use and compose its description. The stated precedence information supports this work. |

The loading-order lists themselves do not assign separate reports or calculations.

### Module Directory Structure — M

**Outcome: Level 2.** Home `G`, Module Directory Structure, L683–703; QO. The `versions.tf`, README, examples and tests obligations are covered in File Organization, Module README Requirements, Module Examples and Module Tests.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **MD4a** Supply `variables.tf` even when no variables are declared | Level 2 | Guide-based | Identify a reusable module and its required file. |
| **MD4b** Supply `outputs.tf` even when no outputs are declared | Level 2 | Guide-based | Identify a reusable module and its required file. |

### Module Examples — M

**Outcome: Insufficient evidence.** Home `G`, Module Examples, H1–7, QO and `G`, Module Directory Structure, H1–20.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| O14 Provide an `examples/` directory containing working examples | Level 3 | Guide-based | Construct examples and place them in the specified directory. |
| O15 Make each supplied example complete and runnable | Level 3 | Guide-based | Construct a self-contained runnable configuration. |
| **O16** Demonstrate common use cases | Insufficient evidence; ceiling None established | Guide-based | The guide does not establish which use cases count as common. |
| O17 Include an explanatory README with each example | Level 3 | Guide-based | Write an explanation of the example. |

### Template Files — adopting Terraform template files

**Outcome: Level 3.** Home `G`, Template Files (.tftpl), H1–7, QO.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **O23** Document template variables in comments at the top | Level 3 | Guide-based | Identify the variables and compose documentation for them. |

## Variable and output design

### Variable Documentation Requirements — A

**Outcome: Insufficient evidence.** Home `G`, Variable Documentation Requirements, H1–9, QV, QA and `G`, “Done” → Documentation, H1–6.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| V1 Supply a description for every variable | Level 3 | Guide-based | Compose the description for the actual variable. |
| V2 Explain the variable's purpose | Level 3 | Guide-based | State what it is for. |
| V3 Explain valid values or constraints | Level 3 | Guide-based | Describe the governing values or constraints. |
| **V4** Explain special considerations | Insufficient evidence; ceiling None established | Guide-based | The guide does not establish which considerations qualify as special. |

### Variable Type Constraints — A

**Outcome: Level 3.** Home `G`, Variable Type Constraints, H1–5, QV.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **V5** Specify an explicit type constraint for every variable | Level 3 | Guide-based | Construct the relevant type expression, including collection and structured forms where required. |

### Variable Defaults — A

**Outcome: Insufficient evidence.** Home `G`, Variable Defaults, H1–3, QV, with the sensitive prohibition in `G`, No Secret Defaults, H1–3.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **V6** Give optional variables defaults and omit defaults for required and sensitive variables | Insufficient evidence; ceiling None established | Guide-based | An optional sensitive variable would simultaneously require and prohibit a default. No precedence, categorical exclusion or delegated reconciliation is stated. |

The independent requirement to prohibit sensitive defaults also applies to the prohibition itself, represented by V6's sensitive branch. The guide does not establish a mutually exclusive alternative policy.

### Variable Validation — A

**Outcome: Level 3.** Home `G`, Variable Validation, H1–5, QV.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **V7** Express constrained-variable checks in validation blocks | Level 3 | Guide-based | Construct conditions implementing the applicable constraints. The supplied examples demonstrate membership, range and CIDR checks. |

### Output Documentation Requirements — A

**Outcome: Level 3.** Home `G`, Output Documentation Requirements, H1–14, QV, QA and `G`, “Done” → Documentation, H1–6.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **V9** Include a description for every output | Level 3 | Guide-based | Compose a description of what the exposed value represents. |

### Sensitive Output Marking — A

**Outcome: Level 2.** Home `G`, Sensitive Output Marking, H1–16. QV and “Done” → Documentation repeat the rule. The Sensitive Marking Requirements output example illustrates the narrower case of an output containing secrets.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **V10** Mark outputs containing sensitive data with `sensitive = true` | Level 2 | Guide-based | Recognize sensitive output content and apply the required setting. The secret-containing example supports this subset and does not define the complete task. |

### Nullable Variables — Terraform 1.1+ variable work

**Outcome: Insufficient evidence.** Home `G`, Nullable Variables, H1–15, QV.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| V11 Explicitly declare nullability | Level 2 | Guide-based | Recognize variable declarations and add the attribute. |
| **V12** Select the stated allow-null or reject-null form | Insufficient evidence; ceiling None established | Guide-based | Mandatory rejection is determinate when established. The meaning of a meaningful null and treatment of variables outside the described cases are unsettled. |

### Defensive Attribute Access with `try()` — A

**Outcome: Level 3.** Home `G`, Defensive Attribute Access with try(), H1–9 and “Difference between `try()` and `can()`,” B1–8, QV.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **V13** Use defensive `try()` access for possibly missing attributes | Level 3 | Guide-based | Recognize potentially absent attributes and construct a value-producing expression with a fallback. |

The illustrative null-handling patterns establish support, with no independent requirement to use every demonstrated function.

## Continuous validation

### When to Use check Blocks — adopting `check` blocks

**Outcome: Level 3.** Home `G`, When to Use check Blocks, H1–9, with restatements in Best Practices, H1–6.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **CH1** Construct deterministic assertions using configuration, state or resource information | Level 3 | Guide-based | Devise assertions whose result depends on the permitted information. |

### When to Use check Blocks — runtime validation

**Outcome: Level 3.** Home `G`, When to Use check Blocks, concluding paragraph.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **CH4** Use dedicated monitoring for runtime health and external dependency validation | Level 3 | Guide-based; G, When to Use check Blocks, concluding paragraph. | Establish the required validation using dedicated monitoring or observability tooling. |

### check Block Best Practices — adopting `check` blocks

**Outcome: Insufficient evidence.** Home `G`, Continuous Validation with check Blocks → Best Practices, H1–6.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **CH6** Reserve checks for critical invariants | Insufficient evidence; ceiling None established | Guide-based | Criticality is unspecified. Examples do not establish its threshold. |
| **CH8** Keep assertion expressions small | Insufficient evidence; ceiling None established | Guide-based | The acceptable number of expressions is unspecified. |
| **CH9** Avoid large collection iterations | Insufficient evidence; ceiling None established | Guide-based | There is no governing size threshold. |
| **CH10** Avoid deeply nested conditionals that materially increase latency | Insufficient evidence; ceiling None established | Guide-based | Nesting and material impact standards are absent. |
| **CH11** Clearly communicate the failed invariant | Insufficient evidence; ceiling None established | Guide-based | The invariant is identifiable, but the additional clarity criterion is undefined. |
| CH12 State the operator's next action | Level 3 | Guide-based | Compose the corrective action for the actual failure. |

## Resource configuration

### Meta-Argument Ordering — A

**Outcome: Insufficient evidence.** Home `G`, Meta-Argument Ordering, H1–9 and its explicitly compliant example, “Compliant example,” B1–32, QR. Additional evidence in Nested Block Placement, H1–27.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R1** Put meta-arguments first | Insufficient evidence; ceiling None established | Guide-based | `lifecycle` is explicitly included as first-position material, while the compliant example puts it last. |
| R2 Put required arguments before optional arguments | Level 2 | Guide-based | Identify arguments with and without defaults and order the classes. Also `G`, Argument Ordering, H1–7 |
| **R3** Place nested blocks after all simple arguments | Insufficient evidence; ceiling None established | Guide-based | The prescribed order conflicts with the compliant example's `tags` assignment following a nested block. The separate placement example repeats this sequence. |

These examples affect the specific properties for which they contradict the written ordering rule.

### Argument Ordering — A

**Outcome: Insufficient evidence.** Home `G`, Argument Ordering, H1–7.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R4** Group related arguments | Insufficient evidence; ceiling None established | Guide-based | No grouping relation or test of relatedness is supplied. |
| **R5** Place `tags` last before nested blocks as the usual arrangement | Insufficient evidence; ceiling None established | Guide-based | The guide does not establish the permitted exceptions to “typically,” and the ordering examples differ. |

### Required Tags — A, taggable resources

**Outcome: Insufficient evidence.** Home `G`, Required Tags, H1–11, QR.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R6** Supply the `Name` tag | Insufficient evidence; ceiling None established | Guide-based | Name the resource. Even where the literal tag applies, the guide gives no test for human readability. |
| **R7** Supply `Environment` | Insufficient evidence; ceiling None established | Guide-based | Literal tag: Level 2. Identify the deployment environment. |
| **R8** Supply `Project` | Insufficient evidence; ceiling None established | Guide-based | Literal tag: Level 2. Identify the project or application. |
| **R9** Supply `ManagedBy` | Insufficient evidence; ceiling None established | Guide-based | Literal tag: Level 2. Identify the management method. |
| **R10** Supply `Owner` | Insufficient evidence; ceiling None established | Guide-based | Literal tag: Level 2. Identify the responsible team or person. |

All five are determining tasks and evidence gaps. Default Tags Configuration and Local Tags Pattern require lowercase GCP labels but do not establish if or how the five tag keys map to those labels.

### Default Tags Configuration — R

**Outcome: Level 3.** Home `G`, Default Tags Configuration, H1–5 and final Note, B1, QR and `G`, Provider Configuration File, final Note, B1.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R11** Configure provider-level defaults or the stated provider-specific alternative | Level 3 | Guide-based | Identify provider support and construct the default tagging arrangement. Azure uses locals, with the described GCP alternatives. |

### Local Tags Pattern — A, computed or merged tags

**Outcome: Level 3.** Home `G`, Local Tags Pattern, H1–5 and final Note, B1, QR.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R12** Use local values for computed or merged tags | Level 3 | Guide-based | Construct the tag expressions and merge structure. |

### Local Tags Pattern — GCP configurations

**Outcome: Level 2.** Home `G`, Local Tags Pattern, opening rule and final Note.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R13** Use lowercase GCP label keys with the stated character set | Level 2 | Guide-based; G, Local Tags Pattern, GCP note. | Identify GCP label keys and apply the supported lowercase characters. |
| **R14** Use locals when consistent lowercase-key enforcement is needed | Level 2 | Guide-based; G, Local Tags Pattern, GCP note. | Determine whether consistent enforcement is needed and apply the recommended locals approach. |

### Resource Preconditions — applicable Terraform 1.2+ resource work

**Outcome: Level 3.** Home `G`, Resource Preconditions, H1–5 and “Use cases for preconditions,” B1–5, QR.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R15** Validate applicable resource assumptions before creation or modification | Level 3 | Guide-based | Construct preconditions expressing the actual prerequisites and related-resource requirements. |

### Resource Postconditions — applicable Terraform 1.2+ resource work

**Outcome: Level 3.** Home `G`, Resource Postconditions, H1–5 and “Use cases for postconditions,” B1–5, QR.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R16** Validate expected resource state after creation or modification | Level 3 | Guide-based | Construct conditions checking the expected computed outcomes. |

### When to Use Each Option — A

**Outcome: Insufficient evidence.** Home `G`, Lifecycle Block Options → When to Use Each Option, H1–9, QR.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| R17 Use creation-before-destruction where downtime is prohibited | Level 2 | Guide-based | Identify the zero-downtime requirement and apply the stated option. |
| **R18** Protect critical resources from accidental destruction | Insufficient evidence; ceiling None established | Guide-based | The example classes are supplied, but the criticality criterion is incomplete. |
| R19 Ignore changes to intentionally externally managed attributes | Level 2 | Guide-based | Identify those attributes and include them in the prescribed lifecycle setting. |
| R20 Trigger replacement on the specified related-resource change | Level 2 | Guide-based | Identify the replacement dependency and use `replace_triggered_by`. |

### Resource Timeouts — adopting custom timeouts

**Outcome: Insufficient evidence.** Home `G`, Resource Timeouts → Common Use Cases, H1–11, QR.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R21** Restrict custom timeouts to persistent exceedances or longer SLA requirements | Insufficient evidence; ceiling None established | Guide-based | The SLA branch has a factual test. The frequency or evidence needed to establish consistent exceedance is unknown. |

### Explicit Dependencies — A

**Outcome: Level 2.** Homes `G`, Explicit Dependencies, H1–3 and When depends_on is Appropriate, H1–7. These units jointly define the exceptions to the same dependency property. QR and `G`, Common Anti-Patterns to Avoid, H1–10 supply supporting evidence.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R22** Avoid redundant explicit dependencies and limit their use to the stated non-inferable cases | Level 2 | Guide-based | Trace references, side effects and timing requirements, then apply the supplied distinction. |

### Module-Level `depends_on` — work involving module calls

**Outcome: Insufficient evidence.** Home `G`, Module-Level depends_on, H1–17, “Best practice,” B1, QM.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R23** Limit module-level dependencies to sparing use when finer dependencies cannot be expressed | Insufficient evidence; ceiling None established | Guide-based | The inferability test is supplied, but no sparing-use standard is given. |
| R24 Prefer passing data between modules to imposing an avoidable dependency | Level 3 | Guide-based | Construct the corresponding output-to-input connection. |

### `for_each` vs `count` — multiple resource instances

**Outcome: Insufficient evidence.** Home `G`, for_each vs count, H1–3 and Comparison Table, H1–8, QR and `G`, Common Anti-Patterns to Avoid, H1–11.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R26** Select iteration form using collection identity, ordering and change behavior | Insufficient evidence; ceiling None established | Guide-based | The table provides useful distinctions but no precedence for overlapping cases that point to different forms, including uniquely identified collections changed only at the end. |
| R27 Use stable keys for collections subject to reordering | Level 2 | Guide-based | Identify reordering risk and apply the stable-key rule. |

### Conditional Resource Creation — conditionally created resources

**Outcome: Level 3.** Home `G`, Conditional Resource Creation, H1–5 and “Referencing conditional resources,” B1–19.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R29** Handle the absent-instance case | Level 3 | Guide-based | Construct a safe reference using a conditional or fallback expression. |

### Dynamic Blocks — A

**Outcome: Insufficient evidence.** Home `G`, Dynamic Blocks, H1–3, When to Use Dynamic Blocks, H1–7, and When to Avoid Dynamic Blocks, H1–3, QR. The complementary units govern one construction choice.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R30** Choose dynamic or explicit nested blocks under the supplied usage guidance | Insufficient evidence; ceiling None established | Guide-based | Sparing use, small fixed sets, consistency of the pattern and maintenance burden lack settled standards. |

### The `terraform_data` Resource — applicable modern Terraform configurations

**Outcome: Level 2.** Home `G`, The terraform_data Resource, H1–3, When to Use terraform_data, H1–5, and Migration from null_resource, final Note, B1.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **R31** Prefer `terraform_data` over `null_resource` for supported replacement and data-passing uses | Level 2 | Guide-based | Identify the use and version support, then select the stated resource type. |

The migration illustration does not independently order every existing configuration to migrate.

## Reusable module design

### Single Responsibility — M

**Outcome: Insufficient evidence.** Home `G`, Single Responsibility, H1–11, QM.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **M1** Give each module one well-defined logical responsibility | Insufficient evidence; ceiling None established | Guide-based | The examples distinguish two designs. They do not define a complete component boundary or what counts as doing too much. |
| **M2** Compose complex infrastructure from multiple modules | Insufficient evidence; ceiling None established | Guide-based | The trigger for complexity is unknown. |

### Module Version Constraints — M

**Outcome: Level 3.** Home `G`, Module Version Constraints, H1–17, QM.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **M3** Specify the required Terraform version | Level 3 | Guide-based | Construct a constraint reflecting the module's required capabilities. |
| **M4** Specify the required providers and their supported versions | Level 3 | Guide-based | Construct provider requirements for the module. The example supplies a structure, without fixing the project's supported versions. |

The broader provider-constraint property is addressed separately under Provider Management. M4 includes the additional reusable-module interface requirement.

### Module Interface Design — M

**Outcome: Insufficient evidence.** Home `G`, Module Interface Design, H1–13, QM.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **M5** Use consistent input naming across modules | Insufficient evidence; ceiling None established | Guide-based | The example fixes one synonym contrast. The governing equivalence and naming standard for other inputs are unknown. |
| **M6** Use consistent output naming across modules | Insufficient evidence; ceiling None established | Guide-based | Cross-module consistency criteria are unspecified. |
| M7 Document output types | Level 3 | Guide-based | Describe the types actually returned. |
| M8 Document output formats | Level 3 | Guide-based | Describe the representation of the returned values. |

### Minimal Required Inputs — M

**Outcome: Insufficient evidence.** Home `G`, Minimal Required Inputs, H1–5, Module Interface Design, H3–7 and QM.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **M9** Minimize required variables to essential values | Insufficient evidence; ceiling None established | Guide-based | Essentiality and the accepted minimum are unspecified. |
| **M10** Supply sensible defaults where possible | Insufficient evidence; ceiling None established | Guide-based | The guide delegates no standard for determining whether a default is sensible. |

### Complex Input Types — M

**Outcome: Insufficient evidence.** Home `G`, Complex Input Types, H1–5, Module Interface Design, H3–7 and QM.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **M11** Use object types for complex inputs | Insufficient evidence; ceiling None established | Guide-based | The category requiring object treatment is unsettled. |
| **M12** Clearly document the complex input structure | Insufficient evidence; ceiling None established | Guide-based | The example demonstrates attributes and defaults, with no complete clarity or coverage criterion. |

### Module Output Design — M

**Outcome: Insufficient evidence.** Home `G`, Module Output Design, H1–24, Module Interface Design, H9–13 and QM.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **M13** Expose only necessary caller-facing outputs | Insufficient evidence; ceiling None established | Guide-based | The guide does not establish the complete caller-need standard or how to determine prospective consumer needs. |
| M14 Avoid exposing an entire resource as a broad output | Level 2 | Guide-based | Recognize the illustrated entire-resource exposure and avoid it. |

### Module Versioning — published reusable modules

**Outcome: Level 2.** Home `G`, Module Versioning, H1–7, QM.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **M15** Use semantic versioning with the stated change categories | Level 2 | Guide-based | Classify breaking changes, backward-compatible additions, fixes and documentation updates and apply the version category. |

### Module Versioning — R, externally versioned module calls

**Outcome: Insufficient evidence.** Home `G`, Module Versioning, H9–24.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **M16** Pin non-local module versions in root configurations | Insufficient evidence; ceiling None established | Guide-based | The prose calls for pinning while its example supplies a pessimistic range. The acceptable specificity of the pin is unsettled. |

## Refactoring

### Refactoring with Moved Blocks — resource renames and applicable moves

**Outcome: Insufficient evidence.** Home `G`, Refactoring with Moved Blocks, H1–9 and “Requirements,” B1–5, QX. The ordered verification steps support the same movement workflow.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| X1 Express renames with `moved` blocks instead of manual state commands | Level 2 | Guide-based | Identify corresponding old and new addresses and fill the supplied form. |
| **X2** Execute and interpret a plan before applying the move | Insufficient evidence; ceiling None established | Guide-based | The command is specified. The complete standard for identifying every unexpected change is unknown. |
| **X3** Execute and interpret a post-move plan | Insufficient evidence; ceiling None established | Guide-based | Same missing expected-change standard for the resulting configuration. |
| X4 Retain movement declarations until all environments have migrated | Level 2 | Guide-based | Identify the environments and ascertain migration completion before removal. |

### Importing Resources with Import Blocks — importing existing infrastructure

**Outcome: Level 3.** Home `G`, Importing Resources with Import Blocks, H1–9 and “Requirements,” B1–5, QX.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **X6** Make the declared resource match the existing infrastructure | Level 3 | Guide-based | Construct a corresponding resource configuration from the actual infrastructure properties. |

The no-pending-change criterion for the follow-up is explicit. These plan-interpretation tasks use the guide's specified comparison, with the report supplying input.

### Removing Resources from State with Removed Blocks — removal from management

**Outcome: Insufficient evidence.** Home `G`, Removing Resources from State with Removed Blocks, H1–9, “The `lifecycle.destroy` Option,” B1–6 and “Requirements,” B1–5, QX.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| X10 Prefer a declarative removal | Level 2 | Guide-based | Identify the address and use the supplied declaration. |
| X11 Set `destroy = false` when the resource must survive | Level 2 | Guide-based | Apply the explicit consequence distinction. |
| **X12** Document the reason in a comment or commit message | Insufficient evidence; ceiling None established | Guide-based | The guide specifies the subject and location, but gives no acceptance criterion for the reason itself. |

### State Manipulation Commands — A, refactoring

**Outcome: Level 2.** Home `G`, State Manipulation Commands, H1–9, QX.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **X13** Avoid direct state manipulation in favor of the relevant declarative block | Level 2 | Guide-based | Classify the operation and use the corresponding declarative form. |

### State Manipulation Commands — necessary exceptional direct commands

**Outcome: Insufficient evidence.** Home `G`, State Manipulation Commands, “When state commands are necessary,” B1–6. The fresh backup dependency incorporates Manual State Backup.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **X14** Record a clear rationale in the commit message | Insufficient evidence; ceiling None established | Guide-based | No standard for a clear or adequate rationale. |
| X15 Verify a fresh backup before execution | Level 2 | Guide-based | Match the backup and current state, observing the incorporated verification procedure. The underlying backup tasks are separately recorded below. |
| **X16** Obtain second-team-member review when possible | Insufficient evidence; ceiling None established | Guide-based | The boundary of possible review is unknown. |
| **X17** Verify state consistency afterward | Insufficient evidence; ceiling None established | Guide-based | The source supplies no complete consistency test. |

## State management and deployment

### Backend Configuration — R

**Outcome: Level 3.** Homes `G`, Backend Configuration, H1–5 and final Important note, B1, Remote Backend Configuration, H1–3, QO and QS. These statements define one remote backend result.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **S1** Configure remote state using the permitted backend location or platform arrangement | Level 3 | Guide-based | Assemble the actual backend configuration. The unqualified root requirement remains applicable beyond the team-environment restatement. |

### Partial Backend Configuration — R, choosing how to supply backend values

**Outcome: Level 4.** Home `G`, Partial Backend Configuration, H1–5 and “This pattern is useful when,” B1–7.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **S4** Choose inline replacement or partial configuration according to the team's workflow | Level 4 | Guide-based | The guide declares both approaches valid, identifies workflow considerations and instructs the reader to choose the best fit without settling that trade-off. |

The required outcome under either approach remains supplying actual values. This skill concerns the separately assigned workflow-fit decision.

### State Security → Requirements — A, work with state files

**Outcome: Insufficient evidence.** Home `G`, State Security → Requirements.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **S5** Restrict access to state files to authorized users or roles | Insufficient evidence; ceiling None established | Guide-based. State Security → Requirements, L3482, applies to all state files. Remote Backend Configuration, L2015, also requires appropriate access controls for remote team backends. | The guide does not identify authorized users or roles. For remote team backends, it gives examples of control mechanisms but does not define which controls are adequate. |

### Alternative Backends — R, organizations using platform-managed alternatives

**Outcome: Level 3.** Home `G`, Terraform Cloud, Enterprise, and Alternative Backends, H1–9 and “When using alternative backends,” B1–11.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **S6** Document the adopted backend approach in Scope Exceptions | Level 3 | Guide-based | Compose a description identifying the actual platform-managed arrangement. |

Encryption, locking and version-control exclusion remain applicable where assigned. Automatically fulfilled platform behavior creates no additional manual configuration task.

### Terraform Cloud Workspace Configuration — Terraform Cloud workspace selection

**Outcome: Level 3.** Home `G`, Terraform Cloud Workspace Configuration, H1–7, “Key differences,” B1–7 and “Common patterns with tags,” B1–7.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **S9** Combine application and environment tags for the intended target set | Level 3 | Guide-based | Construct a selector covering the required workspace population. |

### Bootstrap Workflow — R, new state infrastructure using the bootstrap procedure

**Outcome: Insufficient evidence.** Homes `G`, Bootstrap Workflow, Steps 1–4, and the manual-backup obligations incorporated in Step 3. The source orders these results and requires their actual outputs as inputs to later steps.

The following citations use each named step as the local anchor.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **B1** Provide a dedicated bootstrap configuration initially without an active backend | Insufficient evidence; ceiling None established | Guide-based | The temporary local-state method and the absolute production local-state prohibition have no stated reconciliation for bootstrap performed as production work. Step 1, B1–4, QS and `G`, No Local State in Production, H1–9 |
| B2 Construct the state-storage resources | Level 3 | Guide-based | Design the actual required storage infrastructure. Step 1, B1–4 |
| **B6** Protect the migration record | Insufficient evidence; ceiling None established | Guide-based | The required protection standard is unspecified. Step 3, B3 |
| B7 Exclude other writers to both endpoints through final verification | Level 3 | Guide-based | Arrange exclusion across the actual source and destination. Step 3, B3 and Step 4, B3 |
| B8 Create and verify a private backup using the local-source substitutions | Level 3 | Guide-based | Carry out the prescribed backup workflow, substituting the verified local source and workspace. Step 3, B3 |
| **B18** Verify expected lineage and serial for the migration path | Insufficient evidence; ceiling None established | Guide-based | The applicable transformation rules for the Terraform version, backend and path are unknown in the packet. Step 4, B3 |
| **B21** Review a private plan and resume writers only after successful verification | Insufficient evidence; ceiling None established | Guide-based | The guide does not establish all expected changes for this migration. Step 4, B5 |
| **B23** Dispose of other local copies only after successful verification and according to retention policy | Insufficient evidence; ceiling None established | Guide-based | The custodian's retention policy is unknown. Step 4, B5 |

The shared backup procedure's reusable tasks are recorded once in its own applicability group below. The bootstrap group includes its expressly assigned local-source adaptation.

### Bootstrap Best Practices — R, creating state infrastructure

**Outcome: Level 3.** Home `G`, Bootstrap Best Practices, H1–6, QS.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **B27** Document the bootstrap process in the repository README or contribution guide | Level 3 | Guide-based | Compose instructions for the actual process. |

### State Encryption — Azure Storage or GCS with customer-managed keys

**Outcome: Level 3.** Home G, State Encryption, L2235. Applies when adopting this protection.

**S20.** Configure state to use a customer-managed key. **Level 3, Guide-based.** Construct provider-specific key settings. Default encryption meets baseline S10.

### State Locking — R

**Outcome: Level 2.** Home `G`, State Locking, H1–5 and final Note, B1. QS repeats enablement. State Security → Requirements, L3484, requires support. Only State Locking states both.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **S11** Use a locking-capable backend with locking enabled | Level 2 | Guide-based | Determine backend support and enable its specified mechanism when an operation is required. |

### State File Exclusion — A

**Outcome: Level 2.** Home `G`, State File Exclusion, H1–25, QS, QA, Remote Backend Configuration → Backend requirements, B1–6 and “Done” → Version Control, H1–5.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **S13** Keep state and the prescribed related artifacts out of version control | Level 2 | Guide-based | Identify state, backups, crash logs, working directories, override files and CLI configuration. |

The authoring condition concerning explicit requirements does not grant permission to commit state against the absolute prohibition.

### State File Organization — remote state use

**Outcome: Level 3.** Home `G`, State File Organization, H1–5 and final Note, B1.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **S15** Organize remote state keys or prefixes by environment and component | Level 3 | Guide-based | Construct a path structure distinguishing the actual environments and shared components. |

### State Versioning Requirements — production state storage

**Outcome: Insufficient evidence.** Home `G`, State Versioning Requirements, H1–7, QS.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| S16 Enable production state-storage versioning | Level 2 | Guide-based | Identify the production backend and enable the versioning facility. |
| **S17** Define retention according to organizational requirements | Insufficient evidence; ceiling None established | Guide-based | The organization’s retention rules are unknown. The typical duration does not fix the required period. |

### State Backup Strategies — S3 state storage

**Outcome: Level 2.** Home `G`, State Backup Strategies, H1–7.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **S18** Enable versioning on the S3 bucket used for state | Level 2 | Guide-based | Locate the relevant bucket and apply the illustrated versioning configuration. |

The example lifecycle retention policy is explicitly optional.

## State discovery, backup and recovery

### Read a retained state version safely — adopting the supplied discovery or recovery procedure

**Outcome: Insufficient evidence.** Home `G`, Read a retained state version safely, H1–15, “Supported inputs,” B1. The numbered procedure and setup are linked by mandatory sequence.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **H4** Use private storage outside unsuitable synchronization, backup and sharing locations | Insufficient evidence; ceiling None established | Guide-based | The complete suitability standard is unknown. H7 |
| H5 Exclude competing writers and use an isolated incident account where otherwise necessary | Level 3 | Guide-based | Arrange isolation satisfying the stated access condition. H7 |
| **H15** Retain or dispose of private output under the incident data-handling procedure | Insufficient evidence; ceiling None established | Guide-based | Applicable handling and retention policy is unknown. H13 |

### Retained candidate retrieval — S3, Azure Blob or GCS recovery using the supplied procedure

**Outcome: Insufficient evidence.** Homes `G`, Read a retained state version safely, H9–15 and Supported inputs, B1, plus the respective provider subsection. The discovery result is a required input to retrieval.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| H16 Use the corresponding retrieval block with the identified version and fresh destination | Level 2 | Guide-based | Match the discovery response to the provider-specific retrieval inputs. |
| **H18** Validate the candidate with the target Terraform version before recovery use | Insufficient evidence; ceiling None established | Guide-based | The guide explicitly distinguishes the basic checks from full validation. It supplies no complete candidate-validation operation or acceptance definition. |

### AWS S3 retained versions — using that discovery or retrieval method

**Outcome: Level 2.** Home `G`, AWS S3 under Read a retained state version safely, H1–5 and “Select a non-null `VersionId`,” B1.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **H19** Use a general-purpose bucket with readable retained versions | Level 2 | Guide-based | Identify bucket type, version retention, archival readability and versioning state. |
| **H20** Establish the required discovery, retrieval and applicable KMS permissions | Level 2 | Guide-based | Match the operation to the listed permission requirements. |
| **H21** Exclude null versions and use the exact retained version ID | Level 2 | Guide-based | Select an acceptable version from the listing. |

The guide identifies [S3 listing](https://docs.aws.amazon.com/cli/latest/reference/s3api/list-object-versions.html), [retrieval](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-object.html) and [suspended versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/AddingObjectstoVersionSuspendedBuckets.html). No additional facts from those pages are assumed.

### Azure Blob Storage retained versions — using that method

**Outcome: Level 2.** Home `G`, Azure Blob Storage, H1–5 and “Select a `versionId`,” B1.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **H22** Use the specified version-enabled, supported non-HNS account and retained block-blob versions | Level 2 | Guide-based | Classify account, blob and retained-version support. |
| **H23** Use an existing login with the required data-plane permissions | Level 2 | Guide-based | Establish the applicable list and read authorization. |
| **H24** Preserve and use the selected exact version identifier | Level 2 | Guide-based | Recognize the correct listing entry and supply its unchanged value. |

Identified references are [Azure versioning](https://learn.microsoft.com/en-us/azure/storage/blobs/versioning-overview) and [Azure CLI blob commands](https://learn.microsoft.com/en-us/cli/azure/storage/blob?view=azure-cli-latest).

### Google Cloud Storage retained versions — using that method

**Outcome: Level 2.** Home `G`, Google Cloud Storage, H1–5 and “Select the generation digits,” B1.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **H25** Use retained readable generations and the specified list/get permissions | Level 2 | Guide-based | Identify generation availability and operation-specific authorization. |
| **H26** Select exact generation digits and require a new private payload | Level 2 | Guide-based | Interpret the qualified object listing and distinguish successful creation from a skipped transfer. |

Identified references are [versioned objects](https://docs.cloud.google.com/storage/docs/using-versioned-objects), [gcloud copy](https://docs.cloud.google.com/sdk/gcloud/reference/storage/cp) and [transfer integrity checks](https://docs.cloud.google.com/storage/docs/data-validation).

### HCP Terraform discovery — using the supplied HCP method

**Outcome: Level 2.** Home `G`, HCP Terraform, H1–5.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **H27** Supply the supported host, workspace identifiers, authorized token and bounded pagination inputs | Level 2 | Guide-based | Retrieve the actual workspace facts and apply the stated bounds. |
| **H28** Inspect pagination privately and deliberately request another page with fresh storage when needed | Level 2 | Guide-based | Interpret pagination evidence without treating an empty page as universal absence. |
| **H29** Use private token entry and keep the response confidential | Level 2 | Guide-based | Identify the sensitive input and response, avoid history exposure and use the supplied prompt. |

The reference is the [state-version API](https://developer.hashicorp.com/terraform/cloud-docs/api-docs/state-versions). The guide expressly provides discovery only.

### Manual State Backup — major upgrades, refactors and exceptional state operations

**Outcome: Insufficient evidence.** Homes `G`, Manual State Backup, H1–9 and its final “Record the verified backend” paragraph, B1, incorporating Read a retained state version safely, H5–10. The numbered procedure and the incorporated storage/setup requirements form the assigned workflow.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| MB1 Capture the current snapshot before the identified operations | Level 2 | Guide-based | Identify the triggering work and current snapshot. H3 |
| MB2 Preserve the last verified backup | Level 2 | Guide-based | Identify the most recent verified recovery copy. H3 |
| MB3 Prevent printing or logging state | Level 2 | Guide-based | Identify state-bearing outputs and prevent disclosure. H3 |
| MB4 Use the prescribed runtime, Python, comparison utility, Terraform CLI and provider schemas | Level 2 | Guide-based | Establish the listed prerequisites. H5 |
| **MB5** Use the required fresh private storage and prescribed setup | Insufficient evidence; ceiling None established | Guide-based | The incorporated storage suitability criterion remains incomplete, as in H4. H5 |
| MB6 Use an initialized working directory with debug logging disabled | Level 2 | Guide-based | Retrieve the applicable setup and logging operations. H5 |
| MB7 Match the effective backend, object and workspace to the trusted record, stopping on mismatch | Level 2 | Guide-based | Trace the CLI-to-remote mapping and compare identified facts. H6 |
| MB8 Set the expected workspace, lineage, serial and fresh destination | Level 2 | Guide-based | Locate the relevant trusted snapshot facts and select a fresh path. H6 |
| MB9 Supply the independently recorded lowercase digest only for matching pulled bytes | Level 2 | Guide-based | Identify whether the digest exists and represents the same bytes. H6 |
| **MB11** Inspect nonzero capture results | Insufficient evidence; ceiling None established | Guide-based | The required extent and completion criteria for inspection are unstated. H7 |
| MB12 Reject incomplete captures and prevent directory reuse | Level 2 | Guide-based | Identify failure or incomplete publication and apply the prohibition. H7 |
| MB13 Record verified backend, workspace, lineage, serial, capture time and digest | Level 2 | Guide-based | Obtain the actual digest and other fixed facts, then record them. Final paragraph, B1 |
| **MB14** Protect the recovery record | Insufficient evidence; ceiling None established | Guide-based | The standard for protection of that record is unspecified. Final paragraph, B1 |
| MB15 Compare transferred and trusted digests before use, respecting byte representations | Level 2 | Guide-based | Establish representation identity and apply the equality test. Final paragraph, B1 |

The supplied capture procedure specifies several checks. It supplies no expectation that the reader implement the Bash functions, Python parsing or digest algorithm.

### Manual backup before risky operations — A, risky operations beyond the specifically enumerated triggers

**Outcome: Insufficient evidence.** Home QS, L134–137, supported by `G`, Manual State Backup, H1–3.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **MB16** Make a manual backup before other risky operations | Insufficient evidence; ceiling None established | Guide-based | The broader risk classification is undefined. This is a criterion gap concerning operations, with the checklist assignment established. |

### Restore a verified recovery point — undertaking state recovery

**Outcome: Insufficient evidence.** Home `G`, Restore a verified recovery point, H1–8. The six numbered steps constitute an ordered workflow. Discovery and manual-backup evidence supply its candidate inputs.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **RC2** Select and follow only the custodian-approved provider-native recovery procedure | Insufficient evidence; ceiling None established | Guide-based | The authorized procedures and their required operations are unavailable. H3, H8 |
| **RC6** Account for changes since the selected recovery point | Insufficient evidence; ceiling None established | Guide-based | The guide gives no complete standard for accounting for intervening changes. H5 |
| RC8 Exclude competing operators, jobs and queued runs | Level 3 | Guide-based | Arrange exclusive access across active writers. H6 |
| **RC9** Preserve locking, ordinary safety checks and the prescribed direct-writer exclusion procedure | Insufficient evidence; ceiling None established | Guide-based | The environment's safety checks and custodian procedure are unknown. H6 |
| **RC13** Follow peer-review policy and obtain a peer when available, using solo operation only when permitted | Insufficient evidence; ceiling None established | Guide-based | The governing policy and availability standard are unknown. H7 |
| **RC17** Review a private plan for unexpected changes before releasing writers | Insufficient evidence; ceiling None established | Guide-based | The complete expected-change standard is unavailable. H8 |
| **RC18** Stop and inspect uncertain outcomes with the custodian before retrying | Insufficient evidence; ceiling None established | Guide-based | The stop condition is supplied, but the required inspection and retry-clearance criteria are unknown. H8 |

### State editing — A

**Outcome: Level 2.** Home QS, L135–137.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **S19** Never manually edit state files | Level 2 | Guide-based | Recognize state material and avoid the prohibited edit. |

## Environment, targeting and plan review

### Environment Separation Strategies — multiple-environment work

**Outcome: Insufficient evidence.** Homes `G`, Environment Separation Strategies, H1–5, Workspace-Based Approach → “When workspaces are appropriate,” B1–6, Directory-Based Approach → “When directory separation is preferred,” B1–7.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **E1** Adopt a consistent environment-separation strategy using the stated considerations | Insufficient evidence; ceiling None established | Guide-based | The guidance supplies cases for each approach but no complete standard for consistency or resolution of competing conditions. |

### Directory-Based Approach — adopting directory separation

**Outcome: Level 3.** Home `G`, Directory-Based Approach, H1–5 and “Sharing modules across environment directories,” B1–6.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **E2** Provide distinct environment directories, configurations and backend configurations | Level 3 | Guide-based | Construct the environment-specific organization. |
| **E3** Extract shared infrastructure into reusable modules under `modules/` | Level 3 | Guide-based | Identify shared infrastructure and restructure it into reusable modules. |
| **E4** Call shared modules with environment-specific values | Level 3 | Guide-based | Assemble the corresponding calls and inputs. |

### Directory-Based Approach — modules shared across repositories

**Outcome: Level 2.** Home `G`, Directory-Based Approach → “Sharing modules across environment directories,” B1–6.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **E6** Version modules used across repositories | Level 2 | Guide-based | Identify cross-repository use and apply a module version. |

### Environment separation recommendation — P

**Outcome: Level 2.** Home `G`, Environment Separation Strategies → Recommendation, H1–3.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **E7** Default to directory-based production separation | Level 2 | Guide-based | Identify production use and select the specified default approach. |

### Resource Targeting — A

**Outcome: Insufficient evidence.** Home `G`, Resource Targeting, H1–13, QS and `G`, Common Anti-Patterns to Avoid, H1–9.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| E8 Avoid targeted apply outside exceptional isolated recovery | Level 2 | Guide-based | Recognize the stated isolated-recovery condition and avoid normal use. |
| **E9** Split configurations into smaller independent units when targeting is regularly needed | Insufficient evidence; ceiling None established | Guide-based | The frequency triggering restructuring and the acceptable size are undefined. |

### Reviewing Plan Output — before applying Terraform changes

**Outcome: Insufficient evidence.** Home `G`, Reviewing Plan Output, H1–21, “Best practice,” B1, and QS.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| PL1 Verify that planned creations and destructions are intentional | Level 2 | Guide-based | Interpret the supplied symbols and compare effects with intended work. |
| PL2 Check destruction for possible data loss | Level 2 | Guide-based | Identify affected resources and whether data would be lost. |
| PL3 Review in-place attribute changes | Level 2 | Guide-based | Locate and interpret the attributes under the stated symbol. |
| **PL4** Investigate replacements and consider lifecycle measures | Insufficient evidence; ceiling None established | Guide-based | The necessary investigation result and lifecycle-choice standard are incomplete. |
| **PL5** Investigate unexpected destructive actions, untouched-resource changes and disproportionate change sets | Insufficient evidence; ceiling None established | Guide-based | Disproportionate scope and adequate investigation lack complete criteria. |
| **PL6** Verify that no unexpected plan changes remain | Insufficient evidence; ceiling None established | Guide-based | The broader acceptance standard extends beyond the supplied symbol table and examples. |

## Cross-stack data sharing

### Preferred cloud-native parameter stores — R, cross-stack sharing

**Outcome: Level 3.** Home `G`, Preferred: Cloud-Native Parameter Stores, H1–5, AWS: SSM Parameter Store, “Publishing values,” B1–5 and “Consuming values,” B1–5, QD.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **D1** Publish and consume cross-stack configuration using the preferred cloud-native mechanism | Level 3 | Guide-based | Construct the producer and consumer arrangements for the applicable cloud platform. |

### Remote-state data source — R, choosing remote-state sharing

**Outcome: Level 3.** Home QD, L141–143, with `G`, Acceptable: terraform_remote_state Data Source, H1–5.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **D2** Document the coupling implications of remote-state sharing | Level 3 | Guide-based | Describe the actual producer, consumer and resulting interdependence. |

### What to Share — cross-stack data sharing

**Outcome: Insufficient evidence.** Home `G`, What to Share (and What Not to Share), H1–16, QD.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| D3 Exclude credentials and secrets from parameter stores and remote-state sharing | Level 2 | Guide-based | Recognize prohibited information and prevent publication through these mechanisms. |
| D4 Exclude entire resource objects | Level 2 | Guide-based | Identify whole-resource exposure. |
| **D5** Keep internal implementation details private | Insufficient evidence; ceiling None established | Guide-based | The boundary of what counts as internal is unspecified. |
| **D6** Use appropriately controlled dedicated secret managers for shared secrets | Insufficient evidence; ceiling None established | Guide-based | The guide does not settle the additional standard for proper access controls. |

### Cross-Stack Data Sharing Best Practices — cross-stack sharing

**Outcome: Insufficient evidence.** Home `G`, Cross-Stack Data Sharing Best Practices, H1–6.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| D7 Document published values and formats | Level 3 | Guide-based | Compose the explicit interface contract. |
| **D8** Establish consistent parameter naming | Insufficient evidence; ceiling None established | Guide-based | The example does not establish the required consistency rule or delegate its acceptance standard. |
| D9 Version published contracts | Level 3 | Guide-based | Construct the contract-version information for the published interface. |
| **D10** Consider compatibility when changing published values | Insufficient evidence; ceiling None established | Guide-based | The required compatibility test and acceptable consequences are unspecified. |
| D11 Prefer independently applicable consumers after initial setup | Level 3 | Guide-based | Design sharing that avoids a continuing apply-order dependency. |

## Provider management

### Provider Version Constraints — A

**Outcome: Insufficient evidence.** Homes `G`, Provider Version Constraints, H1–14, Pessimistic Constraints, H1–12, QP. The units prescribe forms for the same provider-version result.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| PR1 Constrain provider versions in `versions.tf` | Level 3 | Guide-based | Construct a version constraint reflecting the required compatibility range. |
| **PR2** Select the recommended pessimistic, exact or range form | Insufficient evidence; ceiling None established | Guide-based | The general major-range instruction and the pessimistic instruction overlap without a complete precedence rule. Exact reproducibility has its stated use case. |

### Lock File Management — A, projects with provider locks

**Outcome: Level 2.** Home `G`, Lock File Management, H1–9 and “When to regenerate,” B1–3, QP, QA and `G`, “Done” → Version Control, H1–5.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PR3** Commit `.terraform.lock.hcl` | Level 2 | Guide-based | Identify the lock file and supply the Git operation. |
| **PR4** Update after provider version changes using the recommended explicit lock command | Level 2 | Guide-based | Identify intentional changes and execute the prescribed tool operation. |
| **PR5** Include hashes for the platforms used in CI | Level 2 | Guide-based | Identify the actual CI platform set and supply the corresponding flags. |
| **PR6** Regenerate only for listed changes | Level 2 | Guide-based | Identify an intentional provider-version change, provider addition or removal, or new execution platform. |
| **PR7** Avoid `terraform init -upgrade` unless intending a provider update | Level 2 | Guide-based | Identify update intent before using the operation. |
| **PR8** Review regenerated differences and commit the updated lock | Level 2 | Guide-based | Locate the changed entries and review the differences before committing. |

### Provider Aliasing — multi-region, multi-account or distinct provider configurations

**Outcome: Level 3.** Home `G`, Provider Aliasing, H1–11 and “Passing providers to modules,” B1–12, QP.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PR9** Define aliased provider instances for the required configurations | Level 3 | Guide-based | Construct the actual provider configurations and aliases. |
| **PR10** Assign the appropriate configurations to affected resources and module calls | Level 3 | Guide-based | Construct the associations corresponding to the target regions, accounts or configurations. |

### Module Provider Configuration — M, accepting multiple provider configurations

**Outcome: Level 2.** Home `G`, Module Provider Configuration with configuration_aliases, H1–5 and “Key requirements,” B1–5, QM.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PR11** Declare `configuration_aliases` in `required_providers` | Level 2 | Guide-based | Identify modules accepting multiple configurations and use the prescribed declaration. |
| **PR12** Include every provider alias used within the module | Level 2 | Guide-based | Locate alias references and populate the complete list. |

### Module Provider Configuration — callers of modules requiring aliases

**Outcome: Level 3.** Home `G`, Module Provider Configuration with configuration_aliases → “Calling module with provider mappings,” B1–16 and “Key requirements,” B1–5.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PR13** Map caller provider configurations to the module's expected aliases | Level 3 | Guide-based | Construct the caller-to-module mapping. Identical names are unnecessary. |

### AWS Assume Role Configuration — AWS cross-account access

**Outcome: Level 3.** Home `G`, AWS: Assume Role Configuration, H1–5 and “IAM trust relationship requirement,” B1–3.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PR14** Prefer temporary access through `assume_role` | Level 3 | Guide-based | Construct the required role-based provider configuration. |
| **PR15** Supply a trust policy allowing the source principal to assume the target role | Level 3 | Guide-based | Construct the appropriate trust relationship. |

### Security Considerations for Cross-Account Access — cross-account patterns

**Outcome: Level 3.** Home `G`, Security Considerations for Cross-Account Access, H1–9.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PR17** Prefer short-lived role or impersonation credentials over static keys | Level 3 | Guide-based | Construct access using the platform's indicated temporary-credential mechanism. |
| **PR18** Limit roles and service accounts to required permissions | Level 3 | Guide-based | Construct permissions restricted to the actual tasks. |
| **PR19** Enable auditing of assuming and impersonating identities | Level 3 | Guide-based | Configure logging that records the specified identity activity. |

### Cross-account module documentation — M, requiring cross-account permissions

**Outcome: Level 3.** Home `G`, Security Considerations for Cross-Account Access, H1–9.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PR20** Document the cross-account access pattern in the module README | Level 3 | Guide-based | Explain the applicable cross-account requirements. |

### Third-party cross-account access — AWS third-party access

**Outcome: Level 2.** Home `G`, Security Considerations for Cross-Account Access, H1–9.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PR21** Use `external_id` for third-party access | Level 2 | Guide-based | Recognize third-party access and supply the corresponding identifier. |

## Security

### Secret Management — A

**Outcome: Level 2.** Home `G`, Secret Management, H1–3, Prohibited Patterns, H1–15, QK, QA and `G`, “Done” → Security, H1–6.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **K1** Prevent secrets, API keys, tokens and hardcoded sensitive information from appearing in code | Level 2 | Guide-based | Recognize sensitive content and prevent hardcoding. |
| **K2** Prevent secrets from entering version control | Level 2 | Guide-based | Identify secret-bearing material and exclude it from commits. |

The broader state and `.tfvars` obligations remain independently assessable properties of those artifacts.

### Approved Secret Patterns — A, supplying secrets

**Outcome: Level 3.** Home QK, L154–156 and `G`, Approved Secret Patterns → Pattern 1, H1–8, Pattern 2, H1–15, Pattern 3, H1–10. The patterns supply alternative means for one required secret-delivery result.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **K3** Provide secrets using environment variables or a secret manager | Level 3 | Guide-based | Construct the applicable secret-delivery arrangement without hardcoding the secret. |

The environment-variable examples require actual provider and secret identifiers. They are not established as complete, mechanically applicable outputs for arbitrary work.

### HashiCorp Vault — adopting the illustrated Vault pattern

**Outcome: Level 2.** Home `G`, Pattern 3: HashiCorp Vault (Provider-Agnostic), H1–12.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **K4** Customize the secret path and apply the stated KV-version path distinction | Level 2 | Guide-based | Identify the actual Vault location and key-value engine version. |

### IAM Policy Guidelines — A, IAM and resource permissions

**Outcome: Insufficient evidence.** Home `G`, IAM Policy Guidelines, H1–8, Least-Privilege Principles, H1–3, QK and `G`, “Done” → Security, H1–6.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| K5 Grant only permissions required for the actual work | Level 3 | Guide-based | Construct a policy restricted to the required actions and resources. |
| K6 Apply resource-level restrictions where supported | Level 3 | Guide-based | Identify supported restrictions and construct the corresponding scope. |
| **K7** Avoid wildcards except when truly needed | Insufficient evidence; ceiling None established | Guide-based | The guide provides examples of excess permission, without a complete exception standard for necessity. |
| K8 Use conditions to restrict access further | Level 3 | Guide-based | Construct conditions implementing the intended access limitations. |

### Sensitive Values in Meta-Arguments — A

**Outcome: Insufficient evidence.** Home `G`, Sensitive Values in Meta-Arguments, H1–9 and “Correct pattern,” B1–21, QK.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **K9** Exclude sensitive values from `for_each` expressions and keys | Insufficient evidence; ceiling None established | Guide-based | QK prohibits sensitive values in the expression generally. The detailed rule focuses on keys, while its correct pattern derives values from a sensitive map. The acceptable expression boundary is unsettled. |
| K11 Use non-sensitive identifiers and confine sensitive value references to resource attributes in the described pattern | Level 3 | Guide-based | Construct a non-sensitive addressing structure and separate attribute access. |

### When to Use Ephemeral vs Sensitive — Terraform 1.10+ sensitive-value handling

**Outcome: Level 2.** Home `G`, When to Use Ephemeral vs Sensitive, H1–9 and Use Cases for Ephemeral Values, H1–9.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **K12** Select sensitive or ephemeral handling according to the required persistence behavior | Level 2 | Guide-based | Determine whether the value must be state-tracked or must avoid persistence. |
| **K13** Exclude ephemeral values from persisted resource arguments | Level 2 | Guide-based | Identify the persistence behavior of the consuming argument. |

### Earlier-version sensitive handling — older Terraform versions requiring equivalent protection

**Outcome: Insufficient evidence.** Home `G`, Use Cases for Ephemeral Values, final Note, B1.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| K14 Use `sensitive = true` in the stated earlier-version case | Level 2 | Guide-based | Identify version support and use the prescribed marking. |
| **K15** Implement additional state protection measures | Insufficient evidence; ceiling None established | Guide-based | The additional controls and their adequacy are unknown. |

### Sensitive Output Exposure in CLI — CI/CD accessing sensitive outputs

**Outcome: Insufficient evidence.** Home `G`, Sensitive Output Exposure in CLI → “CI/CD Security Implications,” B1–9 and “Best practices,” B1–6, QK.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| K18 Deliver sensitive values directly to consumers without intermediate logging | Level 3 | Guide-based | Construct a suitable consumer connection. |
| **K20** Prefer external secret managers for highly sensitive values | Insufficient evidence; ceiling None established | Guide-based | The additional high-sensitivity classification is undefined. |
| **K22** Restrict consideration of `nonsensitive()` to explicit need and understood implications | Insufficient evidence; ceiling None established | Guide-based | The source gives no acceptance standard for sufficient understanding of the implications. |

### Security Scanning — development workflow

**Outcome: Level 3.** Home `G`, Security Scanning, H1–3 and Recommended Tools, H1–10.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **K23** Integrate Terraform security scanning into development | Level 3 | Guide-based | Construct an integration using a suitable listed or otherwise supported development workflow. |

This general integration task does not establish a passing scan's substantive rules.

### Recommended Tools — new projects

**Outcome: Level 2.** Home `G`, Recommended Tools, final Note, B1.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **K24** Prefer Trivy for new-project Terraform scanning | Level 2 | Guide-based | Identify the project condition and select the recommended scanner. |

### Recommended Tools — existing `tfsec` workflows

**Outcome: Level 3.** Home `G`, Recommended Tools, final Note, B1.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **K25** Plan migration from `tfsec` to Trivy | Level 3 | Guide-based | Construct a transition plan for the existing integration. |

## Testing

### Module Tests — M

**Outcome: Insufficient evidence.** Home `G`, Module Tests, L714–720. See Test File Naming and Location for file rules, and T24 for the broader completion requirement.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| O18 Supply corresponding module tests | Level 3 | Guide-based | Construct tests for the module using the stated test location options. |
| O19 Cover valid and invalid inputs | Level 3 | Guide-based | Construct cases for both input classes. |
| **O20** Validate critical outputs | IE | Guide-based | The guide does not say which outputs are critical. The same assertions can also satisfy T24 when both apply. |

### Test File Naming — T

**Outcome: Level 2.** Home `G`, Test File Naming, H1–7, QT and `G`, Module Tests, H1–7.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T1** Use `.tftest.hcl` for Terraform tests | Level 2 | Guide-based | Identify Terraform test files and apply the specified extension. |

### Test File Location — T

**Outcome: Level 2.** Home `G`, Test File Location, H1–5 and “Alternative,” B1–13, QT.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T2** Prefer the module `tests/` directory, with the documented alongside-configuration alternative | Level 2 | Guide-based | Identify the relevant module and place its test files in a stated location. |

### Test Block Reference — T

**Outcome: Level 3.** Home `G`, Test Block Reference, H1–9, QT.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T3** Include at least one run scenario in every test file | Level 3 | Guide-based | Construct a run for the actual configuration. The minimum is fixed, while its scenario is open. |

### Test Assertions — T

**Outcome: Level 3.** Home `G`, Test Assertions, H1–5, Test Block Reference, H1–9 and QT.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T4** Include at least one assertion in each run | Level 3 | Guide-based | Construct an assertion expressing a testable condition for that run. |

The omitted example assertion does not establish an exception to the guide's mandatory assertion requirement.

### Testing Variable Validation — applicable validation rules

**Outcome: Level 3.** Home `G`, Testing Variable Validation, H1–5, What to Test, H1–8, QT and “Done” → Testing, H1–5.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T5** Test custom variable validation, including rejected and accepted input behavior | Level 3 | Guide-based | Construct cases that exercise the validation rules and their expected behavior. |

The completion requirement supplies an unqualified testing obligation when validation rules exist.

### Negative test cases — T, negative tests

**Outcome: Level 2.** Home QT, L172–174, supported by `G`, Testing Variable Validation, H1–16.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T6** Use `expect_failures` to identify expected failures | Level 2 | Guide-based | Identify the expected failing objects and express their references in the shown mechanism. |

### Mock Providers — unit testing without real infrastructure, Terraform 1.7+

**Outcome: Level 3.** Home `G`, Mock Providers, H1–7, QT.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T7** Use mock provider configurations for unit testing | Level 3 | Guide-based | Construct the mocks and required data responses for the subject under test. |

### Mock Providers — Terraform 1.6.x provider-dependent tests

**Outcome: Level 2.** Home `G`, Mock Providers, H1–5.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T8** Use real credentials or skip provider-dependent tests | Level 2 | Guide-based | Identify provider dependence and apply one of the expressly permitted treatments. |

### Unit Tests — unit-test work

**Outcome: Level 3.** Home `G`, Unit Tests, H1–9, QT.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T11** Test configuration logic rather than provider implementation behavior | Level 3 | Guide-based | Construct tests checking the configuration's intended logic. |

“Fast execution” is descriptive in this list and supplies no independent performance target.

### Integration Tests — integration-test work

**Outcome: Level 3.** Home `G`, Integration Tests, H1–10, QT.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T13** Exercise actual infrastructure behavior with valid credentials and real-resource creation and destruction | Level 3 | Guide-based | Construct the real-infrastructure integration scenario and its resource lifecycle. |

### Unit-test execution frequency — unit-test development

**Outcome: Insufficient evidence.** Home `G`, Integration Tests, “Best Practice,” B1.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T15** Run unit tests frequently during development | Insufficient evidence; ceiling None established | Guide-based | The execution frequency is unspecified. The supplied command does not resolve that criterion. |

### What to Test — T

**Outcome: Level 3.** Home `G`, What to Test, H1–19. Variable-validation coverage is recorded in T5.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T16** Cover computed values | Level 3 | Guide-based | Construct checks for the expected expression and local-value results. |
| **T17** Cover expected resource attributes | Level 3 | Guide-based | Construct resource configuration assertions. |
| **T18** Cover output values | Level 3 | Guide-based | Construct output assertions against expected results. |
| **T19** Cover module integration | Level 3 | Guide-based | Construct scenarios exercising interacting modules. |
| **T20** Cover boundary conditions | Level 3 | Guide-based | Construct edge cases for applicable configuration limits. |

### Critical-output testing — C, applicable outputs

**Outcome: Insufficient evidence.** Home `G`, “Done” → Testing, H1–5, supported by Module Tests, H1–7.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T24** Ensure critical outputs are tested for the completed change | Insufficient evidence; ceiling None established | Guide-based | The broader completion criterion does not identify which outputs are critical. |

Module Tests assigns overlapping coverage in O20. Existing tests can satisfy both requirements when both apply. Variable-validation coverage and a passing native test run are separate responsibilities.

### Older-version testing alternatives — pre-1.6 Terraform projects requiring tests

**Outcome: Insufficient evidence.** Home `G`, Testing with Terraform Test, H1–5.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **T25** Consider an external testing framework on older Terraform versions | Insufficient evidence; ceiling None established | Guide-based | The guide names an example but supplies no selection or assessment criterion, and the completion checklist still specifies the native test command. |

## Documentation and comments

### Module README Requirements — M

**Outcome: Insufficient evidence.** Home `G`, Module README Requirements, H1–9, with the README Template, H1–35, QO and QW. The listed properties jointly define the required README.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| W2 Describe what the module does | Level 3 | Guide-based | Compose a description of its responsibility. |
| **W3** Supply a minimal working usage example | Insufficient evidence; ceiling None established | Guide-based | The working-example requirement is identifiable. The additional minimality criterion is undefined. |
| W4 Document Terraform and provider version requirements | Level 3 | Guide-based | Assemble a requirements presentation from actual constraints. |
| W5 Document all inputs with descriptions | Level 3 | Guide-based | Construct a complete input presentation. Optional generation is not established as sufficient for every required property. |
| W6 Document all outputs with descriptions | Level 3 | Guide-based | Construct a complete output presentation. |

### Module documentation maintenance — C, applicable module changes

**Outcome: Level 3.** Home `G`, “Done” → Documentation, H1–6.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **W7** Update the applicable module README for the change | Level 3 | Guide-based | Revise the relevant module information to reflect the change. |

### Inline Comment Conventions — A

**Outcome: Level 3.** Home `G`, Inline Comment Conventions, H1–3, QW.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **W8** Explain the reason for code through inline comments | Level 3 | Guide-based | Compose explanations of the underlying purpose or rationale. |

### TODO Comment Format — A, TODO comments

**Outcome: Insufficient evidence.** Home `G`, TODO Comment Format, H1–8, QW.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **W9** Use the standardized TODO attribution format | Insufficient evidence; ceiling None established | Guide-based | QW specifies a username. The standardized examples also show a team identifier. The permissible attribution set is unsettled. |
| **W10** Include context for each TODO | Insufficient evidence; ceiling None established | Guide-based | Required context and adequacy are unspecified. |

### Terraform Registry Documentation URLs — A, comment-based Registry references

**Outcome: Insufficient evidence.** Home `G`, Terraform Registry Documentation URLs, H1–11, QW.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| W11 Use `latest` in the specified provider or module version-segment position | Level 2 | Guide-based | Locate navigation comments, distinguish URL types, replace the version segment and preserve the remainder. |
| W12 Preserve intentionally pinned executable configuration | Level 2 | Guide-based | Distinguish executable references and lock entries from navigation comments. |
| **W13** Limit pinned documentation-comment examples to clearly labeled non-compliant demonstrations | Insufficient evidence; ceiling None established | Guide-based | The guide supplies examples but no complete standard for the clarity of the required label. |

### Error Message Best Practices — validation, precondition, postcondition and assertion messages

**Outcome: Insufficient evidence.** Home `G`, Error Message Best Practices, H1–11, QW.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| W14 Explain how the user can fix the failure | Level 3 | Guide-based | Compose the applicable corrective instruction. The guide defines actionability through the required corrective content. |
| **W15** Include the actual failed value when possible | Insufficient evidence; ceiling None established | Guide-based | “When possible” has no feasibility threshold, so the complete acceptance boundary is not established. |
| W16 Reference acceptable options or ranges | Level 3 | Guide-based | Express the relevant accepted values or conditions in the message. |

### Common Anti-Patterns to Avoid — A

**Outcome: Insufficient evidence.** Home `G`, Common Anti-Patterns to Avoid, H1–16. Repeated secret, targeting, dependency, iteration, IAM, state and default rules are recorded in their detailed skills.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| W18 Document expected failures when using `try()` | Level 3 | Guide-based | Explain which failures the fallback is intended to handle. |
| **W19** Assess whether explicit null checks should be used | Insufficient evidence; ceiling None established | Guide-based | The comparison and selection standard is absent. |
| **W20** Extract overly complex resource expressions into descriptively named locals | Insufficient evidence; ceiling None established | Guide-based | Both the complexity trigger and descriptive-name standard are unsettled. |

## Change workflow, checks and delivery

### Local change workflow — C

**Outcome: Insufficient evidence.**

**Grouping basis.** `G`, Pre-commit Discipline for Terraform → Workflow, H1–10, assigns the ordered sequence. The earlier terraform fmt Compliance skill gives the guide-wide C1 result. Run `terraform fmt -recursive` at the prescribed local workflow step. `G`, “Done” → Code Quality, H1–6 and Version Control, H1–5 assign independent acceptance requirements for the same change. The explicit workflow links formatting, validation, hook execution, automatic-fix review, commit and push.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **C2** Make the code pass `terraform validate` | Insufficient evidence; ceiling None established | CI-only | The guide assigns the pass result in `Workflow`, H1–10 and `Code Quality`, H1–6. The [supplied HashiCorp reference](https://developer.hashicorp.com/terraform/cli/commands/validate) establishes syntax and internal consistency, initialization and installed dependencies. It establishes neither all validation rules nor a complete diagnostic-to-repair mapping. Optional diagnostic detail cannot supply that evidence. |
| **C3** Make TFLint pass without errors | Insufficient evidence; ceiling None established | Mixed | `G`, Code Quality, H1–6 assigns passing. TFLint Configuration, H1–12 describes guide-level naming, documentation and type criteria. The actual preset, enabled plugin rules and project configuration are unavailable. |
| **C4** Make the pre-commit hooks pass | Insufficient evidence; ceiling None established | CI-only | The guide assigns the pass result. The actual hook set and check definitions are unavailable, so the substantive pass criteria cannot be assessed. |
| C5 Review all automatic fixes | Level 2 | Guide-based | Identify the changes made by hooks and inspect them. `G`, Workflow, H1–10 |
| C6 Commit all changes, including automatic fixes | Level 2 | Guide-based | Identify the complete change and supply the Git operation. `G`, Workflow, H1–10 and Version Control, H1–5 |
| **C7** Use descriptive commit messages | Insufficient evidence; ceiling None established | Guide-based | No standard for descriptiveness. `G`, “Done” → Version Control, H1–5 |
| C8 Push to the configured Git remote | Level 2 | Guide-based | Retrieve the configured destination and supply the Git operation. `G`, Workflow, H1–10 |

For C2 and C4, simply running the commands is insufficient to meet the assigned pass results. No separate run-only rating is added. The local steps remain mandatory even where CI performs similar checks.

### Terraform test completion — C, applicable native Terraform testing

**Outcome: Insufficient evidence.** Assignment home `G`, “Done” → Testing, H1–5. Command support comes from Running Tests → Basic Test Execution, H1–13.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **C9** Make `terraform test` pass | Insufficient evidence; ceiling None established | CI-only | The guide assigns the pass result, but actual test definitions and reports are unavailable. The substantive pass criteria cannot be assessed. |

### Security scan completion — C, configured scanning

**Outcome: Insufficient evidence.** Assignment home `G`, “Done” → Security, H1–6.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **C10** Make the configured security scan pass | Insufficient evidence; ceiling None established | CI-only | `G`, Security Scanning and Recommended Tools, H1–10 identify possible scanners. The selected scanner, policies, configured thresholds, exceptions, results and substantive rules are unavailable. |

### Terraform CI completion — C, adopting-project CI

**Outcome: Insufficient evidence.** Assignment home `G`, “Done” → CI/CD, H1–4, with CI Workflow Integration, H1–12.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PL8** For a completed change, ensure the plan output was reviewed and no unexpected changes remain | Insufficient evidence; ceiling None established | Guide-based | `G`, “Done” → CI/CD, H1–4, and Reviewing Plan Output, H1–21. The broader acceptance standard extends beyond the supplied symbols and examples; this completion check may rely on the pre-apply review and does not require another review run. |
| **C11** Make the applicable Terraform CI pipeline pass | Insufficient evidence; ceiling None established | CI-only | The guide assigns the pass result, but the adopting-project pipeline definition and passing rules are unavailable. The substantive pass criteria cannot be assessed. |

PL1–PL6 remain the detailed pre-apply operations. The `Done` → `CI/CD` checklist requires the same review result for completion; it does not require another review run.

### Pre-commit Discipline for Terraform — adopting Terraform pre-commit configuration

**Outcome: Level 3.** Home `G`, Pre-commit Discipline for Terraform, H1–10.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PC1** Include a Terraform formatting hook | Level 3 | Guide-based | Construct the hook integration for the repository. |
| **PC2** Include Terraform validation | Level 3 | Guide-based | Construct the validation integration. |
| **PC3** Include TFLint | Level 3 | Guide-based | Construct the lint integration. |
| **PC4** Include the recommended optional security scan | Level 3 | Guide-based | Integrate a scanner into the pre-commit workflow when adopting that surface. |

The guide's examples supply possible configurations. They do not establish that the illustrated collection satisfies every platform and repository condition.

### Cross-platform Hook Execution — repositories supporting native Windows or PowerShell contributors

**Outcome: Level 3.** Home `G`, Cross-platform Hook Execution, H1–7, QC and `G`, Pre-commit Integration Example (POSIX-compatible Shell), H1–3.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PC5** Provide cross-platform Terraform hook execution | Level 3 | Guide-based | Construct execution that supports the required native environment. |
| **PC7** Prefer repository-local hooks or wrappers using an existing validation runtime | Level 3 | Guide-based | Construct the integration in the appropriate existing runtime. |

### Cross-platform Hook Execution — using wrappers

**Outcome: Insufficient evidence.** Home `G`, Cross-platform Hook Execution, H3–5.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| PC8 Invoke tools with shell execution disabled | Level 2 | Guide-based | Retrieve and apply the fixed invocation setting. |
| PC9 Resolve executables through `PATH` | Level 2 | Guide-based | Use the required resolution mechanism. |
| **PC10** Fail with clear installation guidance when tools are missing | Insufficient evidence; ceiling None established | Guide-based | The trigger is fixed. The clarity of acceptable installation guidance is undefined. |

### Third-party hook documentation — using shell-dependent third-party hook collections

**Outcome: Level 3.** Home `G`, Cross-platform Hook Execution, H7.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PC11** Explicitly document the supported Windows shell and Git Bash or WSL assumptions | Level 3 | Guide-based | Compose an account of the supported execution environment. |

### TFLint Configuration — adopting the template

**Outcome: Level 3.** Home `G`, TFLint Configuration, H1–13.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PC13** Customize the configuration for the project's provider requirements | Level 3 | Guide-based | Construct the required configuration using the listed plugin and convention information. |

### TFLint provider-plugin verification — enabling provider-specific plugins

**Outcome: Level 2.** Home `G`, TFLint Configuration, final Note, B1, directing readers to the [TFLint Ruleset Registry](https://github.com/terraform-linters).

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **PC15** Verify use of current stable plugin versions | Level 2 | Guide-based | Locate the applicable ruleset and extract the current stable version. The actual current version is unknown in this assessment. |

### CI Workflow Integration — adopting Terraform CI

**Outcome: Level 3.** Home `G`, CI Workflow Integration, H1–12. The guide establishes a shared workflow with explicit job ordering.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **CI1** Implement automatic Terraform enforcement in the selected CI host | Level 3 | Guide-based | Construct the host-appropriate pipeline and definition location. |
| **CI2** Include recursive format checking | Level 3 | Guide-based | Integrate the supplied check command into the pipeline. |
| **CI3** Initialize and validate every Terraform directory | Level 3 | Guide-based | Construct directory discovery and ordered initialization and validation. |
| **CI4** Run TFLint using the repository configuration | Level 3 | Guide-based | Connect lint execution to the required configuration. |
| **CI5** Run Terraform tests in directories containing test files | Level 3 | Guide-based | Construct the directory-selection and test execution steps. |
| **CI6** Enforce format-before-validation and validation-before-lint-and-test ordering | Level 3 | Guide-based | Build host-specific dependencies or equivalent gates. |

These are reader-assigned pipeline construction results. Their substantive integration criteria are supplied by the guide. They do not inherit the unrelated style-guide repository CI definitions.

## Exceptions and governance

### Scope Exceptions & Deviations from Standards — recording deviations

**Outcome: Level 3.** Home `G`, Scope Exceptions & Deviations from Standards, H1–13, with Applicability and Precedence, L14–20.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **DV4** Record a business, technical or organizational justification | Level 3 | Guide-based | Compose the specified kind of explanation of the deviation. |

The listed justification categories constrain what explanation must be provided. They do not authorize the reader to establish a new approval standard.

### Repository-wide governance — proposals affecting broader requirements

**Outcome: Insufficient evidence.** Home `G`, Scope Exceptions & Deviations from Standards, H1–3.

| Task (statement and result) | Outcome and ceiling | Evidence, basis, and citations | Remaining contribution or gap |
| --- | --- | --- | --- |
| **DV8** Follow the adopting repository's governance and authorization process | Insufficient evidence; ceiling None established | Guide-based | Its required steps, authorities, decisions and acceptance conditions are unknown. |

## Placement uncertainty and material scope conflicts

V8, S10 and S12 each have two detailed candidate homes with no stated priority. The tasks are Level 2. Each standalone receiving group would be Level 2 if placement were settled. The Quick Reference repeats these requirements with scope tags (G L26–35), and Done checks completion (G L4403–4424). Neither adds a competing home under rubric §6.2.

| Unresolved task | Outcome | Evidence and candidate placements |
| --- | --- | --- |
| V8 Mark variables containing sensitive data with `sensitive = true` | Level 2 | `G`, Sensitive Variable Marking, L890–904 and Sensitive Marking Requirements, L3457–3466. Guide-based. Match sensitive-variable declarations to `sensitive = true`. The two detailed units are candidates. QV L77 repeats the marking rule. Done → Documentation L4418 checks it. |
| S10 Ensure state is encrypted at rest | Level 2 | Guide-based. `G`, State Encryption, L2217–2235, and State Security → Requirements, L3481, independently assign backend encryption. QS L128, QK L157 and Done → Security L4424 repeat the requirement. Remote Backend Configuration, L2014, repeats at-rest encryption for team backends. Check the backend and enable encryption where it is not automatic. See S20 for the separate customer-managed-key task. |
| S12 Prevent local state use in production | Level 2 | Guide-based. `G`, No Local State in Production, L2258–2265, and State Security → Requirements, L3483, are candidates. QS L130 repeats the prohibition. Recognize production and exclude local state. B1 separately records the unsettled bootstrap application. |

The candidate groups stay separate. S10 concerns backend configuration, S12 production and S5 access to state files.

The separate sensitive-output task has a stable home under `Sensitive Output Marking`: the example in `Sensitive Marking Requirements` illustrates outputs containing secrets, but does not define the complete sensitive-data result.

Several substantive conflicts remain within established tasks:

- V6 concerns incompatible default requirements for an optional sensitive variable.
- R1 and R3 concern ordering conflicts with a specifically designated compliant example.
- PR2 concerns overlapping version-constraint forms. VU3 concerns the required Terraform-only lock update method.
- B1 concerns temporary local bootstrap state in a production context.
- K9 concerns the breadth of sensitive-value restrictions.

Their task criteria remain unsettled. They supply no numeric ceilings through hypothetical conflict resolutions.

## Interpretation Notes

| Level | Kind of contribution | What remains for the reader |
| --- | --- | --- |
| 1 | Execute specified operations | Carry out fully specified mechanical steps, including a choice among complete alternatives that sources declare equally acceptable. |
| 2 | Retrieve or apply rules | Locate or classify cases, retrieve or recall fixed facts, and apply stated rules. |
| 3 | Construct under fixed criteria | Produce a result whose form is open while sources settle its acceptance criteria. |
| 4 | Set or reconcile criteria | Decide an acceptance criterion only when current sources affirmatively delegate it. Missing or ambiguous criteria mean Insufficient evidence when they could change the result, acceptable-result set, or reader contribution; they never establish delegation. |

See the [level definitions](reader-skill-rating-scale.md#7-numeric-levels).

- **Insufficient evidence** means the sources cannot establish one level. A ceiling is the highest level still possible under that evidence. **Excluded** means the work is outside the assessed audience or assignment. An unused level is expected when no assigned task needs it. An unresolved task has uncertain applicability, home, or result boundaries. An assigned task with a settled home can still lack the criteria needed to rate it.
- **Skill rating:** Apply Section 8.3. A workflow/group case with no required member task, no affecting ordinary unresolved task, and no applicable supported placement or combination has no conditional outcome or evidence gap and is excluded from unconditional outcome comparison; do not apply derivation step 1 to it. If no required member exists but an affecting supported placement or combination can change the group, the case is not empty: report Insufficient evidence due to the unresolved placement and do not calculate M from an empty member set. When one or more required member tasks exist but none has a numeric level, rate that applicable skill outcome Insufficient evidence.

  Otherwise, let *M* be the highest numeric member-task level. For a member task with Insufficient evidence, its upper bound is its ceiling, if any. For affecting ordinary unresolved tasks, consider jointly compatible placements and transitive combinations under each reading. In each resulting group, take the highest task level or ceiling; the skill's upper bound is the highest across readings. An affecting task with no level or ceiling under a compatible reading, or a material scope contradiction or materially unknown scope under Section 4.2, gives no upper bound. If *M* is 4, rate the skill Level 4 and list every member task with Insufficient evidence and every affecting unresolved task as evidence gaps. If *M* is below 4, rate the skill Level *M* only when every member task without a numeric level and every affecting unresolved task has an upper bound no higher than *M*; otherwise rate it Insufficient evidence.

  For partition uncertainty, calculate conditional skill and candidate-group outcomes separately within each recorded complete partition. Within each partition, skip only empty workflow/group cases as defined in Section 8.3. If no required member exists but an affecting supported placement or combination can change the group, report Insufficient evidence due to that unresolved placement and do not calculate M from an empty member set. For conditional outcomes by workflow, use only task outcomes, ceilings, and supported placements from readings compatible with that workflow; preserve the cross-workflow Section 7.8 task outcome separately. Apply Section 8.3 steps 1–5 to each nonempty group/workflow case, including step 1 when required members exist but none is numeric. Then determine an unconditional skill outcome from the defined conditional results and every remaining applicable possibility under Section 6.3. Do not reapply those steps to task outcomes collapsed across partitions.

  Determine identity from established member tasks across those partitions; hypothetical ordinary unresolved placements affect outcomes under Section 8.3 but do not change published membership. Publish no skill row unless its name, home units, applicability, and complete established member-task set are established across every remaining task-partition possibility. For an established skill, publish a numeric level only when every remaining applicable possibility establishes the same outcome; otherwise publish Insufficient evidence, show supported outcomes by recorded partition, and state what remains unknown. List determining tasks and evidence gaps under Section 8.3.
- Ratings describe assigned work for the stated conditions. They do not measure a person's ability, seniority or worth, or predict task difficulty, effort, duration or risk. Equal levels can describe different tasks. Do not aggregate, average, rank or compare ratings across skills, profiles, repositories or domains.
