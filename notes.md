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
## Task 4: add
1. What is Post-Redirect-Get and which problem does it solve?
After saving, the page redirects, so refreshing doesn't save the event twice.

2. Which function validated the seats? What does it return for "ten"?
filter_var. It returns false.

3. How is the date validated?
It checks it is a real Y-m-d date and that it is not in the past.

4. What was the message when I changed the category value in DevTools?
Choose a category from the list.

5. Where should text be escaped?
When it is printed, so the saved data stays as it was typed.
## Task 5: delete and export
| Address | Status | What the page shows |
| events.php | 200 | events list |
| delete.php | 405 | Method Not Allowed message |
| nonexistent.php | 404 | Not Found |
| data/events.json | 403 | Forbidden |
| export.php | 200 | CSV downloads |

1. Delete changes data, and links can be opened by accident or by crawlers.
2. They say the file is CSV and make the browser download it.
3. It removes folder parts, so only files in uploads can be deleted.
4. It puts quotes around the value.
## Task 7: attack table
| # | What I did | What happened | Code that stopped it |
| 1 | Script in title | Shown as text | e() |
| 2 | Script in search | Shown as text | e() |
| 3 | Opened delete.php | 405 | REQUEST_METHOD check |
| 4 | Sent id=abc | Does not exist | filter_var |
| 5 | Big image | Size error | file size check |
| 6 | Fake image | Image error | finfo, getimagesize |
| 7 | Opened data and uploads | Forbidden | .htaccess |
| 8 | SQL text as id | 404 JSON | filter_var |

Something I would still improve: CSRF tokens, login and a real database.