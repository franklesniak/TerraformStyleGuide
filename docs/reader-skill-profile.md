<!-- markdownlint-disable MD013 -->

# Reader Profile: Terraform Writing Style

## Metadata

- **Status:** Active
- **Owner:** Repository Maintainers
- **Last Updated:** 2026-12-19
- **Scope:** Expected reader contribution when authoring Terraform changes and their applicable validation under Terraform Writing Style.

## Profile Scope

- **Rubric:** [Reader Capability Rubric for Technical Style Guides](reader-skill-rating-scale.md), Version 1.0.20261219.0. Canonical path PSStyleGuide/docs/reader-skill-rating-scale.md. SHA-256 `3E3905F75F886AE1865707C28AA23E9832827F232733B2932C16BC06D84788CF`.
- **Guide sources:** [Terraform Writing Style](../STYLE_GUIDE.md). Line citations identify the guide at the source revision below.
- **Incorporated external sources:** [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) defines guide keywords under **Keywords** (22–24). Major upgrades require the version-specific [Terraform upgrade guide](https://developer.hashicorp.com/terraform) (**Version Upgrade Requirements**, 222–229). Provider-specific TFLint plugin versions come from the [TFLint Ruleset Registry](https://github.com/terraform-linters) (**TFLint Configuration**, 4374–4386).
- **Source revision:** Commit `48bcb8166d9e451fb03c06c6e763a23aa0e77d3e`, tree `79ccb6b5d226979f13d0f07052644c8beee7d603`.
- **Reader audience:** A typical human author applying the guide to covered Terraform changes in an adopting project. The guide also addresses large language models (LLMs) in its Quick Reference Checklist and Code Authoring Guidelines; this profile is limited to human readers and does not rate LLM capability. See `STYLE_GUIDE.md`, lines 7–35, 28, and 184–195.
- **Audience interpretations considered:** Minimal baseline only. The guide distinguishes module, root, and test work. Restore operations name an authorized operator and backend custodian; this author profile covers backups for the author's change, not incident restores or custodian duties. See `STYLE_GUIDE.md`, lines 30–35 and 2710–2763.
- **Applicability conditions:** Covered Terraform files include `.tf`, `.tfvars`, `.tftest.hcl`, `.tf.json`, `.tftpl`, and `.tfbackend`. Apply the relevant scope tags and explicit conditions. Optional tools and surfaces apply with adoption or use as stated. Adopting-repository requirements remain in force. See `STYLE_GUIDE.md`, lines 7–35.
- **Shared baseline:** Minimal baseline. The guide establishes no whole-audience Terraform prerequisite. This baseline covers reading the guide, editing covered files, using a spelled-out command and viewing its output, and following an explicit reference. Authoring configuration or knowing how to interpret a Terraform plan is assessed through the applicable task.
- **Permitted lookups:** Default: available guide sources. Default: assigned or visible check output. Default: public official docs and built-in help for guide-named languages, formats, and tools. Supplied project inputs/requirements are task inputs. Explicit permissions: lock-task CI platforms and TFLint registry versions. See `STYLE_GUIDE.md`, lines 184–195, 3111–3133, and 4374–4386.
- **Lookups not permitted:** None stated.
- **Mandatory methods and workflow constraints:** Run prescribed checks and review auto-fixes before commit; review plans before apply. Follow scoped refactor, import, backup, and bootstrap workflows. Backend and lock-file changes follow the guide's authorization and trigger rules. See `STYLE_GUIDE.md`, lines 184–195, 1878–1987, 2105–2200, 2710–2754, 2935–2956, 3111–3133, and 4325–4355.

The guide generator and Markdown checks are contributor duties (`CONTRIBUTING.md`, **Regenerate and publish the style guide artifacts**; `build.yml`; `markdownlint.yml`). Terraform pre-commit, test, and CI duties come from the adopting-project guide.

Guide sections: [Quick Reference Checklist](../STYLE_GUIDE.md#quick-reference-checklist), [Resource Configuration](../STYLE_GUIDE.md#resource-configuration), [Module Design](../STYLE_GUIDE.md#module-design), [State Management](../STYLE_GUIDE.md#state-management), [Testing with Terraform Test](../STYLE_GUIDE.md#testing-with-terraform-test), and [Pre-commit Discipline for Terraform](../STYLE_GUIDE.md#pre-commit-discipline-for-terraform).

## Skills

### Skill: Code Authoring Guidelines

- **Applicability conditions:** All authors.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 184–195, 191–193.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Produce minimal, reproducible, documented code and provider-agnostic examples when the provider is unknown.
- **Evidence gaps:** Produce minimal, reproducible, documented code and provider-agnostic examples when the provider is unknown.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Check proposed providers, modules, and required values against confirmed project requirements. | Level 2 | Guide-based: `STYLE_GUIDE.md` 184–195. | Identify missing or unconfirmed facts. Ask for or verify them before use. |
| Restrict backend alterations and lock-file alterations to explicitly required changes. | Level 2 | Guide-based: `STYLE_GUIDE.md` 184–195. | Identify which files or settings are affected, then check the request and any rule that requires a change. |
| Produce minimal, reproducible, documented code and provider-agnostic examples when the provider is unknown. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 191–193. | The guide fixes when provider choice must be documented. The general minimum for minimal, reproducible, and well-documented code could change the author's remaining work. |

### Skill: Terraform Version Requirements

- **Applicability conditions:** When choosing features on a declared Terraform version.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 199–218.
- **Skill rating:** Level 2
- **Determining tasks:** Verify that used Terraform features are available on the target version.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Verify that used Terraform features are available on the target version. | Level 2 | Guide-based: `STYLE_GUIDE.md` 199–218. | Identify the constructs and retrieve their minimum versions from the guide's table. |

### Skill: Version Upgrade Requirements

- **Applicability conditions:** When upgrading the Terraform CLI version.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 222–229.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Update and commit `.terraform.lock.hcl` after a Terraform CLI version change.
- **Evidence gaps:** Update and commit `.terraform.lock.hcl` after a Terraform version change.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Test the Terraform version upgrade in a non-production environment first. | Level 2 | Guide-based: `STYLE_GUIDE.md` 222–229. | Identify the non-production environment and perform the required upgrade test there before production. |
| Update and commit `.terraform.lock.hcl` after a Terraform version change. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 222–229 and 3111–3133. | The upgrade rule requires the update, while the lock-file rule permits regeneration only for provider or execution-platform changes; the guide gives no method for a CLI-only change. |

### Skill: Non-major Version Upgrade Backup

- **Applicability conditions:** When preparing a non-major Terraform CLI version upgrade.
- **Grouping basis:** The backup requirement in `STYLE_GUIDE.md`, **Version Upgrade Requirements**, lines 222–229; the detailed **Manual State Backup** procedure applies explicitly to major upgrades, refactors, and exceptional state operations.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Back up state before a non-major Terraform version upgrade.
- **Evidence gaps:** Back up state before a non-major Terraform version upgrade.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Back up state before a non-major Terraform version upgrade. | Insufficient evidence (no ceiling). | Guide-based. `STYLE_GUIDE.md`, **Version Upgrade Requirements**, lines 222–229, and **Manual State Backup**, lines 2710–2754. | The general requirement includes non-major upgrades, but the only detailed backup procedure is expressly scoped to major upgrades, refactors, and exceptional state operations. |

### Skill: Major Version Upgrade Guide Review

- **Applicability conditions:** When performing a major Terraform CLI version upgrade.
- **Grouping basis:** The major-upgrade requirement in `STYLE_GUIDE.md`, **Version Upgrade Requirements**, lines 222–229; its applicability differs from other upgrade tasks.
- **Skill rating:** Level 2
- **Determining tasks:** Review the official upgrade guide for the major version change.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Review the official upgrade guide for the major version change. | Level 2 | Guide-based: `STYLE_GUIDE.md` 222–229. | Identify the major upgrade and retrieve the applicable official guide. |

### Skill: Terraform fmt Compliance

- **Applicability conditions:** All Terraform changes.
- **Grouping basis:** The formatting requirement and done-definition check in `STYLE_GUIDE.md`, lines 235–249 and 4407–4409.
- **Skill rating:** Level 1
- **Determining tasks:** Format covered code and run the recursive format verification.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Format covered code and run the recursive format verification. | Level 1 | Guide-based: `STYLE_GUIDE.md` 235–249 and 4407–4409. | Use the supplied formatter and check commands. The method fixes formatting where its settings govern the result. |

### Skill: Indentation Rules

- **Applicability conditions:** All Terraform files with indentation.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 260–279.
- **Skill rating:** Level 2
- **Determining tasks:** Use consistent two-space indentation for nested code.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use consistent two-space indentation for nested code. | Level 2 | Guide-based: `STYLE_GUIDE.md` 260–279. | Identify nesting and apply the stated count and tab rule. |

### Skill: File Encoding

- **Applicability conditions:** All Terraform files.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 281–283.
- **Skill rating:** Level 1
- **Determining tasks:** Save the Terraform file as UTF-8 without BOM.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Save the Terraform file as UTF-8 without BOM. | Level 1 | Guide-based: `STYLE_GUIDE.md` 281–283. | Apply the one prescribed encoding. |

### Skill: File Endings

- **Applicability conditions:** All Terraform files.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 285–287.
- **Skill rating:** Level 1
- **Determining tasks:** End each file with a single newline and no trailing blank line.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| End each file with a single newline and no trailing blank line. | Level 1 | Guide-based: `STYLE_GUIDE.md` 285–287. | Apply a mechanically determined final line-terminator form. |

### Skill: Line Length

- **Applicability conditions:** All Terraform files.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 289–295.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Wrap lines under the 120-character guidance and retain applicable exceptions.
- **Evidence gaps:** Wrap lines under the 120-character guidance and retain applicable exceptions.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Wrap lines under the 120-character guidance and retain applicable exceptions. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 289–295. | The count and URL exception are fixed. Splittability and loss of readability are materially unsettled for the other exceptions. |

### Skill: Blank Line Usage

- **Applicability conditions:** All Terraform files.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 297–305.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Use blank lines to divide resource blocks, logical sections, and related arguments.
- **Evidence gaps:** Use blank lines to divide resource blocks, logical sections, and related arguments.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Remove spaces and tabs from blank lines. | Level 1 | Guide-based: `STYLE_GUIDE.md` 297–305. | Find whitespace-only lines and make them empty. |
| Use blank lines to divide resource blocks, logical sections, and related arguments. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 297–305. | Resource boundaries are identifiable. The logical-section and related-argument criteria can change the acceptable grouping. |

### Skill: Comment Style

- **Applicability conditions:** When authoring Terraform comments.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 307–336.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Use a block comment sparingly when a single-line comment is insufficient.
- **Evidence gaps:** Use a block comment sparingly when a single-line comment is insufficient.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Apply the appropriate comment syntax and put single-line comments above the associated code. | Level 2 | Guide-based: `STYLE_GUIDE.md` 307–336. | Identify the comment form and associated code. Use the stated placement and syntax. |
| Use a block comment sparingly when a single-line comment is insufficient. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 307–336. | The guide gives forms but does not settle the sufficiency threshold. |

### Skill: Resource Naming

- **Applicability conditions:** When naming resources.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 340–357.
- **Skill rating:** Level 3
- **Determining tasks:** Compose descriptive resource names following snake_case and purpose or parent patterns.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Compose descriptive resource names following snake_case and purpose or parent patterns. | Level 3 | Guide-based: `STYLE_GUIDE.md` 340–357. | Choose words from the resource's supplied purpose and relationship, then construct the name. |

### Skill: Variable Naming

- **Applicability conditions:** When naming variables.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 359–390.
- **Skill rating:** Level 3
- **Determining tasks:** Compose descriptive variable names in snake_case.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Compose descriptive variable names in snake_case. | Level 3 | Guide-based: `STYLE_GUIDE.md` 359–390. | Use the variable's role and the guide's patterns to produce the name. |

### Skill: Output Naming

- **Applicability conditions:** When naming outputs.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 391–401.
- **Skill rating:** Level 2
- **Determining tasks:** Use snake_case and follow the exposed attribute's prescribed naming pattern.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use snake_case and follow the exposed attribute's prescribed naming pattern. | Level 2 | Guide-based: `STYLE_GUIDE.md` 391–401. | Locate the exposed attribute and apply the naming form. |

### Skill: Module Naming

- **Applicability conditions:** For reusable modules.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 403–424.
- **Skill rating:** Level 3
- **Determining tasks:** Compose module-directory names using lowercase hyphen-separated words.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Compose module-directory names using lowercase hyphen-separated words. | Level 3 | Guide-based: `STYLE_GUIDE.md` 403–424. | Construct a name for the module role using the required form. |

### Skill: Data Source Naming

- **Applicability conditions:** When naming data sources.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 426–448.
- **Skill rating:** Level 3
- **Determining tasks:** Add a purpose-based prefix when more than one data source of the same type is present.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Add a purpose-based prefix when more than one data source of the same type is present. | Level 3 | Guide-based: `STYLE_GUIDE.md` 426–448. | Identify recurring source types and compose useful role prefixes within the supplied pattern. |

### Skill: Local Value Naming

- **Applicability conditions:** When naming local values.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 450–464.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Choose a descriptive name for each value.
- **Evidence gaps:** Choose a descriptive name for each local value.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use `snake_case` for local value names. | Level 2 | Guide-based: `STYLE_GUIDE.md` 450–464. | Identify local-value declarations and apply the stated naming form. |
| Choose a descriptive name for each local value. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 450–464. | The guide provides examples but does not define the required degree of description or delegate that criterion to the author. |

### Skill: Boolean Naming Patterns

- **Applicability conditions:** When naming Boolean variables or locals.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 466–474.
- **Skill rating:** Level 2
- **Determining tasks:** Use the prescribed prefix for flags, state checks, or presence checks.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use the prescribed prefix for flags, state checks, or presence checks. | Level 2 | Guide-based: `STYLE_GUIDE.md` 466–474. | Classify the Boolean contract and select the matching prefix. The descriptive name belongs to its separate naming task. |

### Skill: Globally Unique Resource Names

- **Applicability conditions:** When provisioning a resource with a globally unique name.
- **Grouping basis:** The defining requirement unit and quick reference in `STYLE_GUIDE.md`, lines 56 and 476–507.
- **Skill rating:** Level 3
- **Determining tasks:** Construct a name using a stable random suffix or organizational prefix.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct a name using a stable random suffix or organizational prefix. | Level 3 | Guide-based: `STYLE_GUIDE.md` 56 and 476–507. | Identify the provider's applicable resource constraint and compose the name and pattern for the intended resource. |

### Skill: Provider Configuration File

- **Applicability conditions:** For root configurations.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 508–530.
- **Skill rating:** Level 3
- **Determining tasks:** Provide provider settings in providers.tf.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Provide provider settings in providers.tf. | Level 3 | Guide-based: `STYLE_GUIDE.md` 508–530. | Place the settings in the named file and construct provider-specific configuration using confirmed project values. |

### Skill: Root Remote Backend Configuration

- **Applicability conditions:** For every root module, including projects whose state is managed by an approved orchestration platform.
- **Grouping basis:** The root backend requirement in `STYLE_GUIDE.md`, lines 127, 532–554, and 1995–2050.
- **Skill rating:** Level 3
- **Determining tasks:** Configure a remote backend for root modules or use the guide-permitted managed state approach.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Configure remote state for every root module, using a guide-permitted managed approach when the project uses one. | Level 3 | Guide-based: `STYLE_GUIDE.md` 127, 532–554, and 1995–2050. | Identify the root module and confirmed project/platform requirements, then construct the matching backend configuration or apply the documented managed-state form. |

### Skill: Partial Backend Configuration

- **Applicability conditions:** For authors choosing the form of an explicitly required root backend change.
- **Grouping basis:** **Backend Configuration** and **Partial Backend Configuration** supply complementary forms for one backend configuration result.
- **Skill rating:** Level 4
- **Determining tasks:** Select full inline or partial backend configuration for the team's workflow.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Select full inline or partial backend configuration for the team's workflow. | Level 4 | Guide-based: `STYLE_GUIDE.md` 532–598. | The guide explicitly assigns the author the decision about which form best fits the team workflow. The choice criterion comes from the author when no project decision settles it. |
| Supply confirmed backend values through the selected form. | Level 2 | Guide-based: `STYLE_GUIDE.md` 532–598. | Retrieve the project values and apply the prescribed inline or partial configuration, without copying illustrative values. |

### Skill: Variable File Naming Conventions

- **Applicability conditions:** When naming variable files.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 604–610.
- **Skill rating:** Level 2
- **Determining tasks:** Select the name form for default, environment-specific, or automatically loaded values.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Select the name form for default, environment-specific, or automatically loaded values. | Level 2 | Guide-based: `STYLE_GUIDE.md` 604–610. | Classify the file by loading behavior and map it to the naming pattern. |

### Skill: Variable File Content Guidelines

- **Applicability conditions:** When supplying variable-file values.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 612–635.
- **Skill rating:** Level 2
- **Determining tasks:** Keep secret material outside tfvars files and apply the prescribed precedence rules.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Keep secret material outside tfvars files and apply the prescribed precedence rules. | Level 2 | Guide-based: `STYLE_GUIDE.md` 612–635. | Classify values and sources, then determine the winning assignment under the applicable local order. |

### Skill: Variable File Version Control

- **Applicability conditions:** When deciding which variable files enter version control.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 637–649.
- **Skill rating:** Level 2
- **Determining tasks:** Exclude sensitive variable files and use the example extension for replacement templates.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Exclude sensitive variable files and use the example extension for replacement templates. | Level 2 | Guide-based: `STYLE_GUIDE.md` 637–649. | Identify sensitive files and apply the stated commit or template treatment. |

### Skill: Terraform Cloud Variable Precedence

- **Applicability conditions:** For Terraform Cloud or Terraform Enterprise variable configuration.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 667–681.
- **Skill rating:** Level 2
- **Determining tasks:** Apply the cloud assignment order and retrieve the actual variable-management approach for documentation.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Apply the cloud assignment order to values from the supported sources. | Level 2 | Guide-based: `STYLE_GUIDE.md` 667–679. | Identify each value's source and apply the specified precedence. |
| Document which variable-management approach the organization uses in the Scope Exceptions section. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 681. | Retrieve the organization's selected approach and record it in the specified section. |

### Skill: Terraform Directory File Organization

- **Applicability conditions:** For every Terraform directory, whether it belongs to a root configuration or a reusable module.
- **Grouping basis:** The all-directory file requirements in `STYLE_GUIDE.md`, **File Organization (Quick Reference)**, lines 60–62.
- **Skill rating:** Level 2
- **Determining tasks:** Keep `versions.tf` in every Terraform directory and place input variables and outputs in their named files.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Keep a `versions.tf` file in every Terraform directory. | Level 2 | Guide-based. `STYLE_GUIDE.md`, **File Organization (Quick Reference)**, line 60. | Identify each Terraform directory and place its version requirements in the named file. |
| Place input variables in `variables.tf` and outputs in `outputs.tf`. | Level 2 | Guide-based. `STYLE_GUIDE.md`, **File Organization (Quick Reference)**, lines 61–62. | Distinguish input variables from outputs and place each in its required file. |

### Skill: Module Directory Structure

- **Applicability conditions:** For reusable modules.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 59–70, 683–704.
- **Skill rating:** Level 2
- **Determining tasks:** Place the module's main configuration, README, and examples in their module-specific locations.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Place the module's main configuration, README, and examples in their module-specific locations. | Level 2 | Guide-based: `STYLE_GUIDE.md` 683–704. | Identify module-specific artifact kinds and apply the supplied directory layout. Authoring each separately required artifact remains its own task. |

### Skill: Module Examples

- **Applicability conditions:** For reusable modules.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 706–712.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Choose examples covering common uses.
- **Evidence gaps:** Choose examples covering common uses.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Provide a complete runnable module example with its own usage explanation when included. | Level 3 | Guide-based: `STYLE_GUIDE.md` 706–712. | Construct a working configuration with the supplied use case and describe how to run it. |
| Choose examples covering common uses. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 706–712. | The guide assigns coverage of common uses without establishing the acceptance set for an unspecified audience. |

### Skill: Module Tests

- **Applicability conditions:** For reusable modules.
- **Grouping basis:** The valid/invalid input coverage recommendation in `STYLE_GUIDE.md`, lines 716–719. Module test-file location is recorded under **Test File Location**; the test extension is recorded under **Test File Naming**; critical-output coverage is recorded once under **Done Definition: Testing**, which also cites this unit.
- **Skill rating:** Level 3
- **Determining tasks:** Construct tests for valid and invalid inputs against the module's input contract.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct tests for valid and invalid inputs against the module's input contract. | Level 3 | Guide-based: `STYLE_GUIDE.md` 714–719. | Compose input cases and expected results from the module's supplied input contract. |

### Skill: Template Files

- **Applicability conditions:** When authoring Terraform template files.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 722–775.
- **Skill rating:** Level 3
- **Determining tasks:** Document template variables at the top of the file.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use the template extension and place the file in the prescribed subdirectory. | Level 2 | Guide-based: `STYLE_GUIDE.md` 722–775. | Identify a template file and apply the stated location and extension. |
| Document template variables at the top of the file. | Level 3 | Guide-based: `STYLE_GUIDE.md` 722–775. | Compose documentation for the values the template accepts. |

### Skill: Variable Documentation Requirements

- **Applicability conditions:** When documenting variables.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 779–797.
- **Skill rating:** Level 3
- **Determining tasks:** Provide a description covering purpose, constraints and special considerations.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Provide a description covering purpose, constraints and special considerations. | Level 3 | Guide-based: `STYLE_GUIDE.md` 779–797. | Write the description using the supplied input contract. |

### Skill: Variable Type Constraints

- **Applicability conditions:** When declaring variables.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 799–833.
- **Skill rating:** Level 3
- **Determining tasks:** Declare an explicit Terraform type constraint for the input.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Declare an explicit Terraform type constraint for the input. | Level 3 | Guide-based: `STYLE_GUIDE.md` 799–833. | Construct the applicable type declaration from the known input contract, including object shape where relevant. |

### Skill: Variable Defaults

- **Applicability conditions:** When declaring variables.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 835–852.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Specify an acceptable default when an optional variable requires one.
- **Evidence gaps:** Specify an acceptable default when an optional variable requires one.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Include defaults for optional variables and omit them for required variables. | Level 2 | Guide-based: `STYLE_GUIDE.md` 835–852. | Classify requiredness using the input contract. Apply the fixed presence rule. |
| Specify an acceptable default when an optional variable requires one. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 835–852. | The guide does not settle the default's actual value where the input contract omits it. |

### Skill: Variable Validation

- **Applicability conditions:** When a variable's values are constrained.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 854–888.
- **Skill rating:** Level 3
- **Determining tasks:** Write the variable validation predicate for the input contract.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Write the variable validation predicate for the input contract. | Level 3 | Guide-based: `STYLE_GUIDE.md` 854–888. | Construct a Boolean condition for the supplied set, range, or format. The separate error-message task uses the documentation standard. |

### Skill: Sensitive Variable Marking

- **Applicability conditions:** When declaring variables.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 890–906, 3457–3465.
- **Skill rating:** Level 2
- **Determining tasks:** Mark inputs containing sensitive data.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Mark inputs containing sensitive data. | Level 2 | Guide-based: `STYLE_GUIDE.md` 890–906, 3457–3465. | Recognize sensitive inputs and apply the required marker. |

### Skill: Output Documentation Requirements

- **Applicability conditions:** When documenting outputs.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 908–922.
- **Skill rating:** Level 3
- **Determining tasks:** Provide a description for each output.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Provide a description for each output. | Level 3 | Guide-based: `STYLE_GUIDE.md` 908–922. | Compose text that identifies the value and its purpose from the supplied output contract. |

### Skill: Sensitive Output Marking

- **Applicability conditions:** When declaring outputs.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 924–940, 3457–3473.
- **Skill rating:** Level 2
- **Determining tasks:** Mark outputs containing sensitive data.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Mark outputs containing sensitive data. | Level 2 | Guide-based: `STYLE_GUIDE.md` 924–940, 3457–3473. | Recognize exposed sensitive values and apply the required marker. |

### Skill: Nullable Variables

- **Applicability conditions:** When declaring null handling for inputs.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 942–983.
- **Skill rating:** Level 2
- **Determining tasks:** Declare nullable according to the input contract.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Declare nullable according to the input contract. | Level 2 | Guide-based: `STYLE_GUIDE.md` 942–983. | Determine whether null is meaningful or rejected, then select the supplied setting. |

### Skill: Defensive Attribute Access with try()

- **Applicability conditions:** When an attribute may be absent.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1037–1082.
- **Skill rating:** Level 3
- **Determining tasks:** Construct defensive access and its fallback without masking the separate validation purpose.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct defensive access and its fallback without masking the separate validation purpose. | Level 3 | Guide-based: `STYLE_GUIDE.md` 1037–1082. | Use the expected value or fallback contract to construct the expression and distinguish value retrieval from `can()`-based validation. |

### Skill: Documenting Expected `try()` Failures

- **Applicability conditions:** When authoring an expression that uses `try()`.
- **Grouping basis:** The `try()` guidance in **Common Anti-Patterns to Avoid**, `STYLE_GUIDE.md`, line 4319.
- **Skill rating:** Level 3
- **Determining tasks:** Document expected failure cases and consider explicit null checks.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Document expected failure cases for `try()` and consider explicit null checks. | Level 3 | Guide-based: `STYLE_GUIDE.md`, **Common Anti-Patterns to Avoid**, line 4319. | Identify the expression's expected failures and compose the supporting documentation; consider whether explicit null checks better express the intended behavior. |

### Skill: Resource Expression Complexity

- **Applicability conditions:** When assessing whether a resource-block expression is overly complex.
- **Grouping basis:** The resource-expression anti-pattern in `STYLE_GUIDE.md`, line 4320.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Decide whether an expression is overly complex and should move to a descriptive local.
- **Evidence gaps:** Decide whether a resource expression is overly complex enough to extract into a descriptive local.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Decide whether a resource expression is overly complex enough to extract into a descriptive local. | Insufficient evidence (no ceiling). | Guide-based. `STYLE_GUIDE.md`, line 4320. | The guide recommends extraction but does not define how to identify an overly complex expression. |

### Skill: Check Block Best Practices

- **Applicability conditions:** When creating Terraform check blocks.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1118–1125.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Reserve checks for critical invariants and keep their expressions small and inexpensive.
- **Evidence gaps:** Reserve checks for critical invariants and keep their expressions small and inexpensive.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Keep assertion expressions deterministic, within permitted inputs, independent of live external service reachability, and free of additional network calls. | Level 3 | Guide-based: `STYLE_GUIDE.md` 1096, 1118–1125. | Construct a Boolean assertion from values already available to the plan; do not introduce a remote data source or other network call, even if its result is ignored. |
| Keep the number of check blocks within the stated module limit. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1118–1125. | Count check blocks and apply the fixed threshold. |
| Reserve checks for critical invariants and keep their expressions small and inexpensive. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 1118–1125. | The numeric block threshold is fixed. Criticality, large collections, and materially increased latency can change the acceptance of a task. |

### Skill: Meta-Argument Ordering

- **Applicability conditions:** When authoring resource blocks.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1129–1168.
- **Skill rating:** Level 2
- **Determining tasks:** Put resource meta-arguments before ordinary arguments and nested blocks.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Put resource meta-arguments before ordinary arguments and nested blocks. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1129–1168. | Recognize each argument category and apply the stated ordering. |

### Skill: Argument Ordering

- **Applicability conditions:** When authoring resource blocks.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1170–1176.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Group related ordinary arguments together.
- **Evidence gaps:** Group related ordinary arguments together.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Put required arguments before optional arguments and place tags in the stated position. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1170–1176. | Look up requiredness in the provider's argument definitions and apply the prescribed relative order. |
| Group related ordinary arguments together. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 1170–1176. | The rule does not establish which ordinary arguments count as related where the relationship could change acceptance. |

### Skill: Nested Block Placement

- **Applicability conditions:** When authoring resource blocks with nested blocks.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1178–1206.
- **Skill rating:** Level 2
- **Determining tasks:** Place nested blocks after simple arguments.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Place nested blocks after simple arguments. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1178–1206. | Recognize nested blocks and apply the required placement. |

### Skill: Required Tags

- **Applicability conditions:** When authoring taggable resources.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1208–1218.
- **Skill rating:** Level 2
- **Determining tasks:** Supply the five required tags.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Supply the five required tags. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1208–1218. | Identify taggable resources and retrieve the resource name, environment, project, management mechanism and owner. |

### Skill: Default Tags Configuration

- **Applicability conditions:** For root configurations using a provider that supports provider-level `default_tags`.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1220–1241.
- **Skill rating:** Level 3
- **Determining tasks:** Configure provider-level default tags.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Configure provider-level default tags for a supported provider in a root configuration. | Level 3 | Guide-based: `STYLE_GUIDE.md` 1220–1241. | Construct the defaults from shared project values using the applicable provider form. |

### Skill: GCP Default Label Keys

- **Applicability conditions:** When configuring provider-level `default_labels` for GCP.
- **Grouping basis:** The GCP provider-label rules in `STYLE_GUIDE.md`, lines 1241–1245 and 1265.
- **Skill rating:** Level 2
- **Determining tasks:** Use lowercase GCP provider-level `default_labels` keys containing only lowercase letters, numbers, underscores, and dashes.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use lowercase GCP provider-level `default_labels` keys containing only lowercase letters, numbers, underscores, and dashes. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1241, 1245, and 1265. | Identify the GCP provider labels and apply the stated lowercase character set. |

### Skill: Azure Common Tags

- **Applicability conditions:** When configuring common tags for Azure resources.
- **Grouping basis:** The Azure-specific requirement in `STYLE_GUIDE.md`, lines 1241–1245.
- **Skill rating:** Level 2
- **Determining tasks:** Define common Azure tags in a `locals` block.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Define common Azure tags in a `locals` block because the provider does not support provider-level defaults. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1241–1245. | Identify the shared tag values and place them in the required block. |

### Skill: Local Tags Pattern

- **Applicability conditions:** When computing or merging shared and resource-specific tags.
- **Grouping basis:** The computed and merged tag requirement in `STYLE_GUIDE.md`, lines 1243–1265.
- **Skill rating:** Level 3
- **Determining tasks:** Construct local values that calculate or merge tags.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct local values that calculate or merge shared and resource-specific tags. | Level 3 | Guide-based: `STYLE_GUIDE.md` 1243–1265. | Use provider rules and supplied shared and resource-specific values to construct the required local values. |

### Skill: GCP Local Label Key Enforcement

- **Applicability conditions:** For GCP projects that use locals to enforce consistent lowercase label keys; the guide permits provider-level `default_labels` and recommends locals for this enforcement.
- **Grouping basis:** The GCP local-label recommendation in `STYLE_GUIDE.md`, lines 1241–1245 and 1265.
- **Skill rating:** Level 3
- **Determining tasks:** Construct a local GCP label mapping that enforces lowercase keys and the permitted character set.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct local GCP labels with lowercase keys containing only lowercase letters, numbers, underscores, and dashes. | Level 3 | Guide-based: `STYLE_GUIDE.md` 1241–1245 and 1265. | Construct local label values that meet the stated character and casing rules. |

### Skill: Resource Preconditions

- **Applicability conditions:** When guarding resource creation.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1271–1293.
- **Skill rating:** Level 3
- **Determining tasks:** Construct a precondition for the supplied prerequisite.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct a precondition for the supplied prerequisite. | Level 3 | Guide-based: `STYLE_GUIDE.md` 1271–1293. | Write the predicate for the resource or input assumption that must hold before creation. |

### Skill: Resource Postconditions

- **Applicability conditions:** When checking resource results.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1295–1317.
- **Skill rating:** Level 3
- **Determining tasks:** Construct a postcondition for the supplied expected state.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct a postcondition for the supplied expected state. | Level 3 | Guide-based: `STYLE_GUIDE.md` 1295–1317. | Write the predicate for the validated attribute or outcome after the operation. |

### Skill: Lifecycle Block Options

- **Applicability conditions:** When choosing resource lifecycle behavior.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1319–1338.
- **Skill rating:** Level 2
- **Determining tasks:** Select the lifecycle option required by the established resource outcome.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Select the lifecycle option required by the established resource outcome. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1319–1338. | Map continuity, protection, external ownership, or dependent replacement to its stated option. |

### Skill: Resource Timeouts

- **Applicability conditions:** When considering a custom resource timeout.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1382–1412.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Choose an acceptable timeout value when a custom timeout is eligible.
- **Evidence gaps:** Choose the acceptable timeout value when the eligibility condition is met.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Set a custom timeout only when operations consistently exceed defaults or a specific SLA requires a longer wait. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1382–1412. | Determine whether operations consistently overrun defaults or a specific SLA requires a longer wait; one overrun alone does not meet the stated condition. |
| Choose the acceptable timeout value when the eligibility condition is met. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 1382–1412. | A specific SLA may supply a required value; otherwise, the guide does not define which longer duration is acceptable. |

### Skill: Explicit Resource Dependencies

- **Applicability conditions:** When expressing a resource dependency.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1414–1455.
- **Skill rating:** Level 2
- **Determining tasks:** Use explicit dependency only for a relevant dependency Terraform cannot infer.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use explicit dependency only for a relevant dependency Terraform cannot infer. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1414–1455. | Identify the relationship absent from configuration references and select the responsible target. |

### Skill: Module-Level depends_on

- **Applicability conditions:** When a module dependency is under consideration.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1457–1503.
- **Skill rating:** Level 2
- **Determining tasks:** Use module-level `depends_on` sparingly for unavoidable ordering, and remove temporary debugging dependencies after identifying the cause.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use module-level `depends_on` sparingly when side effects or ordering cannot be represented with passed data; remove a temporary debugging dependency after identifying the cause. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1457–1503. | Classify the dependency, select the narrowest supported dependency form, and remove a temporary debugging dependency after finding its cause. |

### Skill: For Each versus Count

- **Applicability conditions:** When creating zero, one, or many instances of a resource.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1505–1552.
- **Skill rating:** Level 2
- **Determining tasks:** Choose the collection or toggle construct from the guide's stated comparisons.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Choose the collection or toggle construct from the guide's stated comparisons. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1505–1552. | Identify keys, collection order, insertion and deletion patterns, and the accepted addressing contract. |

### Skill: Conditional Resource Creation

- **Applicability conditions:** When implementing an on/off resource creation contract.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1554–1588.
- **Skill rating:** Level 2
- **Determining tasks:** Use the supplied Boolean count pattern and safe conditional resource reference.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use the supplied Boolean count pattern and safe conditional resource reference. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1554–1588. | Recognize the Boolean toggle and apply the stated template and treatment when the resource is absent. |

### Skill: Dynamic Blocks

- **Applicability conditions:** When deciding how to author repeated nested blocks.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1590–1656.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Use dynamic blocks only when their stated benefits justify the additional complexity.
- **Evidence gaps:** Use dynamic blocks only when their stated benefits justify the additional complexity.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use dynamic blocks only when their stated benefits justify the additional complexity. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 1590–1656. | The guide identifies variable counts and repetitive structure. The maintenance or readability threshold remains material when these measures conflict. |

### Skill: The terraform_data Resource

- **Applicability conditions:** When storing Terraform-native values or using lifecycle trigger behavior.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1658–1733.
- **Skill rating:** Level 3
- **Determining tasks:** Use terraform_data to implement the supplied trigger or value contract.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use terraform_data to implement the supplied trigger or value contract. | Level 3 | Guide-based: `STYLE_GUIDE.md` 1658–1733. | Construct the data input, related references, and lifecycle behavior. Where migrating, preserve the existing contract with the replacement. |

### Skill: Single Responsibility

- **Applicability conditions:** For reusable modules.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1737–1747.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Give the module one logical component and compose complex infrastructure from separate modules.
- **Evidence gaps:** Give the module one logical component and compose complex infrastructure from separate modules.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Give the module one logical component and compose complex infrastructure from separate modules. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 1737–1747. | The source gives examples without settling the general logical-component boundary or delegating acceptance criteria. |

### Skill: Module Version Constraints

- **Applicability conditions:** For reusable modules.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1749–1766.
- **Skill rating:** Level 2
- **Determining tasks:** Specify the required Terraform and provider versions in the module.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Specify the required Terraform and provider versions in the module. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1749–1766. | Retrieve minimum versions from the supplied feature and provider requirements and apply the versions.tf form. |

### Skill: Module Interface Design

- **Applicability conditions:** For reusable modules.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1768–1780.
- **Skill rating:** Level 3
- **Determining tasks:** Document output types and formats from the module contract.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Preserve naming consistency across module inputs and outputs. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1772 and 1779. | Identify the corresponding input and output names across modules and apply the established naming patterns. |
| Document each output's type and format. | Level 3 | Guide-based. `STYLE_GUIDE.md`, line 1780. | Compose type and format documentation from each output's module contract. |

### Skill: Minimal Required Inputs

- **Applicability conditions:** For reusable modules.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1782–1799.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Keep mandatory inputs essential and provide suitable defaults where possible.
- **Evidence gaps:** Keep mandatory inputs essential and provide suitable defaults where possible.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Keep mandatory inputs essential and provide suitable defaults where possible. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 1782–1799. | An explicit calling contract can determine essential inputs and defaults. The guide does not settle them independently. |

### Skill: Complex Input Types

- **Applicability conditions:** For reusable modules with complex inputs.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1801–1823.
- **Skill rating:** Level 3
- **Determining tasks:** Use a documented object type for a complex module input.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use a documented object type for a complex module input. | Level 3 | Guide-based: `STYLE_GUIDE.md` 1801–1823. | Construct the object type and field documentation from the supplied interface contract. |

### Skill: Module Output Design

- **Applicability conditions:** For reusable modules.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1825–1846.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Expose only values needed by consumers without exposing an entire resource unnecessarily.
- **Evidence gaps:** Expose only values needed by consumers without exposing an entire resource unnecessarily.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Expose only values needed by consumers without exposing an entire resource unnecessarily. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 1825–1846. | The guide states the result form but cannot establish which values are necessary without supplied consumer requirements. |

### Skill: Module Versioning

- **Applicability conditions:** When publishing modules.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1848–1872.
- **Skill rating:** Level 2
- **Determining tasks:** Apply the required semantic version increment.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Apply the required semantic version increment. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1848–1872. | Classify a broken contract, compatible feature, or fix and apply the specified component. |

### Skill: Module Pins in Root Configurations

- **Applicability conditions:** When consuming a published module in root configuration.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1856–1872.
- **Skill rating:** Level 2
- **Determining tasks:** Pin the module to the required version constraint.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Pin the module to the required version constraint. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1856–1872. | Identify registry modules and retrieve the revision or compatibility range the project requires. |

### Skill: Refactoring with Moved Blocks

- **Applicability conditions:** When moving a resource address.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1878–1906.
- **Skill rating:** Level 2
- **Determining tasks:** Create a moved declaration, review plans around the change, and retain it through migration.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Create a moved declaration, review plans around the change, and retain it through migration. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1878–1906. | Retrieve the old and new addresses, use the supplied block, and follow the plan and retention workflow against known intent. |

### Skill: Importing Resources with Import Blocks

- **Applicability conditions:** When importing existing infrastructure.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1908–1936.
- **Skill rating:** Level 3
- **Determining tasks:** Provide import declarations and matching configuration with no unintended plan changes.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Provide import declarations and matching configuration with no unintended plan changes. | Level 3 | Guide-based: `STYLE_GUIDE.md` 1908–1936. | Retrieve provider identifiers, construct configuration matching existing infrastructure, and verify it using the assigned workflow. |

### Skill: Removing Resources from State with Removed Blocks

- **Applicability conditions:** When intentionally removing resources from state.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1938–1969.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Record why Terraform management is ending.
- **Evidence gaps:** Record why Terraform management is ending.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Select the removed block treatment and persistence behavior from the supplied removal contract. | Level 2 | Guide-based: `STYLE_GUIDE.md` 1938–1969. | Identify the address, apply the prescribed value when infrastructure must persist, and follow the apply-related removal rule. |
| Record why Terraform management is ending. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 1967–1969. | The guide requires a reason in a comment or commit message but gives no acceptance criteria for that reason. |

### Skill: State Manipulation Commands

- **Applicability conditions:** When a Terraform author uses exceptional direct state commands.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1971–1987. The required backup is covered by the cross-referenced [Manual State Backup](#skill-manual-state-backup) skill.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Document a clear rationale and verify that state is consistent after the operation.
- **Evidence gaps:** Document the direct state command in a commit message with a clear rationale. Verify that state is consistent after the command.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Document the direct state command in a commit message with a clear rationale. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 1971–1987. | The guide requires a clear rationale but does not define what makes it clear. |
| Obtain review from a second team member when possible. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 1984. | Identify an available team member and obtain the review when one is available. |
| Verify that state is consistent after the command. | Insufficient evidence (no ceiling). | Guide-based. `STYLE_GUIDE.md`, line 1985. | The guide does not define the checks or acceptable results that establish consistency. |

### Skill: Avoiding Manual State File Edits

- **Applicability conditions:** When authoring a change that affects Terraform state.
- **Grouping basis:** The prohibition in `STYLE_GUIDE.md`, **State Management (Quick Reference)**, line 137.
- **Skill rating:** Level 2
- **Determining tasks:** Do not manually edit Terraform state files.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Do not manually edit Terraform state files. | Level 2 | Guide-based. `STYLE_GUIDE.md`, **State Management (Quick Reference)**, line 137. | Recognize state-file changes and use the guide-permitted Terraform workflow instead of editing state data directly. |

### Skill: Terraform Cloud, Enterprise, and Alternative Backends

- **Applicability conditions:** When an adopting project uses an orchestration-managed backend.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 2019–2050.
- **Skill rating:** Level 2
- **Determining tasks:** Document the backend approach and apply the guide's platform-managed exceptions.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Document the backend approach and apply the guide's platform-managed exceptions. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2019–2050. | Identify the managed platform and lookup which responsibilities it supplies. Record the chosen backend approach and retain applicable exclusion requirements. |

### Skill: Terraform Cloud Workspace Configuration

- **Applicability conditions:** For Terraform Cloud or Enterprise workspaces.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 2052–2099.
- **Skill rating:** Level 2
- **Determining tasks:** Select and configure the workspace form from supplied workflow requirements.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Select and configure the workspace form from supplied workflow requirements. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2052–2099. | Determine whether one named workspace or the stated tag selection matches the workflow and populate the matching shape. |

### Skill: Bootstrap Workflow

- **Applicability conditions:** When bootstrapping a new root project's state infrastructure and migrating its local state to a remote backend.
- **Grouping basis:** The workflow and migration-record requirements in `STYLE_GUIDE.md`, lines 2105–2200.
- **Skill rating:** Level 3
- **Determining tasks:** Construct and apply the dedicated bootstrap configuration.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct and apply state-storage infrastructure with the backend absent while Terraform uses local state. | Level 3 | Guide-based: `STYLE_GUIDE.md` 2107–2182. | Adapt the configuration to the selected backend and provider, then apply it through the documented local-state sequence. |
| Before migration, record the local state file, workspace, lineage and serial, plus the intended remote backend and workspace in a protected migration record. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 2186. | Retrieve each source and destination value and enter it in the specified record. |
| Migrate one workspace to the verified empty destination, compare the resulting state with the private backup, and resume writers only after all checks pass. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2186–2200. | Follow the prescribed migration sequence for the established source and destination, verify state contents and metadata, review a private plan, and preserve the last verified backup. |
| Record the verified destination values alongside the source values in the protected migration record. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 2198. | Retrieve the verified destination metadata and record it with the previously captured source values. |

### Skill: Bootstrap Best Practices

- **Applicability conditions:** When bootstrapping state infrastructure.
- **Grouping basis:** The complete bootstrap best-practice set in `STYLE_GUIDE.md`, lines 2210–2215.
- **Skill rating:** Level 3
- **Determining tasks:** Document the bootstrap process in the repository README or contributing guide.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Protect state-storage resources from accidental deletion with `prevent_destroy`. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 2213. | Apply the named lifecycle protection to the state-storage resources. |
| Keep state infrastructure in a dedicated directory separate from application infrastructure. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 2212. | Identify the state resources and place their configuration outside application infrastructure. |
| Document the bootstrap process in the repository README or contributing guide. | Level 3 | Guide-based. `STYLE_GUIDE.md`, line 2215. | Compose instructions for the repository's bootstrap sequence in the selected documentation location. |

### Skill: State Encryption

- **Applicability conditions:** When configuring a root state backend.
- **Grouping basis:** **State Encryption** specifies the backend encryption result repeated in **State Security**.
- **Skill rating:** Level 2
- **Determining tasks:** Make state encryption effective for the selected backend.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Make state encryption effective for the selected backend. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2217–2235, 3475–3530. | Determine what the backend supplies and apply its prescribed encryption treatment where needed. |

### Skill: State Locking

- **Applicability conditions:** When configuring a root state backend.
- **Grouping basis:** **State Locking** specifies the enabled-locking result repeated in **State Security**.
- **Skill rating:** Level 2
- **Determining tasks:** Enable the selected backend's supported locking mechanism.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Enable the selected backend's supported locking mechanism. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2237–2256, 3475–3485. | Identify the applicable backend and its available lock mechanism and apply the stated requirement. |

### Skill: No Local State in Production

- **Applicability conditions:** For production configurations.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 2258–2265, 3479–3485.
- **Skill rating:** Level 2
- **Determining tasks:** Keep Terraform production state in the prescribed nonlocal form.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Keep Terraform production state in the prescribed nonlocal form. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2258–2265, 3479–3485. | Classify the environment and backend relationship and apply the stated prohibition on local state. |

### Skill: State File Exclusion

- **Applicability conditions:** When writing and committing Terraform changes.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 2267–2292.
- **Skill rating:** Level 2
- **Determining tasks:** Keep state, crash logs, overrides, and related excluded artifacts out of version control.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Keep state, crash logs, overrides, and related excluded artifacts out of version control. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2267–2292. | Identify the artifact kinds and apply the provided ignore and exclusion patterns. |

### Skill: State File Organization

- **Applicability conditions:** When defining remote state keys or prefixes.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 2294–2314.
- **Skill rating:** Level 2
- **Determining tasks:** Organize state by environment and component in the remote backend.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Organize state by environment and component in the remote backend. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2294–2314. | Retrieve the environment and component and map them to the prescribed path structure. |

### Skill: State Storage Versioning

- **Applicability conditions:** When configuring production state storage or bootstrapping a state-storage bucket.
- **Grouping basis:** **Bootstrap Best Practices**, `STYLE_GUIDE.md`, line 2214, and **State Versioning Requirements**, lines 2322–2326.
- **Skill rating:** Level 2
- **Determining tasks:** Enable versioning for state storage.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Enable versioning for production state storage and bootstrap state-storage buckets. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 2214 and lines 2322–2326. | Identify the state-storage bucket or backend and apply the prescribed versioning setting. |

### Skill: Production State Version Retention

- **Applicability conditions:** When setting retention for production state versions.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 2320–2326.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Choose a retention period when the organization has not supplied one.
- **Evidence gaps:** Select a retention period for production state versions based on organizational requirements.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Select a retention period for production state versions based on organizational requirements. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 2320–2326. | When an organization has not supplied a period, the guide does not define who chooses it or how to judge an acceptable period. |

### Skill: Manual State Backup

- **Applicability conditions:** When preparing a major Terraform upgrade, refactor, exceptional state operation, or bootstrap migration that moves local state to a remote backend.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 2710–2754.
- **Skill rating:** Level 2
- **Determining tasks:** Capture and verify the current snapshot using the specified private backup workflow, and record its verified identity in the protected recovery record.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Capture and verify the current snapshot using the specified private backup workflow. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2710–2754; local-source migration at line 2186. | Identify the stored object and trusted backend, workspace, lineage, and serial records; for a local-source migration, verify the state file and workspace in place of the remote account and storage object; then run the prescribed procedure and follow its stop conditions. |
| Retrieve and record the verified backend, workspace, lineage, serial, capture time, and private-backup digest in the protected recovery record. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2710–2754. | Retrieve the fixed identity fields from the trusted record and completed backup, then enter them in the specified recovery record. |

### Skill: Manual State Backup Transfer Verification

- **Applicability conditions:** When transferring a manual state backup before use.
- **Grouping basis:** The transfer requirement in `STYLE_GUIDE.md`, **Manual State Backup**, lines 2710–2754; its transfer condition differs from the capture skill.
- **Skill rating:** Level 2
- **Determining tasks:** Compare the destination digest with the trusted source digest before use.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Before use, compare the destination digest with the trusted source digest using the same byte representation. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2710–2754. | Obtain the destination and trusted source digests, ensure they describe the same byte representation, and apply the prescribed comparison. |

### Skill: Workspace Usage

- **Applicability conditions:** When choosing environment separation.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 2765–2774, 2917–2921.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Determine whether a workspace or separate production directories satisfy the environment requirements.
- **Evidence gaps:** Determine whether a workspace or separate production directories satisfy the environment requirements.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Determine whether a workspace or separate production directories satisfy the environment requirements. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 2765–2774, 2917–2921. | The guide recommends directory separation for production. Beyond that default, simple and complex cases can change the acceptable result and are not independently defined. |

### Skill: Directory-Based Approach

- **Applicability conditions:** When implementing directory-based environment separation.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 2840–2915.
- **Skill rating:** Level 3
- **Determining tasks:** Construct independent environment directories from shared reusable modules.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct independent environment directories from shared reusable modules. | Level 3 | Guide-based: `STYLE_GUIDE.md` 2840–2915. | Create the environment-specific configurations and state boundaries from the known project layout and interface. |

### Skill: Resource Targeting

- **Applicability conditions:** When contemplating a targeted apply.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 2923–2931.
- **Skill rating:** Level 2
- **Determining tasks:** Avoid normal targeting and recognize the specific exceptional recovery use.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Avoid normal targeting and recognize the specific exceptional recovery use. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2923–2931. | Classify the operation by the supplied need to modify a particular resource in isolation. |

### Skill: Replacing Regularly Targeted Configurations

- **Applicability conditions:** When resource targeting is needed regularly. The guide does not define a frequency threshold; if this changes whether the task applies, record that as an applicability gap.
- **Grouping basis:** The distinct restructuring requirement in `STYLE_GUIDE.md`, line 2933.
- **Skill rating:** Level 3
- **Determining tasks:** Split regularly targeted configurations into smaller modules that can be applied independently.
- **Evidence gaps:** None when the stated applicability condition is established.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| When targeting is needed regularly, split the configuration into smaller modules that can be applied independently. | Level 3 | Guide-based. `STYLE_GUIDE.md`, line 2933. | Design module boundaries that allow the needed configuration parts to be applied independently. If the source's undefined frequency threshold changes whether the task applies, record that applicability evidence separately. |

### Skill: Reviewing Plan Output

- **Applicability conditions:** Before applying Terraform changes.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 2935–2956.
- **Skill rating:** Level 2
- **Determining tasks:** Review the planned changes for unexpected deletion, replacement, or other effects.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Review the planned changes for unexpected deletion, replacement, or other effects. | Level 2 | Guide-based: `STYLE_GUIDE.md` 2935–2956. | Classify symbols and warning signs against the supplied intended change before applying the reviewed plan. |
| Save the plan with `terraform plan -out=tfplan`, then apply that same reviewed file with `terraform apply tfplan`. | Level 1 | Guide-based: `STYLE_GUIDE.md` 2950–2956. | Run the supplied save and apply commands in order, reviewing the saved plan under the separate review task before applying it. |

### Skill: Preferred Parameter Store and Remote-State Sharing

- **Applicability conditions:** For root configurations sharing data across independent stacks.
- **Grouping basis:** **Cross-Stack Data Sharing** is the common home for two alternative implementations of the same data-sharing result. Its parameter-store and remote-state units give the branches.
- **Skill rating:** Level 3
- **Determining tasks:** Implement an allowed producer and consumer path for published cross-stack values.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Implement an allowed producer and consumer path for published cross-stack values. | Level 3 | Guide-based: `STYLE_GUIDE.md` 2960–3053. | Construct the appropriate publication and retrieval configuration. |

### Skill: Documenting Remote-State Coupling

- **Applicability conditions:** When a root configuration chooses `terraform_remote_state` to share values across stacks.
- **Grouping basis:** The quick-reference permission with documented implications and the detailed coupling description in `STYLE_GUIDE.md`, lines 142 and 3031–3033.
- **Skill rating:** Level 3
- **Determining tasks:** Document the coupling created by the selected remote-state relationship.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Document the producer-state dependency and output contract created by the selected `terraform_remote_state` relationship. | Level 3 | Guide-based: `STYLE_GUIDE.md` 142, 3031–3033, and 3071–3074. | Identify the producer state and outputs read by the consumer, then describe the dependency and shared-value contract. |

### Skill: What to Share Across Stacks

- **Applicability conditions:** When sharing information across independent stacks.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3054–3067.
- **Skill rating:** Level 2
- **Determining tasks:** Share approved non-sensitive references and keep secrets and full resource objects outside this channel.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Share approved non-sensitive references and keep secrets and full resource objects outside this channel. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3054–3067. | Classify the data and apply the stated sharing exclusions. |

### Skill: Cross-Stack Data Sharing Best Practices

- **Applicability conditions:** When defining or changing an interface between stacks.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3069–3075.
- **Skill rating:** Level 3
- **Determining tasks:** Document the published values and formats using an explicit contract, and establish a consistent parameter naming scheme.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Document the published values and formats in an explicit contract. | Level 3 | Guide-based. `STYLE_GUIDE.md`, line 3071. | Compose the contract from the values published by the producer and the formats expected by consumers. |
| Establish a consistent parameter naming scheme. | Level 3 | Guide-based. `STYLE_GUIDE.md`, line 3072. | Compose a convention that fits the project; the supplied path pattern is an example, not a required component list. |
| Version published-value contracts and consider backward compatibility when changing them. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 3073. | Identify changed values and affected consumers, then consider backward compatibility; the guide does not require compatibility for every change. |
| Prefer parameter stores when they let consumer stacks be applied independently after initial setup. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 3074. | Apply the stated independence condition when choosing the cross-stack sharing method. |

### Skill: Provider Version Constraints

- **Applicability conditions:** When specifying provider dependencies.
- **Grouping basis:** **Provider Version Constraints** and **Pessimistic Constraints** define the constraint form for the same provider-selection result.
- **Skill rating:** Level 2
- **Determining tasks:** Choose an allowed version-constraint form and put it in versions.tf.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Choose an allowed version-constraint form and put it in versions.tf. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3080–3109, 3135–3145. | Retrieve the existing reproducibility or permitted update range and apply the corresponding constraint syntax. |

### Skill: Lock File Management

- **Applicability conditions:** When authoring a Terraform project with provider dependencies; keep any existing lock file committed.
- **Grouping basis:** The lock-file requirements in `STYLE_GUIDE.md`, lines 3111–3133; repeated version-control requirements at lines 148 and 4434–4436.
- **Skill rating:** Level 2
- **Determining tasks:** Keep the lock file committed. Update on provider-version changes. Check regeneration triggers; prefer `terraform providers lock`; review and commit the diff; reserve `terraform init -upgrade` for intended provider updates.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Keep `.terraform.lock.hcl` committed to version control. | Level 2 | Guide-based: `STYLE_GUIDE.md` 148, 3113–3115, and 4434–4436. | Include the provider lock file in version control for the adopting project. |
| Update `.terraform.lock.hcl` when provider versions change. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3117. | Apply the required update. |
| Regenerate only for an intentional provider-version change, adding/removing a provider, or adding an execution platform; the latter triggers permit but do not require regeneration. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3117, 3131–3133. | Compare the change with the trigger list; platform removal or a missing CI hash alone does not permit regeneration. |
| For any permitted lock-file update, prefer `terraform providers lock`; after regeneration, review and commit the diff. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3116, 3133. | Use the recommended command and inspect and commit the generated change. |
| Avoid `terraform init -upgrade` unless intentionally updating provider versions. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 3133. | Check the intended change before choosing the upgrade command. |

### Skill: Lock File CI Platform Coverage

- **Applicability conditions:** When the adopting Terraform project uses CI, for a lock-file update that is already permitted by the guide.
- **Grouping basis:** The CI-platform hash recommendation in `STYLE_GUIDE.md`, lines 3118–3128.
- **Skill rating:** Level 2
- **Determining tasks:** Include hashes for every platform used in project CI when making an authorized lock-file update.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| When an allowed lock-file update is made for a project using CI, include hashes for every CI platform, as recommended. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3118–3128 and 3131–3133. | Identify each CI operating-system and architecture pair. A missing hash or platform removal alone does not authorize regeneration. |

### Skill: Provider Aliasing

- **Applicability conditions:** When deploying resources with more than one provider configuration.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3147–3208.
- **Skill rating:** Level 3
- **Determining tasks:** Compose aliases and associate the correct configuration with each resource.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Compose aliases and associate the correct configuration with each resource. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3147–3208. | Use the given region, account, or configuration assignments to construct and reference provider aliases. |

### Skill: Module Provider Configuration with configuration_aliases

- **Applicability conditions:** When reusable modules accept multiple provider configurations.
- **Grouping basis:** The declared module aliases are the stated input to the caller provider-mapping task.
- **Skill rating:** Level 3
- **Determining tasks:** Declare all needed aliases and map callers' configurations to them.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Declare all needed aliases and map callers' configurations to them. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3210–3271. | Construct the module-side alias contracts and complementary caller mappings from the established deployment needs. |

### Skill: Cross-Account and Service Account Patterns

- **Applicability conditions:** When configuring cross-account provider access.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3273–3357.
- **Skill rating:** Level 2
- **Determining tasks:** Prefer short-lived credentials, apply least privilege, enable identity audit logging, and use an external ID for third-party AWS grants.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Prefer short-lived role assumption or service-account impersonation over static access keys or key files. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 3352. | Select the prescribed short-lived credential method for the provider and access contract. |
| Apply least-privilege permissions to cross-account roles and service accounts. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 3355. | Limit the role or service account to the permissions required for its tasks. |
| Enable audit logging for role assumptions or service-account impersonation. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 3356. | Configure logging that records the identities used for cross-account access. |
| For third-party AWS grants, include the supplied `external_id` in role assumption. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 3354. | Apply the given external ID to the third-party role assumption. |

### Skill: Cross-Account Module Documentation

- **Applicability conditions:** For reusable modules that require cross-account permissions.
- **Grouping basis:** The module-documentation requirement in `STYLE_GUIDE.md`, line 3353.
- **Skill rating:** Level 3
- **Determining tasks:** Document the cross-account access pattern and permission requirements in the module README.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Document the module's cross-account access pattern and required permissions in its README. | Level 3 | Guide-based. `STYLE_GUIDE.md`, line 3353. | Compose the module-specific role and permission requirements for its consumers. |

### Skill: Secret Management: Prohibited Patterns

- **Applicability conditions:** When handling Terraform inputs and configuration.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3362–3379.
- **Skill rating:** Level 2
- **Determining tasks:** Keep secret values out of Terraform source and version control.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Keep secret values out of Terraform source and version control. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3362–3379. | Recognize secret material and identify prohibited storage or inclusion. |

### Skill: No Secret Defaults

- **Applicability conditions:** When declaring sensitive variables.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3381–3393.
- **Skill rating:** Level 2
- **Determining tasks:** Exclude sensitive defaults from variable declarations.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Exclude sensitive defaults from variable declarations. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3381–3393. | Recognize sensitive variables and apply the fixed no-default treatment. |

### Skill: Approved Secret Patterns

- **Applicability conditions:** When supplying secret values to a Terraform project.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3395–3455.
- **Skill rating:** Level 3
- **Determining tasks:** Implement an approved external or runtime method for obtaining secret values.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Implement an approved external or runtime method for obtaining secret values. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3395–3455. | Construct the integration for the selected environment or secret manager without hardcoding the values. |

### Skill: State Security: Access Controls

- **Applicability conditions:** When giving access to a root state backend.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1993–2017, 3475–3530.
- **Skill rating:** Level 3
- **Determining tasks:** Configure state access so only authorized roles or users can read it.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Configure state access so only authorized roles or users can read it. | Level 3 | Guide-based: `STYLE_GUIDE.md` 1993–2017, 3475–3530. | Construct backend-specific access control from the supplied authorized principals and access requirements. |

### Skill: IAM Policy Guidelines

- **Applicability conditions:** When authoring policies for Terraform-managed resources.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3531–3620.
- **Skill rating:** Level 3
- **Determining tasks:** Construct a least-privilege permission set for the given role and resource contract.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct a least-privilege permission set for the given role and resource contract. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3531–3620. | Retrieve the required actions and target resources and author the policy with the guide's restrictions and applicable conditions. |

### Skill: Sensitive Values in Meta-Arguments

- **Applicability conditions:** When authoring or reviewing any `for_each` or `count` expression, including resource, module, and dynamic-block expressions.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 1609–1610 and 3621–3662.
- **Skill rating:** Level 3
- **Determining tasks:** Keep sensitive values out of every `for_each` and `count` expression; construct instance selection from non-sensitive values.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Keep all `for_each` and `count` expressions, including dynamic-block expressions, free of sensitive values; construct instance selection from non-sensitive identifiers and keep sensitive values in permitted resource attributes. | Level 3 | Guide-based: `STYLE_GUIDE.md` 160, 1609–1610, and 3621–3662. | Evaluate sensitivity across each expression, then construct the required instance selection from non-sensitive values. |

### Skill: Ephemeral vs Sensitive Values

- **Applicability conditions:** When selecting protection for sensitive data.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3664–3675, 3707–3714.
- **Skill rating:** Level 2
- **Determining tasks:** Select a supported ephemeral or sensitive treatment according to the persistence contract.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Select a supported ephemeral or sensitive treatment according to the persistence contract. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3664–3675, 3707–3714. | Check Terraform version, whether the consumer persists the value, and whether Terraform needs the value for tracking. |

### Skill: Ephemeral Value Declarations

- **Applicability conditions:** When declaring supported ephemeral variables or outputs.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3677–3706.
- **Skill rating:** Level 2
- **Determining tasks:** Apply the ephemeral declaration form only at allowed boundaries.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Apply the ephemeral declaration form only at allowed boundaries. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3677–3706. | Identify the declaration and consumption site, then use the prescribed attribute and absence-of-persistence requirement. |

### Skill: Sensitive Output Exposure in CLI

- **Applicability conditions:** When consuming Terraform output that may include sensitive data.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3716–3765.
- **Skill rating:** Level 3
- **Determining tasks:** Construct a targeted output flow that keeps values out of intermediate logs.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct a targeted output flow that keeps values out of intermediate logs. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3716–3765. | Select the supported output form and compose direct consumption or host-appropriate handling without broad logging. |

### Skill: Sensitive Output Handling in CI

- **Applicability conditions:** When a CI pipeline consumes Terraform outputs that may contain sensitive values.
- **Grouping basis:** The CI security requirements in `STYLE_GUIDE.md`, lines 3727–3734 and 3762–3764.
- **Skill rating:** Level 3
- **Determining tasks:** Pass sensitive values directly to their consumers without intermediate logs.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Pass sensitive values directly to their consumers without logging intermediate output. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3727–3734. | Construct a targeted pipeline that keeps the value out of logs. |
| Use CI secret masking when available and audit pipeline logs for exposure. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3762–3764. | Check masking support and inspect the relevant pipeline logs for sensitive values. |

### Skill: Security Scanning Integration

- **Applicability conditions:** When integrating Terraform security scanning into a project's development workflow.
- **Grouping basis:** The integration recommendation in `STYLE_GUIDE.md`, lines 3767–3794.
- **Skill rating:** Level 3
- **Determining tasks:** Integrate the scanner selected for the adopting project into its development workflow.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Integrate the scanner selected for the adopting project into its development workflow. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3767–3794. | Construct the scanner workflow using the adopting project's runtime and tooling. |

### Skill: New-Project Terraform Scanner Selection

- **Applicability conditions:** When selecting a security scanner for a new Terraform project.
- **Grouping basis:** The new-project recommendation in `STYLE_GUIDE.md`, lines 3780–3784.
- **Skill rating:** Level 2
- **Determining tasks:** Use Trivy for new-project Terraform security scanning.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use Trivy for Terraform security scanning in a new project. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3767–3784. | Select the recommended scanner for the new project's Terraform workflow. |

### Skill: Planning Migration from tfsec to Trivy

- **Applicability conditions:** When maintaining an existing Terraform scanning workflow that uses `tfsec`.
- **Grouping basis:** The existing-workflow recommendation in `STYLE_GUIDE.md`, lines 3780–3784.
- **Skill rating:** Level 3
- **Determining tasks:** Plan the migration of the existing `tfsec` workflow to Trivy.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Plan migration of the existing `tfsec` workflow to Trivy without treating continued operation as migration. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3780–3784. | Identify the existing workflow and compose a migration plan for the adopting project. |

### Skill: Test File Naming

- **Applicability conditions:** When authoring native Terraform tests.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3803–3809.
- **Skill rating:** Level 2
- **Determining tasks:** Name tests with the exact Terraform native test extension.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Name tests with the exact Terraform native test extension. | Level 2 | Guide-based: `STYLE_GUIDE.md` 3803–3809. | Identify the test files and apply the suffix. |

### Skill: Test File Location

- **Applicability conditions:** When authoring native Terraform tests.
- **Grouping basis:** The test-file location guidance in `STYLE_GUIDE.md`, lines 3811–3839, and the module test-directory recommendation at line 716.
- **Skill rating:** Level 2
- **Determining tasks:** Choose a supported test location for the owning module.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Place native test files in the module's `tests/` directory (recommended) or alongside its configuration (the stated alternative). | Level 2 | Guide-based: `STYLE_GUIDE.md` 716 and 3811–3839. | Identify the module and apply the recommended or alternative layout. |

### Skill: Test Structure

- **Applicability conditions:** When authoring native Terraform tests.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3841–3884.
- **Skill rating:** Level 3
- **Determining tasks:** Construct the test-file and run-block structure for the intended scenario.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct the test-file and run-block structure for the intended scenario. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3841–3884. | Compose applicable inputs, runs, and options in the provided test format. |

### Skill: Test Assertions

- **Applicability conditions:** When authoring native Terraform test runs.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3886–3904.
- **Skill rating:** Level 3
- **Determining tasks:** Provide a conforming assertion in each applicable run.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Provide a conforming assertion in each applicable run. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3886–3904. | Construct a predicate that checks the supplied expected behavior against Terraform results. |

### Skill: Testing Variable Validation

- **Applicability conditions:** When testing input validation.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 3906–3935.
- **Skill rating:** Level 3
- **Determining tasks:** Create positive and expected-failure cases for the documented input rules.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Create positive and expected-failure cases for the documented input rules. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3906–3935. | Construct valid and invalid input fixtures and use the prescribed expected-failure mechanism. |

### Skill: Provider-Backed Unit-Test Strategy

- **Applicability conditions:** When a provider-backed Terraform unit test needs a provider response.
- **Grouping basis:** The version-dependent mock-provider recommendation and fallback in `STYLE_GUIDE.md`, lines 173 and 3961–3963.
- **Skill rating:** Level 2
- **Determining tasks:** Select mock providers for supported versions or the documented Terraform 1.6.x fallback.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| On a supported version, use mock providers for provider-backed unit tests; on Terraform 1.6.x, use real provider credentials or skip provider-dependent tests. | Level 2 | Guide-based: `STYLE_GUIDE.md` 173 and 3961–3963. | Check the Terraform version and select the applicable test mechanism. |

### Skill: Constructing Mock Provider Results

- **Applicability conditions:** When constructing mock provider results under Terraform 1.7 or later.
- **Grouping basis:** The mock-provider construction requirements in `STYLE_GUIDE.md`, lines 3959–4033.
- **Skill rating:** Level 3
- **Determining tasks:** Construct controlled provider results for the test case without creating actual resources.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Set up controlled provider results appropriate for the test case. | Level 3 | Guide-based: `STYLE_GUIDE.md` 3959–4033. | Construct mocks and overrides under the guide's rules for the requested test behavior without creating actual resources. |

### Skill: Unit Tests

- **Applicability conditions:** When authoring unit tests.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4035–4052.
- **Skill rating:** Level 2
- **Determining tasks:** Use plan execution for testing configuration behavior without creating actual resources.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use plan execution for testing configuration behavior without creating actual resources. | Level 2 | Guide-based: `STYLE_GUIDE.md` 4035–4052. | Identify the test scope and apply the stated command. |

### Skill: Integration Tests

- **Applicability conditions:** When authoring Terraform tests that intentionally create infrastructure.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4054–4074.
- **Skill rating:** Level 2
- **Determining tasks:** Use apply execution and the prescribed authorized execution context.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use apply execution and the prescribed authorized execution context. | Level 2 | Guide-based: `STYLE_GUIDE.md` 4054–4074. | Identify which tests exercise real infrastructure and apply the specified execution form and workflow placement. |

### Skill: Basic Test Execution

- **Applicability conditions:** When running native Terraform tests during development.
- **Grouping basis:** The test invocation guidance and unit-test development recommendation in `STYLE_GUIDE.md`, lines 4074 and 4078–4089.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** During development, select and run plan-mode test files or runs frequently.
- **Evidence gaps:** During development, select and run plan-mode test files or runs frequently.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Invoke Terraform tests for the requested directory or specified test file. | Level 1 | Guide-based: `STYLE_GUIDE.md` 4078–4089. | Run the supplied command with the given file or directory. |
| During development, select and run plan-mode test files or runs frequently. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 4035–4052, 4074, and 4078–4089. | Distinguish plan-mode tests from apply-mode integration tests, then choose a file or run to execute. The guide gives no general command for selecting only plan-mode runs in a mixed suite and does not define how frequent a run must be. |

### Skill: What to Test

- **Applicability conditions:** When planning native Terraform test cases.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4104–4122.
- **Skill rating:** Level 3
- **Determining tasks:** Construct scenarios for the applicable Terraform behaviors and boundary cases.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Construct scenarios for the applicable Terraform behaviors and boundary cases, including output values. | Level 3 | Guide-based: `STYLE_GUIDE.md` 4104–4122. | Choose fixtures for the supplied configuration contract, including validations, computed values, outputs, and integrated modules. |
| Exclude cloud-provider behavior, Terraform core behavior, and external-service availability from tests. | Level 2 | Guide-based: `STYLE_GUIDE.md` 4117–4122. | Identify tests that target excluded behavior and keep them outside the Terraform test suite. |

### Skill: Module README Requirements

- **Applicability conditions:** For reusable modules.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4127–4175.
- **Skill rating:** Level 3
- **Determining tasks:** Compose the module README with the required description, runnable usage, versions, inputs and outputs.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Compose the module README with the required description, runnable usage, versions, inputs and outputs. | Level 3 | Guide-based: `STYLE_GUIDE.md` 4127–4175. | Assemble and write the five prescribed parts using the module's behavior, declarations and constraints. |

### Skill: Inline Comment Conventions

- **Applicability conditions:** When writing Terraform implementation comments.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4177–4206.
- **Skill rating:** Level 3
- **Determining tasks:** Write single- or multiline comments that explain reasons under the guide's style forms.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Write single- or multiline comments that explain reasons under the guide's style forms. | Level 3 | Guide-based: `STYLE_GUIDE.md` 4177–4206. | Compose a concise reason for the established design behavior. |

### Skill: TODO Comment Format

- **Applicability conditions:** When writing a TODO comment.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 180 and 4208–4215.
- **Skill rating:** Level 3
- **Determining tasks:** Record the responsible name and actionable context using the provided TODO form.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Record the responsible name and actionable context using the provided TODO form. | Level 3 | Guide-based: `STYLE_GUIDE.md` 180 and 4208–4215. | Compose the context and use the stated comment format. |

### Skill: Terraform Registry Documentation URLs

- **Applicability conditions:** When using Terraform Registry documentation navigation URLs in comments.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4217–4259.
- **Skill rating:** Level 2
- **Determining tasks:** Use `latest` in comment URLs; allow pinned URLs only in clearly labeled non-compliant examples of this rule; preserve executable version pins.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Use `latest` in comment URLs, allow pinned URLs only in clearly labeled non-compliant examples of this rule, and preserve executable version pins. | Level 2 | Guide-based: `STYLE_GUIDE.md` 4217–4259. | Classify comment URLs, labeled examples of this rule, and executable references, then apply the fixed location and replacement rule. |

### Skill: Error Message Best Practices

- **Applicability conditions:** When authoring validation, condition or assertion messages.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4261–4304, 1123.
- **Skill rating:** Level 3
- **Determining tasks:** Write a message that identifies the failed condition and an acceptable remediation without exposing sensitive data.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Write a message that identifies the failed condition and an acceptable remediation without exposing sensitive data. | Level 3 | Guide-based: `STYLE_GUIDE.md` 4261–4304, 1123. | Compose the message from the supplied acceptance contract and available safe value or range information. |

### Skill: Cross-platform Hook Execution

- **Applicability conditions:** When authoring hooks for projects with native Windows or PowerShell contributors.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4336–4342.
- **Skill rating:** Level 3
- **Determining tasks:** Implement portable wrappers or document an explicitly supported shell environment.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Implement portable wrappers or document an explicitly supported shell environment. | Level 3 | Guide-based: `STYLE_GUIDE.md` 4336–4342. | Choose the permitted path and compose host-aware execution that addresses shell use, tool resolution and missing-tool guidance. |

### Skill: Pre-commit Terraform Workflow

- **Applicability conditions:** When completing the guide's pre-commit workflow for Terraform changes, through the required push.
- **Grouping basis:** **Pre-commit Discipline for Terraform**, **Workflow**, explicitly orders formatting, validation, hook execution, review of automated fixes, commit, and push.
- **Skill rating:** Level 2
- **Determining tasks:** Review and commit all auto-fixes, then push the change to the configured remote.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Run the prescribed formatting, validation and pre-commit commands in order. | Level 1 | Guide-based: `STYLE_GUIDE.md` 4325–4355. | Carry out the supplied commands and observe their results. |
| Review and commit all auto-fixes as part of the change. | Level 2 | Guide-based: `STYLE_GUIDE.md` 4351–4352. | Identify tool modifications, review them against the intended change, and include every auto-fix in the commit. |
| Push the change to the configured Git remote. | Level 2 | Guide-based. `STYLE_GUIDE.md`, line 4353. | Identify the configured remote and push the completed change to it. |

### Skill: Pre-commit Hook Configuration

- **Applicability conditions:** When authoring pre-commit hook configuration for Terraform projects.
- **Grouping basis:** The generally recommended hook contents in `STYLE_GUIDE.md`, lines 4329–4333.
- **Skill rating:** Level 3
- **Determining tasks:** Configure hooks for formatting, validation, and linting.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Configure pre-commit hooks for `terraform fmt`, `terraform validate`, and `tflint`. | Level 3 | Guide-based: `STYLE_GUIDE.md` 4329–4333. | Adapt the recommended checks to the project's hook configuration. |

### Skill: Security-Scanning Hook Configuration

- **Applicability conditions:** When the project has adopted a security-scanning pre-commit hook and the reader is configuring it.
- **Grouping basis:** The optional security-scanning hook recommendation in `STYLE_GUIDE.md`, line 4334.
- **Skill rating:** Level 3
- **Determining tasks:** Configure the adopted security scanner in the pre-commit hook workflow.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Configure the adopted security scanner in the pre-commit hook workflow. | Level 3 | Guide-based. `STYLE_GUIDE.md`, line 4334. | Apply the project's selected scanner and supported hook configuration. |

### Skill: TFLint Configuration

- **Applicability conditions:** When adopting the guide's TFLint configuration approach.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4374–4386.
- **Skill rating:** Level 2
- **Determining tasks:** Select applicable provider-specific plugins and verify stable versions.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Select applicable provider-specific plugins and verify stable versions. | Level 2 | Guide-based: `STYLE_GUIDE.md` 4374–4386. | Identify the actual provider set and retrieve the stable plugin versions from the named registry. |

### Skill: CI Workflow Integration

- **Applicability conditions:** When authoring a Terraform project CI workflow that adopts the guide's recommendations.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4388–4399.
- **Skill rating:** Level 3
- **Determining tasks:** Implement the recommended format, validation, lint, and applicable test steps with fail-fast ordering.
- **Evidence gaps:** None.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Implement the recommended formatting, validation, lint, and applicable test checks in the selected host's workflow, with the prescribed fail-fast dependencies. | Level 3 | Guide-based: `STYLE_GUIDE.md` 4388–4397. | Compose host-specific checks for the project. Make format failures block validation, and validation failures block linting and testing; linting and testing may run in parallel. |

### Skill: Done Definition: Code Quality

- **Applicability conditions:** When closing a Terraform change.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4407–4412.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Ensure all Terraform code passes `terraform validate`. Clear TFLint errors under the adopting project's configured rules. Ensure all configured pre-commit hooks pass.
- **Evidence gaps:** Ensure all Terraform code passes `terraform validate`. Clear TFLint errors under the adopting project's configured rules. Ensure all configured pre-commit hooks pass.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Ensure all Terraform code passes `terraform validate`. | Insufficient evidence (no ceiling). | Guide-based. `STYLE_GUIDE.md`, **Done Definition: Code Quality**, lines 4407–4410. | The pinned guide repository provides no provider schemas, module schemas, assigned configuration inputs, or validation diagnostic. These can determine whether a repair changes source configuration, supplies missing inputs, or addresses an environment/dependency failure. |
| Clear TFLint errors under the adopting project's configured rules. | Insufficient evidence (no ceiling). | Guide-based. `STYLE_GUIDE.md`, **Done Definition: Code Quality**, lines 4407–4411. | The pinned guide repository provides no active `.tflint.hcl`, configured plugin/rule set, or diagnostic output. Those details can change the applicable criterion and the form of a valid repair. |
| Ensure all configured pre-commit hooks pass. | Insufficient evidence (no ceiling). | Guide-based. `STYLE_GUIDE.md`, **Done Definition: Code Quality**, lines 4410–4412. | The pinned guide repository provides no adopter hook definitions or hook failure reports. These determine which checks run and whether remediation belongs in Terraform source, hook configuration, or the environment. |

### Skill: Done Definition: Security

- **Applicability conditions:** When closing a Terraform change with security scanning configured.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4421–4426.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Clear findings from the applicable security scan.
- **Evidence gaps:** Clear findings from the applicable security scan.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Clear findings from the applicable security scan. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 4421–4426. | The pinned guide repository supplies no configured scanner, rule set, project severity or exception policy, or scan findings. These can determine whether the finding requires a source change, configuration change, or an explicitly permitted exception. |

### Skill: Done Definition: Testing

- **Applicability conditions:** When closing a Terraform change. Output and validation-coverage tasks apply when the corresponding outputs or validation rules exist.
- **Grouping basis:** The **Testing** checklist in the defining requirement unit, `STYLE_GUIDE.md`, lines 4428–4432.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** When a change has outputs, test the outputs that the change makes critical. Ensure `terraform test` passes.
- **Evidence gaps:** When a change has outputs, test the outputs that the change makes critical. Ensure `terraform test` passes.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| When a change has outputs, test the outputs that the change makes critical. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 714–720 and 4430–4432. | The guide requires critical outputs to be tested but does not define the criterion for criticality; that missing criterion can change which outputs and assertions are required. |
| When a change includes variable validation rules, verify that each applicable rule has corresponding test coverage. | Level 2 | Guide-based: `STYLE_GUIDE.md` 4430–4432. | Identify applicable validation rules and check that the test suite covers them. |
| Ensure `terraform test` passes. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 4428–4432. | The pinned guide repository supplies no relevant test definitions, expected assertions, fixture/provider configuration, or failure output. Those artifacts can determine whether a failure requires a configuration change, test correction, or implementation repair. |

### Skill: Done Definition: Version Control

- **Applicability conditions:** When committing Terraform changes.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4434–4438.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Write a descriptive commit message for the change.
- **Evidence gaps:** Write a descriptive commit message for the change.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Write a descriptive commit message for the change. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 4434–4438. | The guide requires a descriptive message but supplies no acceptance criteria or delegation for that description. |

### Skill: Done Definition: CI/CD

- **Applicability conditions:** When closing a Terraform change with a CI pipeline.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4440–4443.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Clear failures from the applicable adopting-project CI pipeline.
- **Evidence gaps:** Clear failures from the applicable adopting-project CI pipeline.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Clear failures from the applicable adopting-project CI pipeline. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 4440–4443. | Passing CI is required for the stated project condition. Provider, validation and security checks can vary and a generic pipeline cannot establish all remediation criteria. |

### Skill: Scope Exceptions and Deviations

- **Applicability conditions:** When recording a deviation from this guide.
- **Grouping basis:** The defining requirement unit in `STYLE_GUIDE.md`, lines 4447–4459.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Provide a business, technical, or organizational reason for the deviation.
- **Evidence gaps:** Provide a business, technical, or organizational reason for the deviation.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Identify and state the specific guide requirement affected by the deviation. | Level 2 | Guide-based: `STYLE_GUIDE.md` 4447–4459. | Locate the requirement defined by this guide and name it accurately. |
| Provide a business, technical, or organizational reason for the deviation. | Insufficient evidence (no ceiling). | Guide-based: `STYLE_GUIDE.md` 4447–4459. | The guide names acceptable kinds of reasons but does not define sufficient justification or delegate that criterion to the author. |
| Identify the files, modules, configurations, or environments affected. | Level 2 | Guide-based: `STYLE_GUIDE.md` 4447–4459. | Determine the affected parts of the adopting project and record their scope. |
| Record the approver and approval date. | Level 2 | Guide-based: `STYLE_GUIDE.md` 4447–4459. | Retrieve the approving person or team and date, then record them in the stated format. |
| Confirm that no applicable repository-wide requirement is waived or weakened, or state `N/A` when none applies. | Level 2 | Guide-based: `STYLE_GUIDE.md` 4447–4459. | Check the adopting repository's applicable requirements and record the prescribed confirmation. |

### Skill: Repository-wide Requirement Proposal Governance

- **Applicability conditions:** When proposing a change that affects an adopting-repository requirement.
- **Grouping basis:** The proposal-governance requirement in `STYLE_GUIDE.md`, **Scope Exceptions & Deviations**, lines 4447–4459.
- **Skill rating:** Insufficient evidence.
- **Determining tasks:** Follow the adopting repository's own governance and authorization process for a proposal that affects a repository-wide requirement.
- **Evidence gaps:** Follow the adopting repository's own governance and authorization process for a proposal that affects a repository-wide requirement.

| Task/result | Outcome/ceiling | Evidence/basis | Reader contribution/gap |
| --- | --- | --- | --- |
| Follow the adopting repository's own governance and authorization process for a proposal that affects a repository-wide requirement. | Insufficient evidence (no ceiling). | Guide-based. `STYLE_GUIDE.md`, **Scope Exceptions & Deviations**, lines 4447–4459. | The guide directs the author to the adopting repository's process but does not define its steps or criteria. |

## Unresolved Tasks and Task Sets

No unresolved task placement or task boundaries remain at this source revision.

## Interpretation Notes

Each level describes the highest kind of contribution the guide, credited methods, permitted lookups, and shared baseline leave to the reader. A higher-level task can also require lower-level operations.

| Level | Kind of contribution | What remains for the reader |
| --- | --- | --- |
| 1 | Execute specified operations | Follow fully specified mechanical steps or select among completely supplied, equally acceptable alternatives. |
| 2 | Retrieve or apply rules | Identify cases, retrieve or recall facts, and apply stated distinctions or rules. |
| 3 | Construct under fixed criteria | Produce an open-form result whose acceptance criteria the evidence settles. |
| 4 | Set or reconcile criteria | Decide an unsettled acceptance criterion only when current sources expressly delegate that decision. |

- **Insufficient evidence:** Current sources do not establish a single level. A ceiling, when supported, bounds the possible level and does not rate the task.
- **Unresolved task:** The profile cannot yet establish the task's placement. Its supported placements determine its possible effects on skill outcomes.
- **Skill rating:** The highest supported member-task level governs unless an evidence gap could exceed it.
- **Unused levels:** A level with no task is an ordinary outcome.
- **Limits:** The profile describes expected contributions for this audience. It does not rate people or measure difficulty, effort, or time. Equal numbers do not equate tasks. Ratings do not support aggregation, averaging, ranking, or comparison across skills, profiles, repositories, or domains.
