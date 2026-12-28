# Share a blueprint improvement

Start with one change another team could try. Keep your company configuration,
customer records, internal prompts, environment links, people and performance
data private. Inspect the files before uploading anything to GitHub, including
a fork. Pull request checks happen after upload.

## Suggest an improvement without writing code

Open an issue with a fictional example, the result you expected, what happened
instead and who should decide. For example, an invoice bills ten units and
the warehouse receives eight on Monday and two on Tuesday. A comparison using
only Monday's receipt reports a shortage. Which receipts count if one was
reversed? Explain how a reviewer should handle the uncertainty.

## Submit a design

1. Fork this library. Record the original folder and revision. Export the
   public design from Composer, preserving its public credit and source
   references. Use a new folder for a different process.
2. Follow the [library file layout](README.md#publishing-to-the-library).
   When updating a design, increment the revision and update any linked
   collection together. Keep a working import for users who only want the
   process. Explain changed roles, controls and dependencies.
3. Test a fictional normal case and an exception. Include a rejected or
   incomplete case for a human approval. Confirm what stops and what still
   needs human review. Record whether you used a local preview, a sandbox
   or an independent retest. Never submit live evidence.
4. Review the [licensing terms](README.md#licensing) and inspect every file
   for private information. Open a pull request. A maintainer reviews the
   proposed design, credits, permissions and synthetic results before merge.

## Record what changed

Append a section to [CHANGELOG.md](CHANGELOG.md) for each changed design
folder. Use its exact name after the two hash marks. Describe the effect
on users and any checks they should repeat. Include changes to prompts,
skills and other companion files. For license changes use the heading
`## licenses`. Leave earlier entries intact. For example,

```markdown
## early-receipt-check

Receiving checks the confirmed quantity before invoice review. Confirm
that incomplete receipts stay on hold and a reviewer can still reject.
```

Save as UTF-8 with LF line endings. Use fictional details only.

## Review and recovery for maintainers

Read the change history and compare the review summary with the files in
the pull request. It lists the base and checked commits and the SHA-256
of each changed download. Verify rights, business behavior and permission
changes separately. Review any workflow edits before relying on their checks.

If a release needs correction, locate the last working version in the
[publication runs](https://github.com/seangalliher/process-blueprints/actions/workflows/publish.yml).
Use the commit in the successful publication summary, which can differ
from the triggering commit. Compare the full folder from that commit,
including its companion files, with the new version. Recover in a fresh
branch. Keep credits and approval routes, increment the revision for
changed designs, append a recovery note and submit for review. Keep the
published history intact. After approval verify both the catalog commit
and the downloaded files against the new publication.

## Example from the Composer outcome review

Choose **Prepare community contribution** and check the credits and rights.
For the early receipt proposal, place blueprint.json and collection.json
together in a new early-receipt-check folder. Copy the review brief into
the pull request description and add your manual checks. Keep the brief
outside this repository. Compare the receipt total with and without the
second delivery, then check what happens when the AP owner says no.

The company-models folder currently contains one approved sample. The check
requires the original Summit Pumps file byte for byte. Keep tailored copies
and files that open on a selected object private. Propose a new synthetic
company through an issue first so the example and importer can be reviewed.

## Share a variant alongside its parent

For a different approach to the same process, export a new pack with a
distinct pack ID, a higher revision and its own folder. Keep the original
process and blueprint IDs, inherited credits, human approvals and decision
routes. For an invoice collection, use the full collection as the parent
and submit both exported JSON files.

Start from the exact published file in the base commit. A text editor or
Git checkout can change line endings. If the parent check fails, download
the raw file at that commit and export again. The check compares committed
bytes. A new file in your pull request cannot serve as a trusted parent.
Keep the original parent reference on later edits to an accepted variant.

## Optional local checks

With the library and [Blueprint Composer](https://github.com/seangalliher/blueprint-composer)
checked out side by side, install the Composer app dependencies with Node 24.
From the Composer app directory, run
`npm run library:check -- ../../process-blueprints BASE_COMMIT`.
Replace BASE_COMMIT with the full commit ID of the library version you
started from. New variants require this baseline.
The command checks your local HEAD. Commit locally before
checking. It ignores unsaved edits.

Keep both license files in the repository. Each design can have one
SKILL.md because downloads put it directly in the design folder. Save
JSON as UTF-8 without a byte order mark. If you change the title or summary
in listing.json, use nonblank text. Omit a field to use the design default.

The automated review checks public process files, linked invoice cases,
source credits, approval routes and some patterns of sensitive data. It
cannot determine whether you have permission to publish, validate the
business meaning of a change or certify a working deployment. When a review
fails, correct the source design and re-export it. A pull request does not
deploy to a customer environment.
