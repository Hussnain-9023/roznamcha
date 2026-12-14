# AI log

This file is part of your submission from week 5. Add one entry for each time AI helped you in a way that mattered: it wrote code you kept, it explained something you were stuck on, or it gave you an answer that turned out to be wrong.

Your teacher grades this log for honesty and for what you noticed, not for its length. "AI wrote this and I fixed two bugs" is a good entry. If you didn't use AI for a week's work, write that under the week's heading.

Copy the five lines below for each entry, and fill them in.

## Week 5

Entry 1 is required this week. Step 8 of the handout tells you what to do.

### Entry 1: two solutions, compared

-**(a summary of it):** I asked AI for level 2 ai help to help me and explain in all seven TODOs...
**What the AI produced:**  Two solutions. One copies the list with `[...entries]` and uses the built-in `sort` (O(n log n)). The other is a hand-written insertion sort (O(n²) in the worst case). I wrote my own TODO 4 code first, then compared it with these two.
- **What was wrong or missing, and how I found it:** Solution A passed all 7 tests in entry_queries_test.dart. Solution B also passed all 7. I found no bug in either. At first my entry_queries.dart still had the starter's empty TODOs, so the search and sort tests failed; I found this by reading the test output.
- **What I changed:** I kept Solution A because it is shorter, faster, and I can explain it.
- **One thing I learned:** sort changes the list it is called on, so I must sort a copy made with [...entries].
