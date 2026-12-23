# New release: update the system description

Reminds an administrator to update the description of a system in **Company knowledge** when a new
release is out. It reads no code, no cards and asks no model.

## Setup

1. Add an incoming webhook and match its fields. For GitHub:

   | Input | A published release |
   |---|---|
   | System | `body.repository.name` |
   | Version | `body.release.tag_name` |
   | Link to the release | `body.release.html_url` |
   | What happened to the release | `body.action` |

   Only `published` makes a reminder. For another service send this word yourself.
2. In GitHub open **Settings → Webhooks → Add webhook**, paste the address and the secret, choose the
   content type `application/json`, and select only **Releases**.
3. Add a **Send notification** rule to the step **Write the reminder**.

The description itself is updated by your assistant with access to the code. To have a model prepare
the changed cards instead, use the workflow for a new GitHub or GitLab release.
