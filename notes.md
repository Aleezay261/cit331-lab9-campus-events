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