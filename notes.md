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