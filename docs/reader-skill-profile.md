<!-- markdownlint-disable MD013 -->

# Reader Profile: Terraform Writing Style

## Metadata

- **Status:** Active
- **Owner:** Repository Maintainers
- **Last Updated:** 2026-12-20
- **Scope:** Expected reader contribution when authoring Terraform code and performing the supporting documentation, validation, deployment, and state operations that the guide assigns to those authors.

## Profile Scope

- **Rubric:** [Reader Capability Rubric for Technical Style Guides](reader-skill-rating-scale.md), Version 1.0.20261220.0. Canonical path PSStyleGuide/docs/reader-skill-rating-scale.md. SHA-256 `6961D98089BBA10B1EB48F1DD618D1BB636F42A4D8DD1BC04CBB7D9A612F0133`.
- **Guide sources:** [Terraform Writing Style](../STYLE_GUIDE.md). Line citations identify the guide at the source revision below.
- **Incorporated external sources:** [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) defines guide keywords under **Keywords** (22–24). Major upgrades require review of the official version-specific Terraform upgrade guide (**Version Upgrade Requirements**, 222–229); the pinned guide does not supply its title, URL, or applicable version. Provider-specific TFLint plugin versions come from the [TFLint Ruleset Registry](https://github.com/terraform-linters) (**TFLint Configuration**, 4374–4386).
- **Source revision:** Commit `48bcb8166d9e451fb03c06c6e763a23aa0e77d3e`, tree `79ccb6b5d226979f13d0f07052644c8beee7d603`.
- **Reader audience:** A typical human author applying the guide to covered Terraform changes in an adopting project. The guide also addresses large language models (LLMs) in its Quick Reference Checklist and Code Authoring Guidelines; this profile is limited to human readers and does not rate LLM capability. See `S`, lines 7–35, 28, and 184–195.
- **Audience interpretations considered:** Minimal baseline only. The profile includes operations assigned to a human author. It does not assign another person’s custody or approval authority to the reader; obtaining or checking required authorization remains included. See S, State Backup and Recovery, and Scope Exceptions & Deviations from Standards.
- **Applies:** Covered Terraform files include `.tf`, `.tfvars`, `.tftest.hcl`, `.tf.json`, `.tftpl`, and `.tfbackend`. Apply the relevant scope tags and explicit conditions. Optional tools and surfaces apply with adoption or use as stated. Adopting-repository requirements remain in force. See `S`, lines 7–35.
- **Shared baseline:** Minimal baseline. The guide establishes no whole-audience Terraform prerequisite. This baseline covers reading the guide, editing covered files, using a spelled-out command and viewing its output, and following an explicit reference. Authoring configuration or knowing how to interpret a Terraform plan is assessed through the applicable task.
- **Permitted lookups:** Default: available guide sources. Default: assigned or visible check output. Default: public official docs and built-in help for guide-named languages, formats, and tools. Supplied project inputs/requirements are task inputs. Explicit permissions: lock-task CI platforms and TFLint registry versions. See `S`, lines 184–195, 3111–3133, and 4374–4386.
- **Lookups not permitted:** None stated.
- **Mandatory methods and workflow constraints:** Run prescribed checks and review auto-fixes before commit; review plans before apply. Follow scoped refactor, import, backup, and bootstrap workflows. Backend and lock-file changes follow the guide's authorization and trigger rules. See `S`, lines 184–195, 1878–1987, 2105–2200, 2710–2754, 2935–2956, 3111–3133, and 4325–4355.

Guide sections: [Quick Reference Checklist](../STYLE_GUIDE.md#quick-reference-checklist), [Resource Configuration](../STYLE_GUIDE.md#resource-configuration), [Module Design](../STYLE_GUIDE.md#module-design), [State Management](../STYLE_GUIDE.md#state-management), [Testing with Terraform Test](../STYLE_GUIDE.md#testing-with-terraform-test), and [Pre-commit Discipline for Terraform](../STYLE_GUIDE.md#pre-commit-discipline-for-terraform).

Validation tasks in this profile arise from S and apply to authors in adopting Terraform projects.

## Skills

**Notation:** L1–L4 are rubric levels; IE means Insufficient evidence; IE/— means no ceiling; IE/Ln means a ceiling of Level n. S = the repository-local STYLE_GUIDE.md, with each citation naming an exact heading or stable line range; G = guide-based, C = CI-only, M = mixed. G alone uses the Grouping basis; G: S/ names additional guide sections. T numbers are local to a skill. U numbers identify entries under Unresolved Tasks and Task Sets.

Task evidence below shows rating-determining tasks and tasks with evidence gaps. The complete in-scope task inventories remain in the private source assessments; routine lower-level tasks are not repeated here. Testing skills whose membership or applicability varies by reading are recorded only under U2, not as stable skill rows.

| Group | Skill | Applicability conditions | Grouping basis | Skill rating | Determining tasks | Evidence gaps |
| --- | --- | --- | --- | --- | --- | --- |
| 2.1 Authoring, versions and formatting | [Code Authoring Guidelines (Quick Reference)](#skill-code-authoring-guidelines-quick-reference) | Profile scope | S | IE/— | T1–T3 | T1–T3 |
| 2.1 Authoring, versions and formatting | [Terraform Version Requirements](#skill-terraform-version-requirements) | Older-version adoption | S | L2 | T1 | None |
| 2.1 Authoring, versions and formatting | [Version Upgrade Requirements](#skill-version-upgrade-requirements) | Terraform upgrades | S | IE/— | T1–T3 | T1–T3 |
| 2.1 Authoring, versions and formatting | [Version Upgrade Requirements — major upgrades](#skill-version-upgrade-requirements--major-upgrades) | Major Terraform upgrades | S | L2 | T1 | None |
| 2.1 Authoring, versions and formatting | [terraform fmt Compliance](#skill-terraform-fmt-compliance) | Profile scope | S | L1 | T1 | None |
| 2.1 Authoring, versions and formatting | [Indentation Rules](#skill-indentation-rules) | Profile scope | S | IE/— | T3 | T1–T3 |
| 2.1 Authoring, versions and formatting | [File Encoding](#skill-file-encoding) | Profile scope | S | L1 | T1 | None |
| 2.1 Authoring, versions and formatting | [File Endings](#skill-file-endings) | Profile scope | S | L1 | T1 | None |
| 2.1 Authoring, versions and formatting | [Line Length](#skill-line-length) | Profile scope | S | IE/— | T1 | T1 |
| 2.1 Authoring, versions and formatting | [Blank Lines](#skill-blank-lines) | Profile scope | S | IE/— | T1–T2 | T1–T2 |
| 2.1 Authoring, versions and formatting | [Comment Style](#skill-comment-style) | Profile scope | S | IE/— | T1 | T1, U1.1, U1.2 |
| 2.2 Naming and file organization | [Resource Naming](#skill-resource-naming) | Profile scope | S | IE/— | T1 | T1 |
| 2.2 Naming and file organization | [Variable Naming](#skill-variable-naming) | Profile scope | S | IE/— | T1 | T1 |
| 2.2 Naming and file organization | [Output Naming](#skill-output-naming) | Profile scope | S | L3 | T1 | None |
| 2.2 Naming and file organization | [Module Naming](#skill-module-naming) | Module | S | L2 | T1 | None |
| 2.2 Naming and file organization | [Data Source Naming](#skill-data-source-naming) | Profile scope | S | L3 | T1 | None |
| 2.2 Naming and file organization | [Local Value Naming](#skill-local-value-naming) | Profile scope | S | IE/— | T1 | T1 |
| 2.2 Naming and file organization | [Boolean Naming Patterns](#skill-boolean-naming-patterns) | Profile scope | S | L2 | T1 | None |
| 2.2 Naming and file organization | [Globally Unique Resource Names](#skill-globally-unique-resource-names) | All, where global uniqueness applies | S | IE/— | T1 | T1 |
| 2.2 Naming and file organization | [Recommended Patterns](#skill-recommended-patterns) | Adoption of `random_id` naming | S | L3 | T1 | None |
| 2.2 Naming and file organization | [File Organization (Quick Reference)](#skill-file-organization-quick-reference) | Profile scope | S | L2 | T1–T3 | None |
| 2.2 Naming and file organization | [Provider Configuration File](#skill-provider-configuration-file) | Root | S | L3 | T1 | None |
| 2.2 Naming and file organization | [Backend Configuration](#skill-backend-configuration) | Root | S | L3 | T1 | None |
| 2.2 Naming and file organization | [Partial Backend Configuration](#skill-partial-backend-configuration) | Root using partial configuration | S | L3 | T1 | None |
| 2.2 Naming and file organization | [Variable File Naming Conventions](#skill-variable-file-naming-conventions) | `.tfvars` use | S | L2 | T1 | None |
| 2.2 Naming and file organization | [Content Guidelines](#skill-content-guidelines) | `.tfvars` use | S | IE/— | T1 | T1 |
| 2.2 Naming and file organization | [Version Control Guidelines](#skill-version-control-guidelines) | `.tfvars` use | S | L3 | T1 | None |
| 2.2 Naming and file organization | [Terraform Cloud Variable Precedence](#skill-terraform-cloud-variable-precedence) | Terraform Cloud or Enterprise variable management | S | L3 | T1 | None |
| 2.2 Naming and file organization | [Module Directory Structure](#skill-module-directory-structure) | Module | S | L2 | T1 | None |
| 2.2 Naming and file organization | [Module Examples](#skill-module-examples) | Module | S | IE/— | T1 | T1 |
| 2.2 Naming and file organization | [Template Files (.tftpl)](#skill-template-files-tftpl) | Projects using templates | S | L3 | T1 | None |
| 2.3 Variables, outputs and continuous validation | [Variable Documentation Requirements](#skill-variable-documentation-requirements) | Profile scope | S | IE/— | T1 | T1 |
| 2.3 Variables, outputs and continuous validation | [Variable Type Constraints](#skill-variable-type-constraints) | Profile scope | S | L3 | T1 | None |
| 2.3 Variables, outputs and continuous validation | [Variable Defaults](#skill-variable-defaults) | Profile scope | S | IE/— | T1 | T1 |
| 2.3 Variables, outputs and continuous validation | [Variable Validation](#skill-variable-validation) | Profile scope | S | L3 | T1 | None |
| 2.3 Variables, outputs and continuous validation | [Output Documentation Requirements](#skill-output-documentation-requirements) | Profile scope | S | L3 | T1 | None |
| 2.3 Variables, outputs and continuous validation | [Sensitive Output Marking](#skill-sensitive-output-marking) | Profile scope | S | L2 | T1 | None |
| 2.3 Variables, outputs and continuous validation | [Nullable Variables](#skill-nullable-variables) | Terraform 1.1+ configurations, including variables without an explicit `nullable` attribute | S | L2 | T1 | None |
| 2.3 Variables, outputs and continuous validation | [Defensive Attribute Access with try()](#skill-defensive-attribute-access-with-try) | Profile scope | S | L3 | T1 | None |
| 2.3 Variables, outputs and continuous validation | [Common Anti-Patterns to Avoid — defensive access](#skill-common-anti-patterns-to-avoid--defensive-access) | Use of `try()` | S | IE/— | T1 | T1 |
| 2.3 Variables, outputs and continuous validation | [When to Use check Blocks](#skill-when-to-use-check-blocks) | Projects using `check` blocks | S | L3 | T1 | None |
| 2.3 Variables, outputs and continuous validation | [When to Use check Blocks — runtime validation](#skill-when-to-use-check-blocks--runtime-validation) | Runtime health or external dependency validation undertaken | S | L3 | T1 | None |
| 2.3 Variables, outputs and continuous validation | [Best Practices — check blocks](#skill-best-practices--check-blocks) | Modules using `check` blocks | S | IE/— | T1 | T1 |
| 2.3 Variables, outputs and continuous validation | [Best Practices — assertions](#skill-best-practices--assertions) | Projects using `check` blocks | S | IE/— | T1–T3 | T1–T3 |
| 2.4 Resource configuration | [Meta-Argument Ordering](#skill-meta-argument-ordering) | Profile scope | S | IE/— | T1 | T1, U1.4 |
| 2.4 Resource configuration | [Argument Ordering](#skill-argument-ordering) | Profile scope | S | IE/— | T1–T2 | T1–T2, U1.4 |
| 2.4 Resource configuration | [Nested Block Placement](#skill-nested-block-placement) | Profile scope | S | IE/— | T1 | T1 |
| 2.4 Resource configuration | [Required Tags](#skill-required-tags) | All taggable resources | S | IE/— | T1 | T1, U5 |
| 2.4 Resource configuration | [Default Tags Configuration](#skill-default-tags-configuration) | Root | S | L3 | T1 | None |
| 2.4 Resource configuration | [Local Tags Pattern](#skill-local-tags-pattern) | Profile scope | S | L3 | T1 | None |
| 2.4 Resource configuration | [Local Tags Pattern — Azure](#skill-local-tags-pattern--azure) | Azure projects | S | L3 | T1 | None |
| 2.4 Resource configuration | [Local Tags Pattern — GCP](#skill-local-tags-pattern--gcp) | GCP configurations requiring consistent lowercase enforcement | S | IE/— | U5 | U5 |
| 2.4 Resource configuration | [Local Tags Pattern — GCP label syntax](#skill-local-tags-pattern--gcp-label-syntax) | GCP label use | S | L2 | T1 | None |
| 2.4 Resource configuration | [Resource Preconditions](#skill-resource-preconditions) | Terraform 1.2+ resource configurations | S | L3 | T1 | None |
| 2.4 Resource configuration | [Resource Postconditions](#skill-resource-postconditions) | Terraform 1.2+ resource configurations | S | L3 | T1 | None |
| 2.4 Resource configuration | [When to Use Each Option](#skill-when-to-use-each-option) | All, subject to supported lifecycle features | S | IE/— | T1 | T1 |
| 2.4 Resource configuration | [Common Use Cases — resource timeouts](#skill-common-use-cases--resource-timeouts) | Custom timeouts undertaken | S | IE/— | T1 | T1 |
| 2.4 Resource configuration | [When depends_on is Appropriate](#skill-when-depends_on-is-appropriate) | Profile scope | S | L2 | T1 | None |
| 2.4 Resource configuration | [Module-Level depends_on](#skill-module-level-depends_on) | Configurations calling modules | S | IE/— | T1 | T1 |
| 2.4 Resource configuration | [for_each vs count](#skill-for_each-vs-count) | Multiple-instance or conditional resource creation | S | IE/— | T1 | T1 |
| 2.4 Resource configuration | [Conditional Resource Creation](#skill-conditional-resource-creation) | Conditional creation using `count` | S | L3 | T1 | None |
| 2.4 Resource configuration | [Dynamic Blocks](#skill-dynamic-blocks) | Profile scope | S | IE/— | T1 | T1 |
| 2.4 Resource configuration | [The terraform_data Resource](#skill-the-terraform_data-resource) | Terraform 1.4+ configurations using the described replacement pattern | S | L2 | T1 | None |
| 2.4 Resource configuration | [Common Anti-Patterns to Avoid — resource expressions](#skill-common-anti-patterns-to-avoid--resource-expressions) | Profile scope | S | IE/— | T1 | T1 |
| 2.5 Reusable modules and versioning | [Single Responsibility](#skill-single-responsibility) | Module | S | IE/— | T1–T2 | T1–T2 |
| 2.5 Reusable modules and versioning | [Module Version Constraints](#skill-module-version-constraints) | Module | S | L3 | T1 | None |
| 2.5 Reusable modules and versioning | [Module Interface Design](#skill-module-interface-design) | Module | S | IE/— | T1–T2 | T1–T2 |
| 2.5 Reusable modules and versioning | [Minimal Required Inputs](#skill-minimal-required-inputs) | Module | S | IE/— | T1–T2 | T1–T2 |
| 2.5 Reusable modules and versioning | [Complex Input Types](#skill-complex-input-types) | Module | S | IE/— | T1–T2 | T1–T2 |
| 2.5 Reusable modules and versioning | [Module Output Design](#skill-module-output-design) | Module | S | L3 | T1 | None |
| 2.5 Reusable modules and versioning | [Module Versioning](#skill-module-versioning) | Published modules | S | L2 | T1 | None |
| 2.5 Reusable modules and versioning | [Module Versioning — root consumers](#skill-module-versioning--root-consumers) | Root calling versioned modules | S | L3 | T1 | None |
| 2.6 Refactoring | [Refactoring with Moved Blocks](#skill-refactoring-with-moved-blocks) | Resource renaming or applicable restructuring, Terraform 1.1+ | S | IE/— | T1 | T1 |
| 2.6 Refactoring | [Importing Resources with Import Blocks](#skill-importing-resources-with-import-blocks) | Importing existing infrastructure, Terraform 1.5+ | S | IE/— | T1 | T1 |
| 2.6 Refactoring | [Removing Resources from State with Removed Blocks](#skill-removing-resources-from-state-with-removed-blocks) | Ceasing management, Terraform 1.7+ | S | IE/— | T1 | T1 |
| 2.6 Refactoring | [State Manipulation Commands](#skill-state-manipulation-commands) | Profile scope | S | L2 | T1 | None |
| 2.6 Refactoring | [State Manipulation Commands — exceptional use](#skill-state-manipulation-commands--exceptional-use) | Direct manipulation undertaken | S | IE/— | T1–T3 | T1–T3 |
| 2.7 Backend, state protection and environment separation | [Remote Backend Configuration](#skill-remote-backend-configuration) | Root | S | IE/— | T1 | T1 |
| 2.7 Backend, state protection and environment separation | [Terraform Cloud, Enterprise, and Alternative Backends](#skill-terraform-cloud-enterprise-and-alternative-backends) | Root using alternative orchestration-managed state | S | L3 | T1 | None |
| 2.7 Backend, state protection and environment separation | [Terraform Cloud Workspace Configuration](#skill-terraform-cloud-workspace-configuration) | Terraform Cloud workspace selection | S | L3 | T1 | None |
| 2.7 Backend, state protection and environment separation | [Bootstrap Best Practices](#skill-bootstrap-best-practices) | Root creating state storage | S | L3 | T1 | None |
| 2.7 Backend, state protection and environment separation | [State Encryption](#skill-state-encryption) | Root using a backend requiring reader configuration | S | L2 | T1 | None |
| 2.7 Backend, state protection and environment separation | [State Encryption — customer-managed keys](#skill-state-encryption--customer-managed-keys) | Applicable Azure Storage or GCS configurations | S | L3 | T1 | None |
| 2.7 Backend, state protection and environment separation | [State Locking](#skill-state-locking) | Root using a backend requiring reader configuration | S | L2 | T1 | None |
| 2.7 Backend, state protection and environment separation | [No Local State in Production](#skill-no-local-state-in-production) | Production | S | L2 | T1 | None |
| 2.7 Backend, state protection and environment separation | [State File Exclusion](#skill-state-file-exclusion) | Profile scope | S | L2 | T1 | None |
| 2.7 Backend, state protection and environment separation | [State Management (Quick Reference) — manual edits](#skill-state-management-quick-reference--manual-edits) | Profile scope | S | L2 | T1 | None |
| 2.7 Backend, state protection and environment separation | [State File Organization](#skill-state-file-organization) | Remote state storage | S | L3 | T1 | None |
| 2.7 Backend, state protection and environment separation | [State Versioning Requirements](#skill-state-versioning-requirements) | Root, production state storage | S | IE/— | T2 | T2 |
| 2.7 Backend, state protection and environment separation | [State Backup Strategies](#skill-state-backup-strategies) | AWS S3 state storage | S | L2 | T1 | None |
| 2.7 Backend, state protection and environment separation | [Environment Separation Strategies](#skill-environment-separation-strategies) | Multiple-environment projects | S | IE/— | T1 | T1 |
| 2.7 Backend, state protection and environment separation | [Recommendation](#skill-recommendation) | Production multienvironment projects | S | L2 | T1 | None |
| 2.7 Backend, state protection and environment separation | [Directory-Based Approach](#skill-directory-based-approach) | Projects adopting directory separation | S/Directory-Based Approach; Sharing modules across environment directories | L3 | T1–T3 | None |
| 2.7 Backend, state protection and environment separation | [Directory-Based Approach — cross-repository sharing](#skill-directory-based-approach--cross-repository-sharing) | Directory-separated projects sharing modules across repositories | S | L3 | T1 | None |
| 2.7 Backend, state protection and environment separation | [Resource Targeting](#skill-resource-targeting) | Profile scope | S | L2 | T1 | None |
| 2.7 Backend, state protection and environment separation | [Resource Targeting — recurrent targeting](#skill-resource-targeting--recurrent-targeting) | Configurations needing regular targeting | S | IE/— | T1 | T1 |
| 2.7 Backend, state protection and environment separation | [Reviewing Plan Output](#skill-reviewing-plan-output) | Applying Terraform changes | S | IE/— | T1 | T1, U6 |
| 2.8 Bootstrap migration | [Bootstrap Workflow](#skill-bootstrap-workflow) | root configurations undertaking the stated local-to-remote bootstrap process | S/Applies to root configurations undertaking the stated local-to-remote bootstrap process. The four named steps form one ordered workflow. The backup and read-back results are explicit inputs to the subsequent verification steps. The separate general bootstrap best practices retain their own home unit | IE/— | T1–T6 | T1–T6 |
| 2.9 Retained-version access, manual backup and restoration | [Read a retained state version safely](#skill-read-a-retained-state-version-safely) | Undertaking the guide's retained-version discovery or retrieval procedure | S/*State Backup and Recovery → Read a retained state version safely*, numbered procedure, runtime, storage preconditions and supported-input paragraphs. The numbered operations form one source-required sequence. Provider-specific groups below retain their narrower conditions | IE/— | T1–T3 | T1–T3 |
| 2.9 Retained-version access, manual backup and restoration | [AWS S3](#skill-aws-s3) | AWS retained-version access | S | L2 | T1–T3 | None |
| 2.9 Retained-version access, manual backup and restoration | [Azure Blob Storage](#skill-azure-blob-storage) | Azure retained-version access | S | L2 | T1–T3 | None |
| 2.9 Retained-version access, manual backup and restoration | [Google Cloud Storage](#skill-google-cloud-storage) | GCS retained-version access | S | L2 | T1–T3 | None |
| 2.9 Retained-version access, manual backup and restoration | [HCP Terraform](#skill-hcp-terraform) | HCP discovery | S | L2 | T1–T4 | None |
| 2.9 Retained-version access, manual backup and restoration | [Read a retained state version safely — unsupported names](#skill-read-a-retained-state-version-safely--unsupported-names) | Object names outside the example subset | S | IE/— | T1 | T1 |
| 2.9 Retained-version access, manual backup and restoration | [Manual State Backup](#skill-manual-state-backup) | Major upgrades, refactors, exceptional state operations, direct state manipulation, and other work expressly requiring this manual procedure | S/*Manual State Backup*, steps 1–3 and concluding record paragraph, with required runtime and storage inputs from *Read a retained state version safely*. The specified capture, verification and evidence form an ordered workflow | IE/— | T1–T2 | T1–T2, U7 |
| 2.9 Retained-version access, manual backup and restoration | [Restore a verified recovery point](#skill-restore-a-verified-recovery-point) | Undertaking recovery of state | S/*Restore a verified recovery point*, numbered steps 1–6. This is an ordered workflow. Its selected recovery point, authorization, exclusion and confirmation results are required by the subsequent steps | IE/— | T1–T7 | T1–T7 |
| 2.10 Cross-stack sharing | [Preferred: Cloud-Native Parameter Stores](#skill-preferred-cloud-native-parameter-stores) | Root sharing data between independent stacks | S | L3 | T1 | None |
| 2.10 Cross-stack sharing | [Acceptable: terraform_remote_state Data Source](#skill-acceptable-terraform_remote_state-data-source) | Root electing remote-state sharing | S | L3 | T1 | None |
| 2.10 Cross-stack sharing | [What to Share (and What Not to Share)](#skill-what-to-share-and-what-not-to-share) | Cross-stack sharing | S | L2 | T1–T4 | None |
| 2.10 Cross-stack sharing | [Cross-Stack Data Sharing Best Practices](#skill-cross-stack-data-sharing-best-practices) | Cross-stack sharing | S | L4 | T1 | None |
| 2.11 Provider management | [Provider Version Constraints](#skill-provider-version-constraints) | Profile scope | S | L3 | T1 | None |
| 2.11 Provider management | [Pessimistic Constraints](#skill-pessimistic-constraints) | Profile scope | S | L2 | T1 | None |
| 2.11 Provider management | [Lock File Management](#skill-lock-file-management) | Terraform configurations using providers | S | L2 | T1–T5 | None |
| 2.11 Provider management | [Lock File CI Platform Coverage](#skill-lock-file-ci-platform-coverage) | Projects using provider locking and CI platforms | S/Lock File Management | L2 | T1 | None |
| 2.11 Provider management | [Provider Aliasing](#skill-provider-aliasing) | Multi-region, multi-account or differing-provider-configuration deployments | S | L3 | T1–T2 | None |
| 2.11 Provider management | [Module Provider Configuration with configuration_aliases](#skill-module-provider-configuration-with-configuration_aliases) | Module accepting multiple provider configurations | S | L2 | T1–T2 | None |
| 2.11 Provider management | [Module Provider Configuration with configuration_aliases — caller](#skill-module-provider-configuration-with-configuration_aliases--caller) | Calling a module requiring aliases | S | L3 | T1 | None |
| 2.11 Provider management | [AWS: Assume Role Configuration](#skill-aws-assume-role-configuration) | Cross-account AWS access | S | L3 | T1–T2 | None |
| 2.11 Provider management | [Cross-Account Pattern Summary — Azure cross-subscription](#skill-cross-account-pattern-summary--azure-cross-subscription) | Cross-subscription Azure deployments | S/Cross-Account Pattern Summary | L2 | T1 | None |
| 2.11 Provider management | [Cross-Account Pattern Summary — GCP elevated cross-account access](#skill-cross-account-pattern-summary--gcp-elevated-cross-account-access) | GCP elevated cross-account access | S/Cross-Account Pattern Summary | IE/— | T1 | T1 |
| 2.11 Provider management | [Security Considerations for Cross-Account Access](#skill-security-considerations-for-cross-account-access) | Cross-account access | S | L3 | T1–T3 | None |
| 2.11 Provider management | [Security Considerations for Cross-Account Access — module documentation](#skill-security-considerations-for-cross-account-access--module-documentation) | Modules requiring cross-account permissions | S | L3 | T1 | None |
| 2.11 Provider management | [Security Considerations for Cross-Account Access — third parties](#skill-security-considerations-for-cross-account-access--third-parties) | AWS third-party cross-account grants | S | L2 | T1 | None |
| 2.12 Secrets, permissions and exposure | [Secret Management](#skill-secret-management) | Profile scope | S | L2 | T1–T2 | None |
| 2.12 Secrets, permissions and exposure | [No Secret Defaults](#skill-no-secret-defaults) | Profile scope | S | IE/— | T1 | T1, U4 |
| 2.12 Secrets, permissions and exposure | [Approved Secret Patterns](#skill-approved-secret-patterns) | Projects supplying secrets | S | L3 | T1 | None |
| 2.12 Secrets, permissions and exposure | [Pattern 3: HashiCorp Vault (Provider-Agnostic)](#skill-pattern-3-hashicorp-vault-provider-agnostic) | Vault pattern adopted | S | L2 | T1 | None |
| 2.12 Secrets, permissions and exposure | [IAM Policy Guidelines](#skill-iam-policy-guidelines) | IAM policies or resource permissions | S | IE/— | T1 | T1 |
| 2.12 Secrets, permissions and exposure | [Sensitive Values in Meta-Arguments](#skill-sensitive-values-in-meta-arguments) | Profile scope | S | IE/— | T2 | T2 |
| 2.12 Secrets, permissions and exposure | [When to Use Ephemeral vs Sensitive](#skill-when-to-use-ephemeral-vs-sensitive) | Terraform 1.10+ sensitive-data handling | S | L2 | T1–T2 | None |
| 2.12 Secrets, permissions and exposure | [Use Cases for Ephemeral Values — older versions](#skill-use-cases-for-ephemeral-values--older-versions) | Older Terraform configurations needing the described protection | S | IE/— | T1 | T1 |
| 2.12 Secrets, permissions and exposure | [Sensitive Output Exposure in CLI](#skill-sensitive-output-exposure-in-cli) | CI/CD access to sensitive outputs | S | IE/— | T1–T2 | T1–T2 |
| 2.13 Scanning and testing | [Security Scanning](#skill-security-scanning) | Development workflows | S | L3 | T1 | None |
| 2.13 Scanning and testing | [Recommended Tools](#skill-recommended-tools) | New projects adopting Terraform scanning | S | L2 | T1 | None |
| 2.13 Scanning and testing | [Recommended Tools — existing tfsec workflows](#skill-recommended-tools--existing-tfsec-workflows) | Existing `tfsec` use | S | IE/— | T1 | T1 |
| 2.13 Scanning and testing | [Pre-commit Integration Example (POSIX-compatible Shell)](#skill-pre-commit-integration-example-posix-compatible-shell) | Security hooks required on native Windows/PowerShell without Git Bash or WSL | S | L3 | T1 | None |
| 2.13 Scanning and testing | [Test File Naming](#skill-test-file-naming) | Test | S | L2 | T1 | None |
| 2.13 Scanning and testing | [Test File Location](#skill-test-file-location) | Test | S | L2 | T1 | None |
| 2.13 Scanning and testing | [Test Block Reference](#skill-test-block-reference) | Test | S | L3 | T1 | U1.5 |
| 2.13 Scanning and testing | [Negative Test Cases](#skill-negative-test-cases) | Negative test cases | S/Testing (Quick Reference) | L2 | T1 | None |
| 2.13 Scanning and testing | [Mock Providers](#skill-mock-providers) | Unit testing, Terraform 1.7+ | S | L3 | T1 | None |
| 2.13 Scanning and testing | [Mock Providers — Terraform 1.6.x](#skill-mock-providers--terraform-16x) | Provider-dependent tests on Terraform 1.6.x | S | IE/— | T1 | T1 |
| 2.13 Scanning and testing | [Unit Tests](#skill-unit-tests) | Unit tests | S | L3 | T1 | None |
| 2.13 Scanning and testing | [Integration Tests](#skill-integration-tests) | Integration-test work | S | L3 | T1 | None |
| 2.13 Scanning and testing | [Integration Tests — development cadence](#skill-integration-tests--development-cadence) | Development involving unit tests | S | IE/— | T1 | T1 |
| 2.13 Scanning and testing | [What to Test](#skill-what-to-test) | Test | S | L3 | T1–T5 | None |
| 2.14 Documentation | [Module README Requirements](#skill-module-readme-requirements) | Module | S | IE/— | T1–T3 | T1–T3 |
| 2.14 Documentation | [Inline Comment Conventions](#skill-inline-comment-conventions) | Profile scope | S | L3 | T1 | None |
| 2.14 Documentation | [TODO Comment Format](#skill-todo-comment-format) | All, when adding TODOs | S | IE/— | T1–T2 | T1–T2 |
| 2.14 Documentation | [Terraform Registry Documentation URLs](#skill-terraform-registry-documentation-urls) | Terraform-related files supporting comments | S | L2 | T1–T3 | None |
| 2.14 Documentation | [Error Message Best Practices](#skill-error-message-best-practices) | Validation, precondition, postcondition and assertion messages | S | L3 | T1–T2 | None |
| 2.15 Pre-commit, integration and completion | [Pre-commit Discipline for Terraform](#skill-pre-commit-discipline-for-terraform) | Projects establishing Terraform pre-commit hooks | S | L3 | T1–T4 | None |
| 2.15 Pre-commit, integration and completion | [Cross-platform Hook Execution](#skill-cross-platform-hook-execution) | Repositories supporting native Windows/PowerShell contributors | S | L3 | T1–T2 | None |
| 2.15 Pre-commit, integration and completion | [Cross-platform Hook Execution — wrappers](#skill-cross-platform-hook-execution--wrappers) | Projects using validation wrappers | S | IE/— | T1 | T1 |
| 2.15 Pre-commit, integration and completion | [Cross-platform Hook Execution — shell-based collections](#skill-cross-platform-hook-execution--shell-based-collections) | Third-party shell hook collections adopted | S | L3 | T1 | None |
| 2.15 Pre-commit, integration and completion | [Workflow: Local checks and commit](#skill-workflow-local-checks-and-commit) | Changes prepared for commit | S/Workflow, steps 1–5 | L2 | T4–T5 | None |
| 2.15 Pre-commit, integration and completion | [Workflow: Push](#skill-workflow-push) | Changes to be pushed to a Git remote | S/Workflow, step 6 | L2 | T1 | None |
| 2.15 Pre-commit, integration and completion | [TFLint Configuration](#skill-tflint-configuration) | Projects adopting the TFLint template | S | L3 | T2 | None |
| 2.15 Pre-commit, integration and completion | [TFLint Configuration — plugin versions](#skill-tflint-configuration--plugin-versions) | Enabling provider-specific plugins | S | L2 | T1 | None |
| 2.15 Pre-commit, integration and completion | [CI Workflow Integration](#skill-ci-workflow-integration) | Projects adopting a Terraform CI workflow | S | L3 | T1–T5 | None |
| 2.15 Pre-commit, integration and completion | [Done — Code Quality](#skill-done--code-quality) | Terraform changes, applicable validation toolchains | S | IE/— | T1–T3 | T1–T3 |
| 2.15 Pre-commit, integration and completion | [Done — Security](#skill-done--security) | Configured security scanning | S | IE/— | T1 | T1 |
| 2.15 Pre-commit, integration and completion | [Done — Version Control](#skill-done--version-control) | Terraform changes | S | IE/— | T1 | T1 |
| 2.15 Pre-commit, integration and completion | [Done — CI/CD](#skill-done--cicd) | Changes with an applicable pipeline | S | IE/— | T1 | T1, U6 |
| 2.16 Deviations and applicable repository governance | [Applicability and Precedence](#skill-applicability-and-precedence) | Adopting repositories with additional applicable requirements | S | IE/— | T1 | T1 |
| 2.16 Deviations and applicable repository governance | [Scope Exceptions & Deviations from Standards](#skill-scope-exceptions--deviations-from-standards) | Recording guide deviations | S | L3 | T1 | None |
| 2.16 Deviations and applicable repository governance | [Scope Exceptions & Deviations from Standards — repository governance](#skill-scope-exceptions--deviations-from-standards--repository-governance) | Proposals affecting repository-wide requirements | S | IE/— | T1 | T1 |

## Task Evidence

### 2.1 Authoring, versions and formatting

#### Skill: Code Authoring Guidelines (Quick Reference)

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Default to minimal code** | IE/— | G | No minimum-content or removal criterion is established. |
| **T2: Produce reproducible code** | IE/— | G | The environment and repeatability standard are unknown. |
| **T3: Produce well-documented code** | IE/— | G | Specific documentation rules exist elsewhere, but the general sufficiency standard is unsettled. |

#### Skill: Terraform Version Requirements

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Verify availability of each adopted feature** | L2 | G: S/Terraform Version Requirements, required-version and feature-availability statements | Identify used features and compare their versions with the stated minima or retrieve the relevant fixed fact. |

#### Skill: Version Upgrade Requirements

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Test the upgrade in non-production first** | IE/— | G: S/Version Upgrade Requirements, non-production test requirement | The environment order is fixed, but required upgrade-test coverage and acceptance are unknown. |
| **T2: Update and commit the lock file after version changes** | IE/— | G: S/Version Upgrade Requirements, lock-file update requirement; Lock File Management, provider regeneration conditions and recommended command | The guide requires this update. It does not state whether the recommended provider-lock command or another method applies when only Terraform itself changes. |
| **T3: Back up state before every Terraform version upgrade** | IE/— | G: S/Version Upgrade Requirements, “State should be backed up before any version upgrade” | The obligation is explicit, but the guide does not specify an acceptable backup method for every upgrade. The separate manual capture procedure applies only where its own conditions are met. |

#### Skill: Version Upgrade Requirements — major upgrades

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Review the official upgrade guide** | L2 | G: S/Version Upgrade Requirements, official upgrade-guide requirement | Identify the applicable version's guide and review it. No separate implementation of unspecified external instructions is assigned. |

#### Skill: terraform fmt Compliance

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Obtain code passing the stated recursive formatting check** | L1 | G | Execute the supplied formatter and check. No independent formatter-development task. |

#### Skill: Indentation Rules

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| T1: Use two-space indentation | Insufficient evidence (ceiling: L2) | G: S/Formatting and Style; Indentation Rules | The rule is fixed. Full independent coverage by the named formatter across the guide's scope is unknown. Otherwise recognize indentation locations. |
| T2: Eliminate indentation tabs | Insufficient evidence (ceiling: L2) | G | Same formatter-coverage question for indentation characters. |
| **T3: Maintain consistent nested indentation** | IE/— | G | The guide gives an example and a width, but no complete standard for additional nesting and alignment cases outside established formatter coverage. |

#### Skill: File Encoding

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Save every file as UTF-8 without BOM** | L1 | G | Every covered file and the required encoding are specified. |

#### Skill: File Endings

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: End every file with exactly one newline and no trailing blank lines** | L1 | G | The location and operation are fixed. |

#### Skill: Line Length

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Keep lines within 120 characters subject to the stated exceptions** | IE/— | G | URLs are identifiable, but reasonable string splitting and readability-reducing expression splitting have no settled standard. |

#### Skill: Blank Lines

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Separate logical file sections** | IE/— | G | The relevant section boundaries are undefined. |
| **T2: Separate related argument groups** | IE/— | G | The grouping criterion is unknown. |

#### Skill: Comment Style

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Restrict block comments to sparing use where a single comment is insufficient** | IE/— | G | Neither threshold is defined. The delimiter requirement has a separate placement issue in U1. |

### 2.2 Naming and file organization

#### Skill: Resource Naming

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Give resources descriptive, purpose-indicating names** | IE/— | G | Examples eliminate some forms, but do not settle descriptive adequacy. |

#### Skill: Variable Naming

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use descriptive variable names** | IE/— | G | No general descriptiveness criterion. |

#### Skill: Output Naming

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Name outputs after exposed attributes using the ID, ARN, name, endpoint or collection patterns** | L3 | G | Construct the appropriate stem and form. QR and prose differ on obligation strength, but that does not change the contribution. |

#### Skill: Module Naming

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use lowercase, hyphen-separated module-directory words** | L2 | G | Identify module directory names and apply the specified word form. |

#### Skill: Data Source Naming

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Prefix same-type data sources with their purpose when multiple exist** | L3 | G | Identify the groups and compose purpose-based prefixes. |

#### Skill: Local Value Naming

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use descriptive local names** | IE/— | G | No descriptive standard is established. |

#### Skill: Boolean Naming Patterns

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use `enable_`, `is_` or `has_` according to feature, state or presence meaning** | L2 | G: S/Boolean Naming Patterns; Naming Conventions; Variable Naming | Classify each Boolean variable or local and apply the mapped prefix. |

#### Skill: Globally Unique Resource Names

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Include a random suffix or organization prefix** | IE/— | G: S/Resources Requiring Globally Unique Names; Globally Unique Resource Names; Recommended Patterns; Naming Conventions | The selection rule between the two named strategies is unknown. The supplied `random_id` example does not establish both as mechanically equivalent. |

#### Skill: Recommended Patterns

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Generate a stable random suffix and integrate it into the provider's naming attribute** | L3 | G | Adapt the generated value and resource naming expression to the actual provider and resource. |

#### Skill: File Organization (Quick Reference)

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Provide `versions.tf` in every Terraform directory** | L2 | G | Identify Terraform directories. |
| **T2: Place input variables in `variables.tf`** | L2 | G | Locate and classify declarations. |
| **T3: Place outputs in `outputs.tf`** | L2 | G | Locate and classify outputs. |

#### Skill: Provider Configuration File

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Configure the required providers there** | L3 | G | Compose the project-specific provider configuration. |

#### Skill: Backend Configuration

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Configure a remote backend in the permitted location** | L3 | G: S/Remote Backend Configuration; Backend Configuration; State Management | Construct the actual backend configuration, subject to the separately stated platform alternatives. |

#### Skill: Partial Backend Configuration

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Separate committed static backend settings from runtime values** | L3 | G: S/Partial Backend Configuration; Backend Configuration | Construct the split configuration for the selected backend. |

#### Skill: Variable File Naming Conventions

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use the default, environment or auto-loaded naming form as applicable** | L2 | G: S/Variable File Naming Conventions; Naming Conventions | Classify the intended loading behavior and apply the stated form. |

#### Skill: Content Guidelines

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Exclude other values that should not be committed** | IE/— | G | The additional governing commit-eligibility standard is unknown. |

#### Skill: Version Control Guidelines

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Supply templates in place of sensitive files** | L3 | G: S/Version Control Guidelines; Version Control | Construct a customizable template without the sensitive values. |

#### Skill: Terraform Cloud Variable Precedence

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Document the organization's variable-management approach in the exceptions section** | L3 | G | Describe the actual approach using the stated precedence information. |

#### Skill: Module Directory Structure

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Include required `variables.tf` and `outputs.tf` files in each module** | L2 | G: S/Module Directory Structure | Identify reusable module directories and supply the two module-specific files. The general `versions.tf` requirement is covered under *File Organization (Quick Reference)*. The documentation file is covered under *Module README Requirements*. |

#### Skill: Module Examples

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Demonstrate common use cases** | IE/— | G | The boundary of common use is unknown. |

#### Skill: Template Files (.tftpl)

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Document template variables in comments at the top** | L3 | G: S/Template Files (.tftpl), variable-comment requirement | Compose variable documentation at the specified location. |

### 2.3 Variables, outputs and continuous validation

#### Skill: Variable Documentation Requirements

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Explain special considerations** | IE/— | G: S/Variable Documentation Requirements, special-consideration requirement | The standard for which considerations qualify is unknown. |

#### Skill: Variable Type Constraints

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Declare an explicit type constraint for every variable** | L3 | G | Construct the constraint corresponding to the input's structure. |

#### Skill: Variable Defaults

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Give optional variables a default and required variables none** | IE/— | G: S/No Secret Defaults; Variable Defaults | Identify optional and required variables and apply the corresponding rule. For optional sensitive variables, the required default conflicts with the prohibition in *No Secret Defaults*; U4 records this shared accepted-result conflict. |

#### Skill: Variable Validation

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Express constrained input domains with validation blocks** | L3 | G: S/Variable Validation, validation-block recommendation | Construct conditions for the actual constraints. |

#### Skill: Output Documentation Requirements

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Supply an output description explaining the exposed value** | L3 | G: S/Output Documentation Requirements, output-description requirement | Identify the output and compose its description. |

#### Skill: Sensitive Output Marking

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Mark sensitive outputs `sensitive = true`** | L2 | G: S/Sensitive Marking Requirements; Variable and Output Design; Sensitive Output Marking, sensitive-output marking rules | Identify sensitive outputs and apply the fixed marking. |

#### Skill: Nullable Variables

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Explicitly set null acceptance according to the input's null semantics** | L2 | G: S/Variable and Output Design; Nullable Variables; Quick Reference Checklist | For each covered variable on Terraform 1.1+, determine whether null is meaningful or must be rejected and set the corresponding Boolean, whether or not the attribute was already present. |

#### Skill: Defensive Attribute Access with try()

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use `try()` to obtain potentially absent attributes with a fallback** | L3 | G | Construct the access expression and fallback. |

#### Skill: Common Anti-Patterns to Avoid — defensive access

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Document expected failures** | IE/— | G | The scope of failures that must be documented and the necessary explanatory content are unknown. |

#### Skill: When to Use check Blocks

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use deterministic assertions based on configuration, state and resource attributes** | L3 | G: S/When to Use check Blocks, deterministic-assertion requirement; Best Practices, deterministic assertion bullet | Construct assertions using the permitted values and fixed expected behavior. The narrower Best Practices restatement adds no distinct result. |
| **T2: Do not introduce network calls in check assertions** | L2 | G: S/When to Use check Blocks, network-call prohibition; Best Practices, matching prohibition | Recognize remote or live-service calls and exclude them. The repeated prohibition is one task. |

#### Skill: When to Use check Blocks — runtime validation

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use dedicated monitoring or observability tooling for that validation** | L3 | G | Implement the validation outside the Terraform check mechanism. The guide does not prescribe a product. |

#### Skill: Best Practices — check blocks

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Reserve checks for critical invariants outside routine lifecycle validation** | IE/— | G | No criticality boundary is established. |

#### Skill: Best Practices — assertions

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Express assertions with a small number of Boolean expressions** | IE/— | G | No maximum for small is given. |
| **T2: Avoid large iterations and deeply nested conditionals that materially increase latency** | IE/— | G | Collection size, nesting and latency criteria are unknown. |
| **T3: Make that statement clear** | IE/— | G | No clarity standard is supplied. |

### 2.4 Resource configuration

#### Skill: Meta-Argument Ordering

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Put meta-arguments first** | IE/— | G: S/Meta-Argument Ordering; Argument Ordering | The list includes `lifecycle` first while the example expressly puts it at the end. No precedence or reconciliation instruction. |

#### Skill: Argument Ordering

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Group related arguments** | IE/— | G | The relation defining groups is unknown. |
| **T2: Place `tags` last before nested blocks** | IE/— | G: S/Meta-Argument Ordering; Argument Ordering | Both examples put `tags` after a nested block. No governing exception is specified. |

#### Skill: Nested Block Placement

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Place nested blocks after all simple arguments** | IE/— | G: S/Meta-Argument Ordering; Argument Ordering | The supplied conforming forms contradict the stated ordering for `tags`. |

#### Skill: Required Tags

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Supply a human-readable `Name`** | IE/— | G | The readability criterion is unspecified. |

#### Skill: Default Tags Configuration

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Configure provider-level default tagging where supported** | L3 | G: S/Default Tags Configuration, provider-level recommendation | Construct the applicable defaults, observing Azure's limitation and the GCP provider-version condition. |

#### Skill: Local Tags Pattern

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Construct computed or merged tags through locals** | L3 | G | Form the common and resource-specific expressions. |

#### Skill: Local Tags Pattern — Azure

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Define common tags through locals** | L3 | G: S/Default Tags Configuration; Local Tags Pattern | Construct local common tags because the guide states that provider defaults are unavailable. |

#### Skill: Local Tags Pattern — GCP

**Note:** U5 records the unresolved application of the Required Tags fields to GCP labels. The skill outcome is Insufficient evidence because the supported readings change the accepted label result.

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Implement the recommended local label pattern** | L3 | G | Construct local labels under the stated enforcement condition. |

#### Skill: Local Tags Pattern — GCP label syntax

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use only lowercase letters, digits, underscores and dashes as label-key characters** | L2 | G | Classify label keys and apply the fixed character restriction. |

#### Skill: Resource Preconditions

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Validate creation or modification assumptions with lifecycle preconditions** | L3 | G | Construct conditions expressing actual prerequisite relationships. |

#### Skill: Resource Postconditions

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Validate computed resource state after creation or modification** | L3 | G | Construct conditions expressing the required outcomes. |

#### Skill: When to Use Each Option

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use `prevent_destroy` for critical resources** | IE/— | G | Examples identify some cases, but the criticality standard for other resources is unknown. |

#### Skill: Common Use Cases — resource timeouts

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Restrict custom timeouts to consistently exceeded defaults or longer SLA requirements** | IE/— | G: S/Resource Timeouts; Common Use Cases | SLA-based cases are determinate, but the frequency threshold for consistently exceeding defaults is unknown. |

#### Skill: When depends_on is Appropriate

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Avoid explicit resource dependencies when inference suffices, limiting them to the stated hidden, module or timing cases** | L2 | G: S/When depends_on is Appropriate; Explicit Dependencies | Trace relevant references and apply the given exception categories. |

#### Skill: Module-Level depends_on

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use module-level dependencies sparingly** | IE/— | G | No independent frequency standard. |

#### Skill: for_each vs count

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use `for_each` or `count` according to the collection and toggle distinctions** | IE/— | G: S/Conditional Resource Creation; When count is Appropriate; for_each vs count; Comparison Table; final selection recommendation | The branches define one selection result. Cases can meet both columns, with no complete precedence for conflicting properties. |

#### Skill: Conditional Resource Creation

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Handle absence of the resource** | L3 | G | Construct a safe expression for the absent case. |

#### Skill: Dynamic Blocks

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Choose dynamic or explicit nested blocks using the variable/repetitive and fixed/small cases** | IE/— | G: S/When to Avoid Dynamic Blocks; When to Use Dynamic Blocks; Dynamic Blocks | Small, sparing use and maintenance burden are not established thresholds. The branches concern the same representation choice. |

#### Skill: The terraform_data Resource

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Prefer `terraform_data` over `null_resource` for the described trigger, passing or provisioner roles** | L2 | G: S/The terraform_data Resource; When to Use terraform_data, stated preference | Classify purpose and version availability. |

#### Skill: Common Anti-Patterns to Avoid — resource expressions

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Extract overly complex resource expressions into descriptively named locals** | IE/— | G | Neither the extraction threshold nor naming adequacy is settled. |

### 2.5 Reusable modules and versioning

#### Skill: Single Responsibility

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Limit a module to one well-defined logical component** | IE/— | G | The guide illustrates boundaries without defining the general component or overbreadth test. |
| **T2: Compose complex infrastructure from multiple modules** | IE/— | G | The threshold for complex infrastructure is unknown. |

#### Skill: Module Version Constraints

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Specify the required Terraform version constraint** | L3 | G | Construct the constraint for the module's actual feature requirements. Provider constraints are assessed under their more complete provider unit. |

#### Skill: Module Interface Design

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use consistent variable names across modules** | IE/— | G | The example illustrates one repeated concept but supplies no complete correspondence standard across interfaces. |
| **T2: Use consistent output naming patterns across modules** | IE/— | G | The cross-module consistency standard is unknown. |

#### Skill: Minimal Required Inputs

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Minimize required variables to essential inputs** | IE/— | G | The essential-input test is unknown. |
| **T2: Supply sensible defaults where possible** | IE/— | G | No general acceptability standard for a sensible default. |

#### Skill: Complex Input Types

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use object types for complex inputs** | IE/— | G: S/Module Interface Design; Complex Input Types | The boundary identifying complex inputs is unknown. |
| **T2: Clearly document object structure** | IE/— | G | The illustration supplies content support, but the clarity standard is unknown. |

#### Skill: Module Output Design

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Expose only values needed by calling modules** | L3 | G: S/Module Interface Design; Module Output Design | Establish actual consumer requirements and construct the exposed subset. |

#### Skill: Module Versioning

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Apply semantic version increments by breaking change, compatible feature or fix/documentation category** | L2 | G | Classify changes and apply their assigned version treatment. |

#### Skill: Module Versioning — root consumers

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Pin nonlocal module versions** | L3 | G | Construct the applicable version argument. The example does not mandate its particular version. |

### 2.6 Refactoring

#### Skill: Refactoring with Moved Blocks

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Run and interpret plans before and after the change for unexpected changes** | IE/— | G: S/Refactoring with Moved Blocks, plan checks; Refactoring, plan review | Command and timing are fixed. The criterion defining unexpected changes beyond stated plan checks is unknown. |

#### Skill: Importing Resources with Import Blocks

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Plan before importing and verify absence of unintended changes** | IE/— | G | The intention standard is unknown beyond the separately stated plan checks. |

#### Skill: Removing Resources from State with Removed Blocks

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Document the reason in a comment or commit message** | IE/— | G | No acceptance criterion for that reason or selection rule for its record location is established. |

#### Skill: State Manipulation Commands

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Avoid manual state commands in favor of applicable declarative blocks** | L2 | G: S/State Manipulation Commands, declarative-alternative recommendation; Refactoring, applicable block alternatives | Recognize the corresponding declarative operation. |

#### Skill: State Manipulation Commands — exceptional use

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Document the command with clear rationale in the commit message** | IE/— | G | The adequacy and clarity of the rationale are unknown. |
| **T2: Obtain second-member review when possible** | IE/— | G | The feasibility boundary and fallback are unknown. |
| **T3: Verify state consistency afterward** | IE/— | G | No consistency test for the resulting state is specified. |

### 2.7 Backend, state protection and environment separation

#### Skill: Remote Backend Configuration

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Restrict state access through appropriate controls** | IE/— | G: S/Remote Backend Configuration; Backend Configuration; State Security, access-control requirement | Only authorized users or roles may have access. The authorization source and additional appropriateness standard are unknown. |

#### Skill: Terraform Cloud, Enterprise, and Alternative Backends

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Document the selected backend approach in the exceptions section** | L3 | G | Describe the actual platform-managed arrangement. The omission and `cloud` alternatives do not independently require either form. |

#### Skill: Terraform Cloud Workspace Configuration

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Construct application and environment tag combinations for precise multi-workspace targeting** | L3 | G | Construct the selector for the intended target set. |

#### Skill: Bootstrap Best Practices

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Document bootstrap instructions in the repository's README or contribution guide** | L3 | G: S/Bootstrap Best Practices, README or contribution-guide recommendation | Compose instructions for the actual process. No particular document layout is required. |

#### Skill: State Encryption

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Enable encryption at rest** | L2 | G: S/State Encryption; State Security; AWS Example, encryption-at-rest requirements | Identify whether the backend already supplies encryption, otherwise configure the stated mechanism. |

#### Skill: State Encryption — customer-managed keys

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Configure customer-managed keys for the recommended additional protection** | L3 | G | Construct the provider-specific key arrangement. |

#### Skill: State Locking

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Select a locking-capable backend and enable locking** | L2 | G: S/State Locking; AWS Example | Identify support and configure the required locking mechanism where the guide does not establish automatic operation. |

#### Skill: No Local State in Production

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Keep production state off local storage** | L2 | G: S/No Local State in Production; State Management; State Security, production local-state prohibition | Identify production state and exclude local storage. |

#### Skill: State File Exclusion

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Exclude state and related artifacts from commits** | L2 | G | Identify applicable files, including existing tracked artifacts. |

#### Skill: State Management (Quick Reference) — manual edits

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Do not manually edit state files** | L2 | G: S/State Management (Quick Reference); State Management | Recognize state files and avoid the prohibited operation. |

#### Skill: State File Organization

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Organize backend keys or prefixes by environment and component** | L3 | G | Design the remote path structure. |

#### Skill: State Versioning Requirements

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Enable backend versioning for production** | L2 | G: S/State Versioning Requirements; State Management, production versioning requirement | Apply the prescribed property. |
| **T2: Determine and apply the required version-retention period** | IE/— | G: S/State Versioning Requirements, version-retention requirement | The adopting organization's requirement and its selection criteria are not supplied. The example range does not define either. |

#### Skill: State Backup Strategies

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Enable S3 bucket versioning** | L2 | G | Identify the state bucket and apply the stated status. |

#### Skill: Environment Separation Strategies

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Choose and maintain a consistent environment-separation approach** | IE/— | G: S/Environment Separation Strategies; Directory-Based Approach, approach-selection recommendation | The criteria can overlap, with no complete precedence for non-production conflicts or definition of consistency. |

#### Skill: Recommendation

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Default to directory-based separation** | L2 | G | Apply the prescribed production default. |

#### Skill: Directory-Based Approach

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Create distinct environment directories with their own configuration and backend files** | L3 | G: S/Directory-Based Approach; Recommended directory structure | Construct the environment-specific directory and configuration layout. |
| **T2: Extract shared infrastructure into reusable modules** | L3 | G: S/Directory-Based Approach; Sharing modules across environment directories | Design and construct module boundaries for the actual shared infrastructure. |
| **T3: Call shared modules with environment-specific values** | L3 | G: S/Directory-Based Approach; Example environment configuration; Sharing modules across environment directories | Construct each module call and supply the environment's values. |
| **T4: Use relative paths for modules within the same repository** | L2 | G: S/Sharing modules across environment directories | Identify repository-local modules and use the prescribed relative source paths. |

#### Skill: Directory-Based Approach — cross-repository sharing

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Version the shared modules** | L3 | G | Establish version references for the cross-repository modules. |

#### Skill: Resource Targeting

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Avoid targeted apply except isolated exceptional recovery** | L2 | G | Determine whether the prescribed isolation exception applies. |

#### Skill: Resource Targeting — recurrent targeting

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Split the configuration into independently applicable modules** | IE/— | G | The required independent result is stated, but the recurrence threshold triggering this separate restructuring obligation is unknown. |

#### Skill: Reviewing Plan Output

**Note:** U6 records whether the completion checklist requires a separate plan-review result in addition to this pre-apply review.

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Investigate disproportionate change counts** | IE/— | G | Large and small change thresholds are undefined. |
| **T2: Compare planned actions and changed attributes with intended changes; flag unexpected changes** | L2 | G: S/Reviewing Plan Output, plan symbols and warning signs | Compare actions and changed attributes with the intended change and flag unexpected results. Leave disproportionate-count investigation to T1 because its threshold is undefined. |

### 2.8 Bootstrap migration

#### Skill: Bootstrap Workflow

**Note:** **Alternative: Partial Backend Configuration** is a permitted implementation route. It supplies the static/runtime split described earlier. Its three listed steps do not assign an independent second migration to every bootstrap user.

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Protect the migration record** | IE/— | G: S/Bootstrap Workflow, record-protection step | The mandatory protection standard for the record is unspecified. |
| **T2: Exclude other writers on both ends through verification** | IE/— | G: S/Bootstrap Workflow, writer-exclusion step | The required isolation result is named, but a sufficient exclusion mechanism and verification procedure for the relevant environment are unknown. |
| **T3: Resolve an uncertain migration before further state operations** | IE/— | G: S/Bootstrap Workflow, uncertainty-resolution step | The selected-backend verification sufficient to resolve uncertainty is unknown. |
| **T4: Verify expected destination lineage and serial** | IE/— | G: S/Bootstrap Workflow, destination-verification step | The version/backend/migration-specific expected values or a governing derivation are unknown. |
| **T5: Review the plan privately and release writers only after satisfactory verification** | IE/— | G: S/Bootstrap Workflow, private-plan and writer-release steps | The release condition includes the unresolved unexpected-change standard. |
| **T6: Dispose of other copies only after verification under the custodian's retention policy** | IE/— | G: S/Bootstrap Workflow, retained-copy disposition step | The applicable retention policy and its required disposition are unavailable. |

### 2.9 Retained-version access, manual backup and restoration

#### Skill: Read a retained state version safely

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Establish storage isolation beyond the supplied owner/mode checks** | IE/— | G | The guide identifies ACL, mount, synchronization and competing-writer limits without supplying a sufficient test for all of them. |
| **T2: Retain or dispose of private outputs under the incident procedure** | IE/— | G | The incident data-handling procedure is unknown. |
| **T3: Validate a recovered candidate with the target Terraform version before use** | IE/— | G | Basic JSON checks are supplied, but the complete acceptance procedure for target-version validation is unknown. |

#### Skill: AWS S3

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Establish suitable bucket, readable retained version and list/read/KMS permissions** | L2 | G: S | Check type, availability, permissions and archival conditions. |
| **T2: Supply bucket/key and run discovery for the exact object** | L2 | G: S | Retrieve the inputs and execute the block. |
| **T3: Select a non-null retained `VersionId` and retrieve it using a fresh destination** | L2 | G: S | Distinguish null versions and preserve the selected ID. |

#### Skill: Azure Blob Storage

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Establish supported non-HNS versioned storage, retained block blob and login permissions** | L2 | G | Classify account, object and authentication prerequisites. |
| **T2: Discover the specified account/container/blob versions** | L2 | G | Supply the actual identifiers. |
| **T3: Retrieve the unchanged selected `versionId` without overwriting** | L2 | G | Identify the version and use the fresh destination and prescribed download method. |

#### Skill: Google Cloud Storage

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Verify readable retained generations and list/get access** | L2 | G | Identify storage and permission facts. |
| **T2: Discover the exact supported bucket/object** | L2 | G | Classify the input and provide the identifiers. |
| **T3: Select the exact generation digits and retrieve a new private payload** | L2 | G | Preserve generation identity and recognize the no-clobber skip condition. |

#### Skill: HCP Terraform

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Supply permitted host, organization, workspace, workspace ID and bounded page inputs** | L2 | G | Retrieve and validate the inputs. |
| **T2: Use the private token prompt without exposing the token in history** | L2 | G | Identify the required credential and apply the stated handling method. |
| **T3: Review private pagination and request additional pages deliberately** | L2 | G | Interpret page information and supply a fresh destination for each request. |
| **T4: Keep the response private without following returned URLs** | L2 | G | Apply the specified handling restriction to returned data. |

#### Skill: Read a retained state version safely — unsupported names

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use the provider's native procedure for unsupported names** | IE/— | G | A native route is required, but the particular available procedure and protections are unknown. |

#### Skill: Manual State Backup

**Note:** U7 records whether the general risky-operation backup recommendation belongs to this procedure or creates a separate task. The Manual State Backup skill remains Insufficient evidence under either reading.

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Inspect a nonzero result** | IE/— | G | Inspection is assigned, but the evidence required to complete that inspection is unknown. |
| **T2: Protect the recovery record** | IE/— | G | The governing record-protection standard is unknown. |

#### Skill: Restore a verified recovery point

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Account for changes since the selected version** | IE/— | G | No completeness or acceptance standard for this accounting is established. |
| **T2: Exclude competing writers, including direct-storage clients** | IE/— | G | The required custodian exclusion procedure and sufficient exclusivity evidence are unknown. |
| **T3: Preserve locking and ordinary safeguards** | IE/— | G | Locking is specified, while the complete set of ordinary safety checks is unknown. |
| **T4: Meet the environment's peer-review policy** | IE/— | G | The policy governing peer availability and solo authorization is not supplied. |
| **T5: Execute only the selected authorized restore procedure** | IE/— | G | The actual procedure and its required operations are unknown. |
| **T6: Review the private plan before releasing writers** | IE/— | G: S/Restore a verified recovery point; Reviewing Plan Output | The complete unexpected-change standard is unknown. |
| **T7: Resolve uncertainty with the custodian before any retry** | IE/— | G | The investigation and evidence sufficient to establish a safe retry are unknown. |

### 2.10 Cross-stack sharing

#### Skill: Preferred: Cloud-Native Parameter Stores

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Publish and consume shared configuration using the recommended cloud-native mechanism** | L3 | G: S/Preferred: Cloud-Native Parameter Stores; Cross-Stack Data Sharing | Construct the actual publication and consumption expressions. |

#### Skill: Acceptable: terraform_remote_state Data Source

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Document the coupling implications of using remote state** | L3 | G: S/Acceptable: terraform_remote_state Data Source; Cross-Stack Data Sharing | Describe the actual dependency between the configurations. |

#### Skill: What to Share (and What Not to Share)

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Restrict shared data to the described configuration and reference categories** | L2 | G | Classify IDs, names, ARNs, endpoints and nonsensitive context. |
| **T2: Exclude credentials and secrets from parameter stores and remote-state sharing** | L2 | G: S/What to Share (and What Not to Share); Cross-Stack Data Sharing | Identify excluded values and mechanisms. |
| **T3: Exclude complete resource objects** | L2 | G | Recognize full-object exposure. |
| **T4: Exclude internal implementation details** | L2 | G | Identify internal rather than published interface values. |

#### Skill: Cross-Stack Data Sharing Best Practices

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Establish the parameter naming scheme** | L4 | G: S/Cross-Stack Data Sharing Best Practices, naming-scheme requirement; Cross-Stack Data Sharing example | The author is expressly instructed to establish the convention governing acceptable parameter names. The example supplies one possible scheme, with no mandatory scheme or settling rule. |

### 2.11 Provider management

#### Skill: Provider Version Constraints

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Constrain every provider to the required version set** | L3 | G: S/Provider Version Constraints; Module Version Constraints | Determine the applicable compatibility requirements and construct constraints. |

#### Skill: Pessimistic Constraints

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Prefer `~>` and select precision according to the intended update boundary** | L2 | G: S/Pessimistic Constraints; Provider Management | Apply the stated minor/major update distinction. The separate range/exact recommendations do not prohibit this preference's stated alternatives. |

#### Skill: Lock File Management

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Keep `.terraform.lock.hcl` in version control** | L2 | G: S/Provider Management (Quick Reference), lock-file requirement; Lock File Management, version-control rule | Identify the provider lock file and include it in version control. |
| **T2: Update the lock file when provider versions change** | L2 | G: S/Lock File Management, provider-version update requirement and recommended command | Identify a provider-version change and update the tracked lock file. `terraform providers lock` is the recommended method, not a separate task. |
| **T3: Regenerate the lock file only for intentional provider-version changes, provider additions/removals, or added execution platforms** | L2 | G: S/Code Authoring Guidelines (Quick Reference), lock-file authorization; Lock File Management, regeneration conditions | Determine whether regeneration is expressly required; when required, confirm it follows an intentional provider-version change, provider addition/removal, or addition of an execution platform. Removing a platform alone and changing only the Terraform version are not listed triggers. |
| **T4: Avoid `terraform init -upgrade` without provider-update intent** | L2 | G: S/Lock File Management, `terraform init -upgrade` warning | Identify provider-update intent and avoid an unintended upgrade. |
| **T5: Review lock-file diffs after regeneration** | L2 | G: S/Lock File Management, post-regeneration instruction | Inspect the lock-file diff against the intended update before committing. T1 records the separate version-control requirement; no broader diff-acceptance criterion is supplied. |

#### Skill: Lock File CI Platform Coverage

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Include hashes for every CI platform used (SHOULD)** | L2 | G: S/Lock File Management | Identify actual CI platforms and use the corresponding `terraform providers lock` flags. |

#### Skill: Provider Aliasing

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Define provider configurations and aliases for the required distinctions** | L3 | G | Construct the necessary configurations. |
| **T2: Bind resources to their intended provider configurations** | L3 | G | Construct the actual provider references. |

#### Skill: Module Provider Configuration with configuration_aliases

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Declare expected configurations in `required_providers.configuration_aliases`** | L2 | G | Locate the prescribed declaration. |
| **T2: Include every provider alias used by the module** | L2 | G: S/Module Provider Configuration with `configuration_aliases`, required module alias list | Identify the aliases and list them. |

#### Skill: Module Provider Configuration with configuration_aliases — caller

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Map caller configurations to the expected aliases** | L3 | G: S/Module Provider Configuration with `configuration_aliases`, caller mapping requirement | Construct the correspondence despite potentially different names. |

#### Skill: AWS: Assume Role Configuration

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use temporary `assume_role` access in preference to static credentials** | L3 | G: S/AWS: Assume Role Configuration, temporary-credential recommendation | Construct the required role configuration. |
| **T2: Provide target-role trust permitting the source principal** | L3 | G | Construct the trust relationship naming the permitted account, role or user. |

#### Skill: Cross-Account Pattern Summary — Azure cross-subscription

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use separate providers with the required subscription identifiers** | L2 | G | Identify subscriptions and apply the mapped configuration pattern. |

#### Skill: Cross-Account Pattern Summary — GCP elevated cross-account access

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Select impersonation or a project-per-provider pattern** | IE/— | G | The table lists both options without complete selection criteria or express equivalence. The short-lived credential preference still applies separately. |

#### Skill: Security Considerations for Cross-Account Access

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Prefer short-lived credentials over static keys** | L3 | G: S/Security Considerations for Cross-Account Access, short-lived credential requirement | Implement the selected temporary credential mechanism. |
| **T2: Restrict cross-account identities to permissions needed for their tasks** | L3 | G: S/Security Considerations for Cross-Account Access, least-privilege requirement | Construct the rights needed by the actual identity. |
| **T3: Enable logging that identifies role assumption or impersonation** | L3 | G: S/Security Considerations for Cross-Account Access, audit-logging requirement | Construct the relevant audit configuration. |

#### Skill: Security Considerations for Cross-Account Access — module documentation

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Document the required cross-account pattern in the module README** | L3 | G: S/Security Considerations for Cross-Account Access, module README requirement | Describe the module's actual access arrangement. |

#### Skill: Security Considerations for Cross-Account Access — third parties

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use `external_id`** | L2 | G: S/Security Considerations for Cross-Account Access; AWS Example, third-party `external_id` requirement | Identify applicable third-party grants and supply the required identifier. |

### 2.12 Secrets, permissions and exposure

#### Skill: Secret Management

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Keep secrets and hardcoded sensitive credentials out of Terraform code** | L2 | G: S/Prohibited Patterns; Secret Management, secret and credential prohibitions | Identify prohibited values and locations. |
| **T2: Keep secrets out of version control** | L2 | G | Identify secret-bearing content before committing. |

#### Skill: No Secret Defaults

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Omit defaults on sensitive variables** | IE/— | G: S/No Secret Defaults; Variable Defaults | Identify sensitive variables and apply the prohibition. For optional sensitive variables, this conflicts with the required default; U4 records the unresolved acceptable-result set. |

#### Skill: Approved Secret Patterns

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Supply secrets through environment variables or secret managers** | L3 | G: S/Approved Secret Patterns, permitted delivery methods | Construct a permitted delivery mechanism for the actual secret. The patterns provide alternative implementations of a settled delivery restriction. |

#### Skill: Pattern 3: HashiCorp Vault (Provider-Agnostic)

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use the actual secret path with `/data/` for KV v2 and the stated key access** | L2 | G | Identify the engine version, path and key. |

#### Skill: IAM Policy Guidelines

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Avoid wildcard actions except when truly needed** | IE/— | G: S/IAM Policy Guidelines, wildcard-action exception | No governing test defines the broader exception. |

#### Skill: Sensitive Values in Meta-Arguments

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use nonsensitive identifiers and restrict sensitive references to resource attributes** | L3 | G | Construct a key/value representation satisfying the detailed requirement for keys and exposed count values. |
| **T2: Apply the prohibition on sensitive values in `for_each` and `count` expressions** | IE/— | G: S/Security (Quick Reference); Sensitive Values in Meta-Arguments | The Quick Reference prohibits sensitive values in either expression. The detailed section specifies sensitive-key and count exposure restrictions and demonstrates deriving a nonsensitive expression from a sensitive input. These sources support different acceptable configurations; no governing interpretation or ceiling is established. |

#### Skill: When to Use Ephemeral vs Sensitive

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Apply `ephemeral` when a value must not persist in state** | L2 | G: S/When to Use Ephemeral vs Sensitive | Classify values by the stated persistence need and apply the attribute. The separate sensitive-marking requirement is recorded in U1.3; this row does not infer a combined treatment when both needs apply. |
| **T2: Keep ephemeral values out of resource arguments that persist to state** | L2 | G: S/When to Use Ephemeral vs Sensitive; Ephemeral Values | Identify persistent resource arguments and apply the explicit prohibition. |

#### Skill: Use Cases for Ephemeral Values — older versions

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Implement additional state protection** | IE/— | G: S/Use Cases for Ephemeral Values; Ephemeral Values | The additional controls beyond the existing state requirements are unknown. |

#### Skill: Sensitive Output Exposure in CLI

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Prefer external secret managers for highly sensitive values** | IE/— | G: S/Sensitive Output Exposure in CLI, highly-sensitive-value recommendation | The heightened-sensitivity boundary is unknown. |
| **T2: Restrict consideration of `nonsensitive()` to explicitly necessary, understood exposure** | IE/— | G | The required understanding of consequences has no operational acceptance test. |

### 2.13 Scanning and testing

#### Skill: Security Scanning

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Integrate a security scanner into development** | L3 | G: S/Recommended Tools, scanner-integration recommendation | Construct an integration providing the stated scanning capability. The table does not require simultaneous use of every listed tool. |

#### Skill: Recommended Tools

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use `trivy`** | L2 | G | Identify the new-project condition and use the recommended scanner. |

#### Skill: Recommended Tools — existing tfsec workflows

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Plan migration to `trivy`** | IE/— | G: S/Recommended Tools, `trivy` migration recommendation | The intended destination is fixed, but the required contents or acceptance of the migration plan are unknown. |

#### Skill: Pre-commit Integration Example (POSIX-compatible Shell)

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Provide cross-platform repository-local wrappers** | L3 | G | Construct wrappers that avoid the prohibited shell assumptions. The more general wrapper properties apply separately below. |

#### Skill: Test File Naming

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use `.tftest.hcl` filenames** | L2 | G | Recognize files intended as Terraform tests and apply the extension. |

#### Skill: Test File Location

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Prefer the module's `tests/` directory** | L2 | G: S/Test File Location, recommended directory placement | Locate the module and use the stated recommended placement. Alongside-configuration placement is expressly presented as an alternative. |

#### Skill: Test Block Reference

**Note:** U1.5 records an unresolved home unit for the same Level 3 assertion task. This skill remains Level 3 under T1 if the task is placed here.

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Provide at least one named `run` scenario per test file** | L3 | G: S/Basic Test Structure; Test Structure; Test Block Reference, `run` row | Construct a scenario in the required form. U1.5 records the assertions-per-run placement issue. |

#### Skill: Negative Test Cases

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use `expect_failures` for negative tests** | L2 | G: S/Testing (Quick Reference) | Identify negative test cases and use `expect_failures` for the expected failures. |

#### Skill: Mock Providers

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Configure mock providers for unit testing without real infrastructure** | L3 | G | Construct the mocked values needed by the tested configuration. |

#### Skill: Mock Providers — Terraform 1.6.x

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use real credentials or skip provider-dependent tests** | IE/— | G | The guide does not supply selection criteria or declare these alternatives equivalent. |

#### Skill: Unit Tests

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Exercise configuration logic** | L3 | G | Construct tests of the relevant configuration behavior. |

#### Skill: Integration Tests

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Exercise actual infrastructure creation and destruction** | L3 | G | Construct the applicable infrastructure-behavior scenario. |
| **T2: Run integration tests in CI or before releases** | L2 | G: S/Integration Tests, final Best Practice paragraph | Select an allowed execution occasion and run the established integration tests. The source gives the two occasions but does not assign a test-design task here. |

#### Skill: Integration Tests — development cadence

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Run unit tests frequently during development** | IE/— | G | Neither frequency nor a prescribed triggering condition is given. |

#### Skill: What to Test

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Test computed locals and expressions** | L3 | G | Construct expected-result checks. |
| **T2: Test resource attributes against their expected configuration** | L3 | G | Construct assertions for the relevant attributes. |
| **T3: Test expected output values** | L3 | G | Construct output checks. U2 records the separate critical-output completion task and its scope. |
| **T4: Test module integration** | L3 | G | Construct checks of collaboration between modules. |
| **T5: Test boundary and edge cases** | L3 | G | Construct boundary inputs and expected results. |

### 2.14 Documentation

#### Skill: Module README Requirements

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Provide a minimal working usage example** | IE/— | G: S/Module README Requirements, working-example requirement | Runnable use is identifiable, but the minimum sufficient example is not defined. |
| **T2: Include every input with its description** | IE/L2 | G: S/Module README Requirements; README Template | Identify all input declarations and copy their descriptions into the prescribed table. The recommended `terraform-docs` generator may supply the table, but the guide gives no invocation or sufficiency guarantee. |
| **T3: Include every output with its description** | IE/L2 | G: S/Module README Requirements; README Template | Identify all output declarations and copy their descriptions into the prescribed table. The recommended `terraform-docs` generator may supply the table, but the guide gives no invocation or sufficiency guarantee. |

#### Skill: Inline Comment Conventions

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Explain reasons rather than merely restating code** | L3 | G: S/Inline Comment Conventions, why-not-what recommendation | Compose the rationale for the described decision. |

#### Skill: TODO Comment Format

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Provide username or team attribution under the applicable rule** | IE/— | G | No rule settles when the latter satisfies the username recommendation. |
| **T2: Supply context for the TODO** | IE/— | G | The necessary contextual content is unspecified. |

#### Skill: Terraform Registry Documentation URLs

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use `latest` in the prescribed provider or module documentation position** | L2 | G: S/Terraform Registry Documentation URLs, navigation-comment rule | Identify URLs in navigation comments, classify provider/module paths and replace only the version segment. |
| **T2: Allow pinned navigation references only in labeled examples illustrating this noncompliance** | L2 | G: S/Terraform Registry Documentation URLs, labeled noncompliance-example exception | Apply the stated documentation exception. |
| **T3: Preserve intentional executable version pinning** | L2 | G: S/Terraform Registry Documentation URLs, executable-configuration exception | Distinguish executable configuration and lock file content from navigation comments. |

#### Skill: Error Message Best Practices

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Tell the user how to correct the failure** | L3 | G: S/Error Message Best Practices, corrective-instruction requirement | Compose a corrective instruction for the actual failed condition. |
| **T2: Reference valid choices or acceptable ranges** | L3 | G: S/Error Message Best Practices, valid-choice and acceptable-range requirement | Compose the relevant options or range into the explanation. |

### 2.15 Pre-commit, integration and completion

#### Skill: Pre-commit Discipline for Terraform

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Include Terraform formatting checks** | L3 | G: S/Pre-commit Discipline for Terraform | Construct the hook integration around the named formatter. |
| **T2: Include Terraform validation** | L3 | G: S/Pre-commit Discipline for Terraform | Construct the validation hook. |
| **T3: Include TFLint** | L3 | G: S/Pre-commit Discipline for Terraform | Construct the lint hook. |
| **T4: Include the optional recommended security scan** | L3 | G: S/Pre-commit Discipline for Terraform | Construct the applicable scanner integration. |

These hook configuration tasks apply to authors establishing a pre-commit toolchain. The guide does not assign a separate duty to install unavailable tools.

#### Skill: Cross-platform Hook Execution

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Provide cross-platform hooks without unjustified POSIX assumptions** | L3 | G | Construct a compatible execution arrangement respecting explicitly required runtimes. |
| **T2: Prefer local hooks or wrappers in an already required runtime** | L3 | G | Construct the local implementation around the repository's runtime requirements. |

#### Skill: Cross-platform Hook Execution — wrappers

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Fail with clear installation guidance for missing tools** | IE/— | G | Failure and installation advice are required, but message clarity is undefined. |

#### Skill: Cross-platform Hook Execution — shell-based collections

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Document supported Windows shells and Git Bash or WSL assumptions** | L3 | G | Describe the actual supported execution conditions. |

#### Skill: Workflow: Local checks and commit

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Run recursive formatting before validation** | L1 | G: S/Workflow | Execute the supplied `terraform fmt -recursive` command at the stated point. |
| **T2: Run Terraform validation before hooks** | L1 | G: S/Workflow | Execute `terraform validate` at the stated point. |
| **T3: Run local pre-commit checks before committing** | L1 | G: S/Workflow | Execute `pre-commit run --all-files`. |
| **T4: Review all automatic fixes** | L2 | G: S/Workflow | Identify and inspect the generated changes. |
| **T5: Include all auto-fixes in the change's commit** | L2 | G: S/Workflow | Identify the fixes and supply the Git operation absent from the source. |

#### Skill: Workflow: Push

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Push the change to the configured Git remote** | L2 | G: S/Workflow | Identify the configured destination and perform the prescribed push. |

#### Skill: TFLint Configuration

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Review the template for the project's provider requirements** | L2 | G: S/TFLint Configuration | Identify project providers and compare the template with their requirements. |
| **T2: Customize `.tflint.hcl` accordingly** | L3 | G: S/TFLint Configuration | Construct the project-specific configuration. |
| **T3: Enable applicable commented provider plugins** | L2 | G: S/TFLint Configuration | Identify provider use and enable the corresponding listed plugins. |

These TFLint configuration tasks apply to projects adopting the template. The guide does not assign a separate duty to install an unavailable executable.

#### Skill: TFLint Configuration — plugin versions

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Verify current stable plugin versions through the named registry** | L2 | G: S/TFLint Configuration; external reference | Search for the applicable current release and compare it. The pinned guide does not identify the actual latest versions. |

#### Skill: CI Workflow Integration

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Implement automatic recursive format checking** | L3 | G: S/CI Workflow Integration, recursive-format job requirement | Construct the selected host's workflow integration for the specified command. |
| **T2: Initialize and validate every Terraform directory** | L3 | G: S/CI Workflow Integration, directory iteration and validation requirements | Implement directory coverage and the command sequence. |
| **T3: Run TFLint with the repository configuration** | L3 | G: S/CI Workflow Integration, TFLint job requirement | Construct the applicable job. |
| **T4: Run Terraform tests for directories containing test files** | L3 | G: S/CI Workflow Integration, conditional Terraform-test job requirement | Construct the conditional directory and job logic. |
| **T5: Enforce format-before-validation and validation-before-lint/test ordering** | L3 | G: S/CI Workflow Integration, workflow job-order requirement | Design the host-specific job dependencies. |

#### Skill: Done — Code Quality

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Make all code pass `terraform validate`** | IE/— | C: S/"Done" Definition for Terraform Changes, Code Quality; adopting-project validation check | The guide assigns the passing result. The adopting project's check rules and diagnostic repair requirements are not supplied. |
| **T2: Resolve TFLint errors** | IE/— | M: S/"Done" Definition for Terraform Changes, Code Quality; TFLint Configuration; adopting-project TFLint checks | The guide assigns the passing result and supplies configuration requirements. The active provider rules and diagnostic repair coverage also depend on the adopting project's automated check and are not supplied. |
| **T3: Make pre-commit hooks pass** | IE/— | C: S/"Done" Definition for Terraform Changes, Code Quality; adopting-project pre-commit check definitions | The guide assigns the passing result, but the applicable hooks and their complete rules or repair reports are not supplied. |

#### Skill: Done — Security

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Make security scanning pass** | IE/— | C: S/"Done" Definition for Terraform Changes, Security; adopting-project scanner checks | The guide assigns the passing result, but the selected scanner, applicable policies, thresholds and remediation evidence are not supplied. |

#### Skill: Done — Version Control

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Use descriptive commit messages** | IE/— | G | Descriptiveness has no stated acceptance test. |

#### Skill: Done — CI/CD

**Note:** U6 records whether completion also assigns a separate plan-review result to changes with an applicable pipeline.

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Establish a passing CI pipeline** | IE/— | M: S/"Done" Definition for Terraform Changes, CI/CD; CI Workflow Integration; adopting-project CI checks | The completion checklist assigns the passing result. The guide also defines workflow jobs and order; the adopting project's additional checks and their complete acceptance criteria are not supplied. |

### 2.16 Deviations and applicable repository governance

#### Skill: Applicability and Precedence

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Preserve applicable repository-wide requirements** | IE/— | G | The actual additional requirements, if any, and their prescribed reader work are unknown. Their continued force is expressly established. |

#### Skill: Scope Exceptions & Deviations from Standards

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Provide a business, technical or organizational justification** | L3 | G | Compose the reason within the stated content categories. |

#### Skill: Scope Exceptions & Deviations from Standards — repository governance

| Task | Outcome | Basis/source | Reader supplies |
| --- | --- | --- | --- |
| **T1: Follow the adopting repository's governance and authorization process** | IE/— | G | The governing process, required steps and evidence of authorization are unknown. |

## Unresolved Tasks and Task Sets

These entries are kept outside stable skill membership. Each entry identifies its evidence basis and sources. Guide-based entries cite `S`; CI-only and mixed entries identify the relevant CI source and distinguish the task-assignment source from the criteria source. Outcomes are derived independently of the placement question.

### U1: 3.1 Unresolved home units and scope

**Evidence basis:** Guide-based, `S`. Each task below cites its specific guide headings.

| Task and outcome | Why placement is unresolved | Supported readings, contribution and possible effect |
| --- | --- | --- |
| U1.1: Use `#` for single-line comments — **L2** | *Formatting and Style → Comment Style*, single-line paragraph, and *Documentation Standards → Inline Comment Conventions → Single-Line Comments* both state the complete rule. | Under either heading, identify a single-line comment and use the specified delimiter. The candidate formatting skill already has an unbounded gap. A separate documentation *Single-Line Comments* skill would be L2. |
| U1.2: Use `/* */` for applicable multiline explanations — **L2** | *Comment Style*, multiline paragraph, and *Block Comments* independently give the form. | Both readings require identifying multiline explanations and using the delimiter. The unresolved sparing-use standard remains a separate property under the fully elaborated formatting rule. |
| U1.3: Mark every variable containing sensitive data `sensitive = true`, including ephemeral variables — **L2** | *Sensitive Variable Marking* and *Sensitive Marking Requirements* define the complete requirement; the Quick Reference and Done checklist repeat it. | Identify sensitive values and apply the required flag. Examples that omit the flag do not establish an exemption from the universal requirement. Either source home yields Level 2. |
| U1.4: Place required arguments before optional arguments — **L2** | *Meta-Argument Ordering*, items 2–3, and *Argument Ordering*, item 1, both define the result. | Identify required versus defaulted arguments and apply the ordering. Both candidate skills have other unbounded evidence gaps, so neither gains a defensible numeric outcome through this placement. |
| U1.5: Include at least one assertion in every run — **L3** | *Testing (Quick Reference)*, *Test Block Reference*, assert row, and *Test Assertions*, opening sentence, state the complete rule. | The negative-validation example does not state an exception; under rubric §3.2, an illustrative omission does not create one. Both home-unit readings require designing an assertion condition and failure message, so the task is Level 3. *Test Block Reference* remains Level 3 under T1 if U1.5 is placed there; a separate *Test Assertions* skill would be Level 3. |

### U2: Test-coverage scope and task partition

**Disputed task set:** Whether the untagged completion checklist makes variable-validation and critical-output coverage apply to every change, beyond the narrower test-file and module scopes.

**Basis and citations:** Mixed by task. U2.1 is Guide-based, with `S` citations to Applicability and Precedence, Testing (Quick Reference), Module Tests, Testing Variable Validation, What to Test, CI Workflow Integration, and Done — Testing. U2.2 is CI-only: `S`, Done — Testing assigns the passing result; adopting-project test definitions supply its unavailable criteria.

**Status:** Unresolved applicability. The set has no numeric rating.
**Ceiling:** None established.

The Quick Reference assigns scope tags to test and module requirements. *Module Tests* requires module test coverage. *Done — Testing* repeats some coverage requirements without a scope tag. The sources support two readings of that completion checklist.

#### Invariant tasks

| Task | Outcome | Basis and remaining contribution |
| --- | --- | --- |
| Module Tests T1: Include the supplied test directory. | L1 | G: S/Module Tests. Create the specified directory. |
| Module Tests T2: Supply corresponding module tests. | L3 | G: S/Module Tests. Construct test scenarios and assertions for the module's behavior. |
| Module Tests T3: Cover valid module inputs. | L3 | G: S/Module Tests. Construct accepted-input cases and assertions. |
| Module Tests T4: Cover invalid module inputs. | L3 | G: S/Module Tests. Construct rejected-input cases and assertions. |
| Testing Variable Validation T1: Construct tests for custom variable-validation rules. | L3 | G: S/Testing Variable Validation; What to Test. Construct accepted and rejected inputs and checks for the specified rules. The disputed reading changes this task's applicability, not its result. |
| U2.1: Test critical outputs. | IE/— | G: S/Module Tests; Done — Testing. The guide does not define which outputs are critical or what coverage is sufficient. |
| U2.2: Make the required native tests pass for the completed change. | IE/— | C: S/"Done" Definition for Terraform Changes, Testing; adopting-project test definitions, not supplied. The guide assigns the result, but the project's test assertions and repair requirements are unavailable. This is distinct from designing the CI workflow and carries no directory condition inferred from that workflow. |

The Terraform test command is part of **CI Workflow Integration** T4, which constructs conditional CI execution for directories containing test files. That Level 3 task is not a manual Level 1 execution task. The guide does not separately assign readers a local test-run task.

#### Partition A — Coverage follows the scoped test and module requirements

| Candidate skill | Tasks and applicability | Candidate skill outcome |
| --- | --- | --- |
| **Module Tests** | T1–T4 and U2.1; module test coverage applies to module test-authoring work. | **Insufficient evidence**; U2.1 has no ceiling and determines the result. |
| **Testing Variable Validation** | T1 applies when authoring tests for custom validation rules. | **Level 3**, determined by T1. |
| **Done — Testing** | U2.2 applies to changes with native tests. | **Insufficient evidence**, determined by U2.2. |

#### Partition B — The completion checklist adds change-wide coverage

| Candidate skill | Tasks and applicability | Candidate skill outcome |
| --- | --- | --- |
| **Module Tests** | T1–T4; module test coverage remains scoped to module test-authoring work. | **Level 3**, determined by T2–T4. |
| **Testing Variable Validation** | The same T1 applies to every completed change when custom validation rules are present. | **Level 3**, determined by T1; applicability is broader than in Partition A. |
| **Done — Testing** | U2.1 and U2.2 apply to every completed change with the relevant coverage or tests. | **Insufficient evidence**; U2.1 and U2.2 prevent a supported rating. |

These candidate skills do not have stable task membership or applicability across both partitions. Do not publish them as stable skill rows. Keep the invariant tasks once above and use these candidate outcomes only to show the effects of the unresolved partition. The profile does not infer tool installation or local test execution from the completion checklist. The test command used to design CI remains a separate task under **CI Workflow Integration**.

Other completion-checklist items remain with an existing skill when they assign the same result under the same applicability conditions. The checklist's grouping alone does not create a combined skill. Testing remains here because its coverage applicability is genuinely unresolved.

### U4: 3.4 Other material conflicts

The following are outcome problems rather than alternative task partitions. They are retained in their task rows in the **Task Evidence** section above.

- **Optional sensitive defaults.** *Variable Defaults* requires defaults on optional variables, while *No Secret Defaults* forbids defaults on sensitive variables. The guide supplies no explicit intersection rule.
- **Resource ordering.** *Meta-Argument Ordering*, *Argument Ordering* and *Nested Block Placement* present incompatible normative ordering evidence for `lifecycle` and `tags`.
- **Sensitive repetition expressions.** The Quick Reference prohibits sensitive values in `for_each` and `count` expressions, while the detailed section describes narrower restrictions and shows a derived nonsensitive expression. The acceptable configurations differ; **Sensitive Values in Meta-Arguments T2** is Insufficient evidence with no ceiling.
- **Lock-file update method.** *Version Upgrade Requirements* requires an update after Terraform-version changes. *Lock File Management* lists the circumstances for regeneration and recommends `terraform providers lock`, but the guide does not state whether that command or another method performs a Terraform-version-only update. This is an unresolved method gap, not evidence that regeneration is required.

Conflicting simultaneous requirements are not resolved by assuming that readers may choose which requirement to disregard.

### U5: Required tag values on GCP labels

**Task:** Determine whether GCP labels satisfy the required tag fields and, if so, map each required field to its lowercase GCP label key.

**Evidence:** Guide-based, `S`, Required Tags; Default Tags Configuration; Local Tags Pattern; and Provider Configuration File.

**Status:** Applicability and home unit are unresolved. If the task applies, its outcome is IE/—; no task ceiling is established.

The guide specifies mixed-case required tag fields and separately requires lowercase GCP label keys. It does not say whether GCP labels satisfy the required-tag rule or how the keys map.

| Reading | Required result and outcome | Effect on candidate skills |
| --- | --- | --- |
| Required tags and GCP labels are separate properties | The label-mapping task does not apply. | **Required Tags** remains IE/— from T1; **Local Tags Pattern — GCP** remains L3 from T1; **Local Tags Pattern — GCP label syntax** remains L2. |
| GCP labels implement the required tagging information | Map the required fields to lowercase GCP label keys. The task is IE/— because the mapping and precedence rule are missing. | Its home unit may be **Required Tags** or **Local Tags Pattern — GCP**. **Required Tags** remains IE/— from T1 either way. If the task belongs to **Local Tags Pattern — GCP**, that skill remains IE/— while the mapping is unresolved; its L3 T1 does not give U5 a ceiling. If the task belongs to **Required Tags**, **Local Tags Pattern — GCP** remains L3. **Local Tags Pattern — GCP label syntax** remains L2. |

### U6: Completion review and pre-apply review

**Task:** Compare planned actions and changed attributes with intended changes, and identify unexpected changes.

**Status:** Unresolved task partition. No ceiling is established.

**Evidence:** Guide-based, `S`, Reviewing Plan Output, plan symbols and warning signs; State Management (Quick Reference); and Done — CI/CD.

The guide assigns a plan review before apply and separately lists a reviewed plan with no unexpected changes as a completion condition. It does not establish whether the completion condition is the same review result or a separate result for changes that are not applied.

| Reading | Required result and outcome | Candidate placement |
| --- | --- | --- |
| One review result | Use the same L2 comparison as **Reviewing Plan Output T2** before applying and to satisfy completion. The skill remains IE/— because T1's threshold for disproportionate change counts is undefined. | **Reviewing Plan Output**. |
| Separate operational and completion results | Keep the pre-apply review under **Reviewing Plan Output**. Use the same L2 comparison for the completion plan. | **Plan review for completed Terraform changes** is a candidate Level 2 skill, determined by this task and sourced to **Done — CI/CD**. The existing **Done — CI/CD** skill remains IE/— because its passing-pipeline task is unresolved. |

### U7: General backup trigger for risky operations

**Task:** Create a manual state backup before risky operations beyond the specifically named upgrade, refactoring and exceptional-state cases.

**Outcome:** IE/—. No ceiling is established.

**Evidence:** Guide-based, `S`, State Management (Quick Reference), Version Upgrade Requirements and Manual State Backup.

The general checklist recommends backups before risky operations. The detailed procedure names major upgrades, refactors and exceptional state operations without saying these are the complete risk cases.

| Reading | Remaining contribution | Candidate placement |
| --- | --- | --- |
| The named operations are the operative cases | Identify the named operation and use the prescribed manual backup workflow. The existing workflow evidence gaps remain. | **Manual State Backup**, IE/—. |
| The general recommendation also covers additional risky operations | Identify other qualifying operations and create a backup. The risk criterion and applicable backup method are unknown. | **Manual State Backup**, IE/—, or a separate **Additional risky-operation backups** candidate, IE/—. |

The unresolved task is not published as a stable **State Backup Triggers** skill. The existing **Manual State Backup** skill is affected under either reading and remains IE/—.

## Interpretation Notes

The supplied rubric supports a **conditional, source-based assessment** of this guide. It distinguishes mechanical execution, classification, construction and express delegation without requiring assumptions about existing Terraform expertise.

There are, however, limits on a fully resolved profile at this revision.

1. **Repeated complete requirements sometimes have no unique home.** The guide places complete rules in multiple specific headings without identifying a governing unit. Rubric §6.3 accommodates this through unresolved placement. The earlier lock-file partition that combined provider updates with Terraform-version-only updates is rejected: the latter has a separate applicability condition and unresolved method, while provider-lock commitment and provider-triggered regeneration remain supported at Level 2.
2. **Some completion requirements omit the scope tags used elsewhere.** The relationship between per-test, per-module and whole-change coverage obligations is not fully established. This prevents a unique partition for the identified coverage tasks.
3. **The adopting environment supplies information absent from the cited sources.** Actual scanner rules, hooks, provider schemas, incident procedures, custody policies, authorization records and project tests are unknown. Their absence matters where the remaining contribution could change between applying a fixed treatment and constructing a repair or satisfying an unspecified criterion.
4. **Normative examples and prose sometimes conflict.** The source supplies no general precedence rule resolving those conflicts. Treating the examples as authoritative only when convenient would produce an unsupported result.
5. **Several qualitative requirements lack acceptance criteria.** Words such as “descriptive,” “minimal,” “critical,” “sparingly” and “clear” do not establish delegated decision authority. They receive evidence gaps where the missing standard materially affects the task.

The rubric itself does not require an additional capability level or a shared Terraform prerequisite to represent these cases. The remaining limits concern the available evidence and the guide's organization.

The profile is specific to the supplied guide revision and reader conditions. It has no overall skill score.

### Shared level summary

Each level describes the highest kind of contribution the guide leaves to its intended reader for a task result.

| Level | Reader contribution |
| --- | --- |
| 1 | Execute fully specified steps. A choice among alternatives is Level 1 only when each complete option is supplied or mechanically derivable and the source declares the options equally acceptable. |
| 2 | Locate or classify cases, retrieve fixed facts, and apply stated rules. |
| 3 | Construct a result whose form is open while the source settles its acceptance criteria. |
| 4 | Set or reconcile acceptance criteria only when the source delegates that authority. |

Derive a skill outcome from the highest level among its tasks. If an Insufficient evidence task or unresolved placement could raise or change that outcome, publish Insufficient evidence and state the supported ceiling, if any. A ceiling limits the supported level without assigning a rating. Unresolved means task placement, applicability, or task boundaries remain open. All four levels remain defined; unused levels are not evidence gaps.

These ratings describe expected work under this guide revision and stated conditions. They do not rate a person or measure ability, experience, difficulty, effort, or time. The skills, evidence, examples and ratings are specific to this repository. Equal levels across languages do not make tasks equivalent. Do not compare, rank, aggregate, or combine outcomes across skills, repositories, or domains.
