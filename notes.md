# Lab 9 notes

## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array?
A gap. The other keys stay the same, they are not renumbered.

2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list?
It keeps the original keys of the matching items. array_values() gives keys from 0 again.

3. What is the PHP equivalent of JavaScript's map, filter and reduce?
array_map, array_filter and array_reduce.

4. What does usort need as its second argument, and what does <=> return?
A function that compares two items. <=> returns -1, 0 or 1.

5. Why is an array of records the same shape as JSON?
The list is like a JSON array and each record is like a JSON object.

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

1. What does use() do in the filter function?
It lets the function use those outside variables.

2. Why can the date be compared as a string?
Dates are YYYY-MM-DD, so text order is the same as date order.

3. Why are flash messages looked up in an array?
So a visitor can't put their own text or script on the page (XSS).

4. Which array functions calculate the statistics?
count, array_filter, array_sum, array_column and array_count_values.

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

1. Why must delete use POST?
It changes data, and links can be opened by accident or by crawlers.

2. What do the two headers in export.php do?
They say the file is CSV and make the browser download it.

3. Why does delete.php use basename() before unlink()?
It removes folder parts, so only files in uploads can be deleted.

4. What does fputcsv do for a value with a comma?
It puts quotes around the value.

## Task 6: upload
| Test | Result |
| Normal PNG | Saved and thumbnail shown |
| File over 1 MB | Size error, not saved |
| fake.jpg (really text) | Real image error, not saved |
| shell.png (really PHP) | Real image error, not saved |

1. Why check with finfo? The file name and browser type can be faked.
2. Why a random name? So files can't overwrite each other or use a harmful name.
3. What does .htaccess in uploads protect against? Running PHP files from that folder.
4. Which settings limit upload size? upload_max_filesize and post_max_size.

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

