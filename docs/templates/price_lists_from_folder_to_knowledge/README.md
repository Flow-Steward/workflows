# Price lists from a folder to knowledge cards

Reads Excel price lists from a folder and keeps the cards of a knowledge base the same. It needs no
model: every value is copied from its column.

## Setup

1. Install the File Transfer extension and connect your FTP, SFTP, S3 or Dropbox folder.
2. Choose this connection in **List the folder**, **List the folder again** and **Fetch the file**. In
   both List steps set the path of the folder.
3. Each file needs the columns Code, Name, Text and Price in its first row. When yours have other
   names, write them into both Save Draft steps, and the column with the code into **Find new and
   changed rows** and **Find rows that are gone**. A code may be in a file only once.
4. In the three Compare steps, the two Save Draft steps and **Publish the cards** choose the knowledge
   base. In **Company knowledge** it must allow updates by workflows. Choose the card type and match
   the price to its field.
5. For the first run take **Publish the cards** out, read some cards of the draft, then put the step
   back.
6. Add a schedule. An unchanged file is not fetched again.

## What happens

| In the folder | Cards |
|---|---|
| A changed row | The card is updated and names the row and the version of the file it comes from |
| A row that is gone from its file | The card is unpublished |
| A file that is gone | Nothing. Folders are often cleaned |
| A new file with the same codes, and the old file is gone | The new rows continue the cards. Cards of rows that the new file does not name stay published |
| A new file with codes of a file that is still there | The file fails: two lists would change the same cards in turn |
| A file that is still being written | It is left for the next run |
| A file that cannot be read | The run ends as failed, its steps "Note the file as failed" name the file, and the next run tries again. The other files are loaded |

If more than a fifth of the cards of a file would go at once, they stay in a draft for an
administrator. The files may have any number of rows; they are read in parts of 1000. The folder may
hold up to 500 files.

Do not load purchase prices into a base that all employees read.
