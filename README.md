# Process Blueprints

Reusable company and process designs for Blueprint Composer. Start with a business
problem, decide which steps need people, and review where a skill or agent
can help. See [Licensing](#licensing) for reuse terms.

[What changed in the library](CHANGELOG.md) · [Suggest an improvement](CONTRIBUTING.md)

## Summit Pumps reference company

Summit Pumps is the fictional manufacturer used to connect this library,
Blueprint Composer and the [interactive website](https://composerblueprints.com/?explore=CO-101#model).
Follow [the invoice hold](https://composerblueprints.com/?explore=AG-104#model)
to see how Receiving and Accounts Payable reconcile ten billed and eight recorded.
The public example uses simulated data.

### Try the company example

[Download Summit Pumps v1](https://raw.githubusercontent.com/seangalliher/process-blueprints/main/company-models/summit-pumps.blueprint.json)
and save it as JSON. In a [Blueprint Composer build with Summit example support](https://github.com/seangalliher/blueprint-composer/commit/8f2a1611e2fe02c7464d1f69421d2eb53f51ddc0),
choose **Blueprint library → Import JSON**. You can also start the included
example from **Help & tours → Start Summit Pumps tour**.

1. Check the second slip at Receiving, then ask the analyst to repeat the match.
2. As the AP owner, decide whether to retain the draft. Try reversing the second receipt.
3. Find AG-104. Customize the monthly review limits and simulate an outage.
4. Download your example and reopen it to return to that agent with your own assumptions.

The file contains the hierarchy, seven linked invoice designs and a dated rehearsal.
It opens in a temporary preview. Use fictional names. Choose **Review invoice
collection** to save a process separately. With [company adoption support](https://github.com/seangalliher/blueprint-composer/commit/0e6738cc64dca31ee5daa7eedc9980c464a7b388),
choose **Add to a company** to review dependencies and confirm a local copy
in a new or existing company. There are no ERP changes, payments, observed
results or real approvals. Older builds can use the collection below.

Original file SHA-256 · `e3305a82eeb33c75562c3ebdbd08ee5364cb4bc4d86a91668ba30b984e3e6572`.
See [verification and reuse](https://github.com/seangalliher/blueprint-composer/tree/8f2a1611e2fe02c7464d1f69421d2eb53f51ddc0/samples/company-models).
Summit Pumps by Sean Galliher includes the unchanged invoice collection
from [0a79c87](https://github.com/seangalliher/process-blueprints/tree/0a79c875fe91d47d520af00551411522d4c38d8c).
Both are shared under [CC BY 4.0](LICENSE).

## Vendor invoice exceptions

An invoice arrives for ten units. The receipt covers eight. What should the
accounts payable team do before approving a resolution note?

1. For Blueprint Composer Alpha 32 or newer, save the [complete collection](https://raw.githubusercontent.com/seangalliher/process-blueprints/main/vendor-invoice-exceptions/collection.json). For the process alone, download [blueprint.json](https://raw.githubusercontent.com/seangalliher/process-blueprints/main/vendor-invoice-exceptions/blueprint.json) using **Save as**.
2. In Composer Alpha 5 or later, open **Blueprint library → Import blueprint.json**.
3. Review the steps and agent instructions. Assign a local owner and select
   **Add to my library**. Customize the new draft in the blueprint editor.
4. Compare **One case** and **Recurring** on the Blueprint tab. Keep the
   shortage on hold until a person verifies the evidence.

| Resource | Use |
| --- | --- |
| [Invoice collection](vendor-invoice-exceptions/collection.json) | Process, company inputs, review app, workflow, agent, skill and read-only business skill with three invented cases |
| [Process pack](vendor-invoice-exceptions/blueprint.json) | Ten steps with explicit approval and exception branches |
| [Cowork prompts](vendor-invoice-exceptions/cowork.md) | Investigate a single case using the linked Cookbook recipe |
| [Skill draft](vendor-invoice-exceptions/invoice-exception-triage/SKILL.md) | Review a reusable procedure before adapting it locally |
| [Inline agent](vendor-invoice-exceptions/inline-agent.json) | Inspect instructions and structured output for the advisory step |
| [Studio review plan](vendor-invoice-exceptions/studio-review-plan.json) | Inspect the generated review and outstanding implementation steps |

Import either collection.json or blueprint.json into Composer. The Studio plan and agent are
design references. They cannot be deployed directly to Copilot Studio.
No connections, live data or approver identities are supplied. Tolerances
and policies are illustrative. Validate local controls separately.
The sample never posts invoices or sends payments.

## Licensing

| Files | License |
| --- | --- |
| Company examples in company-models, collection.json, blueprint.json, cowork.md, inline-agent.json, studio-review-plan.json, documentation and diagrams | [CC BY 4.0](LICENSE) |
| Skill implementations including SKILL.md, scripts and executable workflow definitions | [MIT](LICENSE-CODE) |

The inline agent and Studio review plan here describe instructions and a
proposed design. Neither is an executable workflow. Retain MIT notices with
code copies. Composer itself remains Apache 2.0. The [original release](https://github.com/seangalliher/process-blueprints/tree/18983b2) remains available under Apache 2.0.

Suggested credit for an adaptation (replace the last sentence with your changes)

> [Vendor invoice exceptions](https://github.com/seangalliher/process-blueprints/tree/main/vendor-invoice-exceptions)
> by Sean Galliher, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
> Adapted the approval routing for our team.

## Contribute

Export a reviewed design from **My library → Share**. Remove private text,
credentials, customer data and environment references. Include only content
you have permission to distribute under the applicable license above.
Preserve earlier credits, declare your public name and describe your changes.
Use a Composer build with **Attribution & history** for automatic credit.
Alpha 5 can import this pack but drops credits on re-export. If you use
that version, restore the credits and license notices before sharing.
Include any required third-party notices. In a pull request, add
a folder with blueprint.json, a fictional case, the expected outcome, and
any human approvals. Describe your local import test. Keep all submissions
draft-only and free of executable scripts.

Microsoft product names describe compatibility. This is a personal project
and does not represent Microsoft.

## Publishing to the library

Merging into main automatically updates [Composer Blueprints](https://composerblueprints.com/).
Check [publication status](https://github.com/seangalliher/process-blueprints/actions/workflows/publish.yml)
to confirm that the live catalog and downloads match the release. Pull requests
do not deploy. If a release fails, correct the problem on main or rerun the workflow.

Use one lowercase folder per design (letters, digits and hyphens) with a public
single-process blueprint.json exported from Composer. The site reads the name,
summary, business area and author from the pack. Optional listing.json may
supply a public-facing title and summary without modifying the import file.
Only include those fields if they should override the pack.

An optional collection.json adds the seven linked invoice designs to the same
process revision. Validate the file in Composer, keep the process and sources
identical to blueprint.json and use invented examples only. A selection saved
for reference is not a complete collection.

Other supported companion files are inline-agent.json, studio-review-plan.json,
cowork.md and one skill folder containing SKILL.md. Use a level-two heading
for each Cowork prompt. Removing a collection or companion removes its download
on the next successful release. Keep public attribution and reuse permissions
current. Never put private information into a submission.
