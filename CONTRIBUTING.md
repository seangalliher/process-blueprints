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

## Optional local checks

With the library and [Blueprint Composer](https://github.com/seangalliher/blueprint-composer)
checked out side by side, install the Composer app dependencies with Node 24.
From the Composer app directory, run
`npm run library:check -- ../../process-blueprints BASE_COMMIT`.
Replace BASE_COMMIT with the full commit ID of the library version you
started from. The command checks your local HEAD. Commit locally before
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
