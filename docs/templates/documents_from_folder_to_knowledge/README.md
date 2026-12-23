# Product documents from a folder to knowledge cards

Reads PDF documents from a folder, lets a model list the products or services in them, and prepares
cards. The cards wait in a draft until an administrator publishes them.

## Setup

1. Install the File Transfer and Docling extensions. Connect your FTP, SFTP, S3 or Dropbox folder and
   your Docling server.
2. Choose the folder connection in **List the folder**, **List the folder again** and **Fetch the
   file**, and the Docling connection in **Read the text of the document**. In both List steps set the
   path of the folder.
3. In the three Compare steps and in **Save the cards as a draft** choose the knowledge base. In
   **Company knowledge** it must allow updates by workflows. Choose the card type and match the price
   to its field.
4. Choose a model for the agent **Document record reader** and enable the agent. This model receives
   the text of the documents.
5. Add a schedule. An unchanged document is not read again, so the model is asked only about new and
   changed ones.

## What happens

| In the folder | Result |
|---|---|
| A new or changed document | Its cards wait in the draft. Every card keeps the document as its original |
| A record that is gone from its document | Its card is taken out when the draft is published |
| A document that is gone | Nothing. Folders are often cleaned |
| A new document with the same codes, and the old one is gone | Its records continue the same cards |
| A document in which the model finds no record | It is named in the result and not read again until it changes. Cards it had before stay as they are |
| A document that is too long to be read whole | It fails, and no card is made from a part of it. Divide it |
| A document that cannot be read | The run ends as failed, its steps "Note the file as failed" name the file, and the next run tries again |

A model can miss a record or read a value wrongly. Compare the cards with the original before you
publish the draft.
