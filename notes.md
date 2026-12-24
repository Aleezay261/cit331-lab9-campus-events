## Task 2: storage
1. What does LOCK_EX do and why does a web application need it?
It locks the file while writing, so two requests can't write at the same time.

2. What does loadEvents return when the file is damaged? Why not let the error show?
An empty array. The page doesn't crash and visitors don't see details of the code.

3. Why is the data folder blocked with .htaccess?
So nobody can open events.json in the browser.

4. What did the test page print for each row?
6, 7, yes, 7, yes, yes, 6

5. What would happen if two visitors saved at the same instant without a lock?
The writes could mix or one could replace the other, so data gets lost or damaged.
## Task 3: list
| Address | Events shown |
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |

1. It lets the function use those outside variables.
2. Dates are YYYY-MM-DD, so text order is the same as date order.
3. So a visitor can't put their own text or script on the page (XSS).
4. count, array_filter, array_sum, array_column and array_count_values.