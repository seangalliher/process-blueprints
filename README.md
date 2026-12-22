# Process Blueprints

Reusable process designs for Process Blueprint Composer. Start with a business
problem, decide which steps need people, and review where a skill or agent
can help. This independent community project is licensed under Apache 2.0.

## Vendor invoice exceptions

An invoice arrives for ten units. The receipt covers eight. What should the
accounts payable team do before approving a resolution note?

1. Download [blueprint.json](https://raw.githubusercontent.com/seangalliher/process-blueprints/main/vendor-invoice-exceptions/blueprint.json) using **Save as**.
2. In Composer Alpha 5 or later, open **Blueprint library → Import blueprint.json**.
3. Review the steps and agent instructions. Assign a local owner and select
   **Add to my library**. Customize the new draft in the blueprint editor.
4. Compare **One case** and **Recurring** on the Blueprint tab. Keep the
   shortage on hold until a person verifies the evidence.

| Resource | Use |
| --- | --- |
| [Process pack](vendor-invoice-exceptions/blueprint.json) | Ten steps with explicit approval and exception branches |
| [Cowork prompts](vendor-invoice-exceptions/cowork.md) | Investigate a single case using the linked Cookbook recipe |
| [Skill draft](vendor-invoice-exceptions/invoice-exception-triage/SKILL.md) | Review a reusable procedure before adapting it locally |
| [Inline agent](vendor-invoice-exceptions/inline-agent.json) | Inspect instructions and structured output for the advisory step |
| [Studio review plan](vendor-invoice-exceptions/studio-review-plan.json) | Inspect the generated review and outstanding implementation steps |

Only blueprint.json goes into Composer. The Studio plan and agent are
design references. They cannot be deployed directly to Copilot Studio.
No connections, live data or approver identities are supplied. Tolerances
and policies are illustrative. Validate local controls separately.
The sample never posts invoices or sends payments.

## Contribute

Export a reviewed design from **My library → Share**. Remove private text,
credentials, customer data and environment references. Include only content
you have permission to distribute under Apache 2.0. In a pull request, add
a folder with blueprint.json, a fictional case, the expected outcome, and
any human approvals. Describe your local import test. Keep all submissions
draft-only and free of executable scripts.

Microsoft product names describe compatibility. This is a personal project
and does not represent Microsoft.
