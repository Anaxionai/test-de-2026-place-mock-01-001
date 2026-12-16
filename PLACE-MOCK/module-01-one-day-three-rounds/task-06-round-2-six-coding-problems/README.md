# Task 06 — Round 2: six coding problems

Goal: solve as many of six problems as you can in 80 minutes.

You will practise:

- Choosing the order of the problems

- Testing special cases before you submit

Before you start:

- Time: 90 minutes: 80 for the problems and 10 to save and submit. No AxTutor, no searching, no talking.

- Open this task and select Start task. Read all six problems before you write code.

Steps:

1. Python: Shorter message (Easy, 5 marks). Write `squeeze(text)`. Replace each run of equal letters with the letter and how many there are. Examples: `squeeze("aaabcc")` gives `"a3b1c2"`; `squeeze("abab")` gives `"a1b1a1b1"`.

2. Python: Same beginning (Easy, 5 marks). Write `common_start(words)`. Return the longest beginning that all the words share, or an empty text when there is none. Examples: `common_start(["kochi", "kollam", "konni"])` gives `"ko"`; `common_start(["tea", "coffee"])` gives `""`.

3. Python: Duty list (Easy, 5 marks). Write `rotate(nums, k)`. Move the last item to the front, `k` times, and return the new list. `k` can be bigger than the list. Examples: `rotate([1, 2, 3, 4, 5], 2)` gives `[4, 5, 1, 2, 3]`; `rotate([1, 2, 3], 4)` gives `[3, 1, 2]`.

4. SQL, on the sample tables of AxCode: Results still missing (Medium, 5 marks). For every course, show its title, how many students are enrolled and how many of them have no score yet. Put the courses with the most missing scores first, and then go by title. You get 4 rows with three columns.

5. Python: Walk around the hall (Medium, 10 marks). Write `spiral(grid)`. The grid is a list of rows. Start at the top left, walk to the right along the edge, then down, left and up, and go on inwards until you have visited every number. Return the numbers in that order. Examples: `spiral([[1, 2, 3], [4, 5, 6], [7, 8, 9]])` gives `[1, 2, 3, 6, 9, 8, 7, 4, 5]`; `spiral([[1, 2], [3, 4]])` gives `[1, 2, 4, 3]`.

6. Python: Fewest coins (Hard, 10 marks). Write `fewest_coins(coins, amount)`. You have as many coins of each value as you like. Return the smallest number of coins that gives exactly `amount`, or -1 when it is not possible. Examples: `fewest_coins([1, 2, 5], 11)` gives `3`; `fewest_coins([2], 3)` gives `-1`.

7. Use the names of the functions exactly as given, and return the result. Print the examples to test.

8. Full marks need the right result in cases that you do not see. Try an empty input, one item and a big number.

9. When 80 minutes are over, stop. Copy your output.

10. On GitHub, in this task's folder, create `round2.py`, `round2.sql` and `OUTPUT.md` with the output of both. Write in `OUTPUT.md` what is missing.

11. Select Submit to AxReview.

Done when:

- The three files are in this task's folder on GitHub

- You submitted to AxReview

Stuck?

- 15 minutes on one problem with no progress? Go to the next one. The marks of an easy problem are easier to get.

- A slow answer that is right gets the same marks as a fast one.

Save everything for this task in this task's folder, shown in the task drawer under Put this task in. AxReview reads only the files in that folder.

## What this task asks for

A timed round of 80 minutes with five Python problems and one SQL question. `round2.py` holds the functions, `round2.sql` one query on the tables students, courses and enrollments, and `OUTPUT.md` shows real runs and says what is missing.

## Files to hand in

- `round2.py`
- `round2.sql`
- `OUTPUT.md`

## What AxReview checks

AxReview reads the files you commit in this folder and checks each point below. It does not run your code.

### Needed to pass

- [ ] At least three of these six are there and right by reading them: the functions `squeeze`, `common_start`, `rotate`, `spiral` and `fewest_coins`, and the SQL query.
- [ ] `OUTPUT.md` shows output of real runs that fits the code.

### Also checked

- [ ] The functions return their result, and are safe with an empty input.
- [ ] `rotate` works when `k` is bigger than the list.
- [ ] `spiral` works for a grid that is not square, such as one row or three rows with four columns.
- [ ] `fewest_coins` does not always take the biggest coin first: for the coins 1, 3, 4 and the amount 6 it returns 2.
- [ ] The query counts all the results of a course and the ones with no score, and orders by missing scores and then by title.

### Make sure

- Examples: `squeeze("aaabcc")` is `a3b1c2`, `common_start(["kochi", "kollam", "konni"])` is `ko`, `rotate([1, 2, 3, 4, 5], 2)` is `[4, 5, 1, 2, 3]`, `fewest_coins([1, 2, 5], 11)` is 3 and `fewest_coins([2], 3)` is -1.
- The query gives: Data analysis 2 and 1, SQL for data 3 and 1, Python basics 4 and 0, Web pages 3 and 0.
