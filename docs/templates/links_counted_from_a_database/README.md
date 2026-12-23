# Links between cards, counted from a database

Counts what goes together, such as the products on one receipt, the parts of one job or the tours
one group books, and links the cards of a knowledge base by it.

## Setup

1. Save two queries for the dataset and have an administrator approve them. Replace the names by
   yours. The first one counts all cases:

   ```sql
   SELECT count(DISTINCT case_no) AS all_cases
     FROM shop_receipts
    WHERE case_no > 0
   ```

   The second one counts the pairs. `all_cases` is an integer parameter:

   ```sql
   SELECT a.code AS first_key, b.code AS other_key,
          count(DISTINCT a.case_no) AS cases,
          round(CAST(count(DISTINCT a.case_no) * :all_cases AS numeric)
                / (max(count(DISTINCT a.case_no)) OVER (PARTITION BY a.code)
                   * max(count(DISTINCT a.case_no)) OVER (PARTITION BY b.code)), 2) AS strength
     FROM shop_receipts a
     JOIN shop_receipts b ON b.case_no = a.case_no
      AND (b.code = a.code OR (a.side = 'first' AND b.side = 'other'))
    WHERE a.case_no > 0
    GROUP BY a.code, b.code
   HAVING count(DISTINCT a.case_no) >= 5
    ORDER BY first_key, strength DESC
   ```

   `side` says which of the two groups a product is in: paints are `first`, brushes are `other`.
   For links within one group replace the condition in brackets by `b.code >= a.code`.
2. `first_key` and `other_key` must be the keys of the cards. The pair of a card with itself is how
   the query learns the cases of one card; the step leaves it out.
3. `strength` says how much more often than by chance a pair comes. 1 is chance. **Save the links**
   leaves out everything below 1.2.
4. Choose both queries, the knowledge base and the kind of link in the steps. The base must allow
   updates by workflows.
5. Add a schedule, for example once a week.

A query returns at most 1,000 rows. When there are more pairs, ask for more cases than five.
