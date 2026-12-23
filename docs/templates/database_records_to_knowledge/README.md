# Database records to knowledge cards

Keeps the cards of a knowledge base the same as a table of your database. The model writes only
the text of new and changed records; every exact value is copied from its column.

## Setup

1. Save a query for the dataset and have an administrator approve it. It reads the table in parts:
   500 records after the last one that was read. Replace the names by yours:

   ```sql
   SELECT id, name, town, kind, price_eur, pets, transfer, distance_to_sea_m
     FROM places
    WHERE id > :after
    ORDER BY id
    LIMIT 500
   ```

   `after` is an integer parameter. A table with another key needs a view with a number.
2. In **Read the next 500 records** choose this query and its version. Leave the row limit at 501:
   a full part and a cut one can then be told apart.
3. In the two Compare steps, the two Save Draft steps and **Publish the changes** choose the
   knowledge base. In **Company knowledge** it must allow updates by workflows. Match the columns to
   the fields of your card type.
4. Choose a model for the agent **Knowledge card writer** and enable the agent.
5. For the first run take **Publish the changes** out, read some cards of the draft, then put the
   step back.
6. Add a schedule. When nothing has changed, a run asks no model and publishes nothing.

Do not load purchase prices or data of your customers into a base that all employees read.

If a part cannot be read, the run stops and nothing is unpublished. If more than a fifth of the
cards would go at once, they stay in a draft for an administrator.
