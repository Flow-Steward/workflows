# New GitHub release: prepare the system description

When a release is out, this workflow compares it with the published description of the system in
**Company knowledge**, updates the cards that are out of date and leaves one draft. A person
publishes it when the release is installed. The workflow never publishes and never writes to GitHub.

## Before you start

- The system is described in a knowledge base of the kind System. The first description is made by an
  assistant with access to the code (skill `flow-steward-describe-system`). Its revision must be a tag
  or a commit of this repository, because the comparison starts there.
- In the menu of that base, under **Use in workflows**, allow workflows to read and update it.

## Setup

1. Choose the knowledge base in every Knowledge Base step.
2. Make a fine-grained personal access token for this one repository with the permission
   **Contents: Read-only** and nothing else.
   In the workflow, save it as the value of the input **Token that may only read the repository**. It is
   stored as a secret and never shown again.
3. Enable the agents **Out-of-date card finder** and **System description updater**, and choose a model for
   them, or a default model in the settings of the project.
   **This model receives the changed code of the folders you name, and the cards.** Use one that your
   company allows to read the code. The agents have no tools and cannot act on anything in the code.
4. Set **Folders to compare** to the parts the description covers, for example `db/, src/orders/`.
   Everything outside is not read by the model. Leave out generated files.
5. Add an incoming webhook with a signature: header `X-Hub-Signature-256`, prefix `sha256=`, encoding
   hex, the raw body signed with HMAC SHA-256. Think of a long random signing secret and keep it for
   step 6. Match the fields:

   | Input | A published release | A push to the main branch |
   |---|---|---|
   | Repository | `body.repository.full_name` | `body.repository.full_name` |
   | New revision | `body.release.tag_name` | `body.after` |
   | What happened | `body.action` | `body.ref` |
   | When it happened | `body.release.published_at` | `body.head_commit.timestamp` |

   **Start only when this happened** is `published` for releases. For a push write `refs/heads/main`.
6. In GitHub open **Settings → Webhooks → Add webhook**, paste the address and the secret, choose the
   content type `application/json`, and select only the event you want.
7. To hear about a finished run, add a **Send notification** rule. When not all employees can read the
   base, the notification only says that the run ended; open the run or the draft to see more.
8. To start it after an installation instead of a release, let your deployment call it as its last step,
   only when the installation in production succeeded. Add another incoming webhook for this, with a
   shared secret in the header `X-Deploy-Secret`, and match every input to the field of the same name
   below. **Start only when this happened** is then `installed`. Use one way to start it, not both.

   ```bash
   curl --fail-with-body -X POST "$FLOW_STEWARD_WEBHOOK_URL" \
     -H "Content-Type: application/json" -H "X-Deploy-Secret: $FLOW_STEWARD_WEBHOOK_SECRET" \
     -d "{\"repository\": \"$GITHUB_REPOSITORY\", \"revision\": \"$GITHUB_SHA\", \"event\": \"installed\", \"happened_at\": \"$(date -u +%Y-%m-%dT%H:%M:%SZ)\"}"
   ```

   Keep the address and the secret as protected secrets of GitHub Actions. A failed call must not undo the
   installation: let this step fail alone.

## What happens

| Release | Result |
|---|---|
| A new column, status or rule | One draft with the changed cards and the new revision. When the code does not say what a new column means, the draft asks you |
| Only formatting, comments, tests or other folders | Nothing: no draft and no message |
| Something new that no card describes, or something described is gone | A note for you. No card is made up or removed |
| Too much to compare, or a diff that GitHub cuts | No draft. The run asks for a full analysis by an assistant with access to the code |
| A token that is no longer valid, or an unknown revision | No draft. The run says what to check |
| The base has more cards than one run can list | No draft. The run asks for a full analysis |
| Another release before you published | It is added to the same draft. What you corrected in the draft stays |
| A change that a later release took back | Its card leaves the draft. What you corrected in it stays, and the run names it |
| The same release again, or an older one that arrives late, also when the newer one changed no card | Nothing |
| Another commit with exactly the same time as the one handled before | Nothing is changed. The run says which commit was handled, which one was not, and what to do |
| A time more than an hour in the future | The run fails and says so, and nothing is changed or remembered |
| A revision older than the published one | Nothing is changed. The run says so |
| A card for which the model gives no usable answer, also not on the second try | The other cards are saved. The run names this card, and the draft keeps the revision before: start the workflow again, or correct the card and the revision yourself |

Every run compares with the **published** description, so a release that was skipped is never lost.
Because of that the difference grows until you publish.

**When it happened** decides which of two releases is the newer one. When it is empty, the date of the
last commit counts. An installation that goes back to the published revision has no new commit, so
without this time the draft stays as it is.

**Two commits with exactly the same time.** The time cannot say which of them is newer, so the one that was
handled first stays, and the run names both. If that one is right, there is nothing to do. If the other one
is right, start the workflow by hand: open it in the builder, press **Test Run**, fill in the same
repository and event, the tag or commit in **New revision** and a later time in **When it happened**, for
example the present time, tick the confirmation and press **Run workflow**. The draft is then prepared for
it. Later releases are handled as usual. A tag is only a name: the workflow looks up its commit, so the same
commit under two tags counts as one.

A release counts as handled when its run saved a draft, or found that nothing changed. One that failed, asked
for a full analysis or only left a note for you does not count, so an older release that arrives after it is
still looked at.

When the run fails because of a time in the future, a clock was wrong: that of the service which sent
the event, or of the computer that made the last commit. Start the workflow by hand with the same
revision and the right time in **When it happened**.

## Update a copy you installed before

A newer version of this file does not change a copy you already have. Importing it again makes a
second workflow beside the first.

**Is your copy the new one?** Open the workflow and look for the step **Find the commit of the release**.
A copy without it does not notice two commits with the same time. In the copies made still earlier the
condition **Is there something for a person?** leads with **False** straight to the end and not to the step
**Remember the release as handled**, and there an older release that arrives late can bring a change back.
The new version needs Flow Steward 0.9.43 or later.

**With an assistant.** Everything of yours stays: the address and the secret of the webhook, the token,
the base, the folders and the models. An administrator connects the assistant to Flow Steward, gives it
the new file and asks:

> Bring my workflow "New GitHub release: prepare the system description" to this file. Change only the steps and the connections that differ. Keep the
> knowledge base, the token, the inputs, the models and the webhook. Show me the changes before you save.

The change is one new version of the workflow. The version before it is in the **History** of the workflow
and can be restored.

**By hand.** Import the file as a second workflow and follow the setup above for it, with the same base
and folders. Then put its address and signing secret into the webhook in GitHub, send a test, and switch the
old workflow off. Do not leave both on: every release would start twice.

A run that is already going finishes in the version it started with.
