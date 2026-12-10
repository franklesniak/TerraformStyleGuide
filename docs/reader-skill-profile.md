<!-- markdownlint-disable MD013 -->

# Expected Reader Skills

## Metadata

- **Status:** Active
- **Owner:** Repository Maintainers
- **Last Updated:** 2026-12-10
- **Scope:** Typical human readers who use this guide to write or review Terraform configurations.

## Purpose

This profile describes a typical reader of the [Terraform writing style guide](../STYLE_GUIDE.md). The expected level is **Level 2 (Capable)**: the reader can complete routine work independently and asks for guidance on complex or unfamiliar challenges. A Level 1 reader can use the guide with supervision. A Level 3 reader can handle unfamiliar challenges independently and critically assess their work. These ratings describe expected recurring work, not entry requirements. Configuring or administering project checks and CI is outside this baseline.

A typical reader writes or reviews recurring routine changes to existing Terraform configurations in a project that uses the guide, including reusable modules where relevant.

## Skills and Levels

| Skill | Expected level | Typical capability |
| --- | --- | --- |
| [Terraform configuration fundamentals](../STYLE_GUIDE.md#resource-configuration) | Level 2 (Capable) | Read and edit routine resources, input variables, outputs, and module calls in an existing configuration, using the guide's [variable and output rules](../STYLE_GUIDE.md#variable-and-output-design). Seek help when unfamiliar provider or infrastructure behavior affects the change. |
| [Applying the style guide](../STYLE_GUIDE.md#quick-reference-checklist) | Level 2 (Capable) | Find a relevant rule, check its `[All]`, `[Root]`, `[Module]`, or `[Test]` scope and stated conditions, and distinguish **MUST** from **SHOULD** using the guide's [keyword definitions](../STYLE_GUIDE.md#keywords). Follow applicable requirements and justify a departure from a **SHOULD** practice. |
| [Configuration validation](../STYLE_GUIDE.md#pre-commit-discipline-for-terraform) | Level 2 (Capable) | Run `terraform fmt -check -recursive` and `terraform validate`, use relevant [Terraform tests](../STYLE_GUIDE.md#testing-with-terraform-test), and understand that these checks do not prove what a live infrastructure change will do. Seek help when diagnostics or test results are unclear. |
| [Version compatibility](../STYLE_GUIDE.md#terraform-version-requirements) | Level 2 (Capable) | Identify the configured Terraform CLI constraint in `required_version` and [provider constraints](../STYLE_GUIDE.md#provider-version-constraints), then check that the change fits those targets. Do not assume the reader's installed CLI version defines the project's supported versions. |
| [Safe infrastructure changes](../STYLE_GUIDE.md#state-management) | Level 2 (Capable) | Keep state and plan artifacts private, recognize that `sensitive = true` does not remove a value from state, and review a plan for unexpected destroys or replacements using the guide's [plan review steps](../STYLE_GUIDE.md#reviewing-plan-output). Applying changes still follows the project's authorization process. |
| [Module documentation](../STYLE_GUIDE.md#module-readme-requirements) | Level 2 (Capable) | For a module change, update its README usage example and relevant input, output, and version information; keep variable and output descriptions accurate. |

## AI-Assisted Work

AI tools are optional. A human who reviews hand-written or AI-generated Terraform code uses the same configuration, guide-application, compatibility, validation, safety, and documentation skills. Expertise with AI tools is not a prerequisite for using this guide.
