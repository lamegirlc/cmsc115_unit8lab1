# cmsc115_unit8lab1

# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Tiona Whilby

## GitHub Repository URL
https://github.com/lamegirlc/cmsc115_unit8lab1.git

---

# Commit 1: Initial Commit

## What did you include in this commit?
- The original BuggyProgram, three JUnit test classes, Maven configuration, and README file.

## What was the purpose of this commit?
- To save the original program before making any changes.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
- Both testGrades and testEdges failed.

## What was the issue in the code?
- The return values were switched, and the comparison operators did not include the correct boundary scores.

## What change did you make to fix it?
- I corrected the return values and changed the > operators to >=.

## How did the tests help guide your fix?
- The tests showed me the expected results and helped me correct the errors. Both tests passed after the fix.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
- All three tests failed: testSumEvenNumbers, testOddNumbers, and testEmpty.

## What was the issue in the code?
- The loop went outside the array bounds, and the sum started at 1 instead of 0.

## What change did you make to fix it?
- I changed the starting sum to 0 and changed the loop condition from <= to <.

## How did the tests help guide your fix?
- The tests helped me identify the array indexing error. After correcting the code, all three tests passed.
-

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
- testSumRangeReverseOrder failed.

## What was the issue in the code?
- The loop did not run when the starting number was greater than the ending number.

## What change did you make to fix it?
- I added an if statement to swap the starting and ending numbers when they were in reverse order.

## How did the tests help guide your fix?
- The failed test showed that the method returned 0 instead of 15 when the numbers were reversed. After the fix, all tests passed.


---

# Overall Reflection

## Which task was the easiest to fix? Why?
- Task 1 was the easiest because I only needed to correct the return values and comparison operators.

## Which task was the most difficult? Why?
- Task 2 was the most difficult because I had to understand why the loop was going outside the array bounds.

## How did Git help you track your progress through the debugging process?
- Git allowed me to save each fix separately and keep track of the changes I made.

## Why is it important to make small, frequent commits when debugging code?
- Small commits make it easier to identify changes and return to a previous version if something goes wrong.

## What did you learn about using JUnit tests to guide debugging?
- I learned how to use failed tests to identify errors and verify that my corrections worked.

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
- I completed all three debugging tasks and updated my README with my reflections.

## Why is it useful to document your work after completing a programming task?
- Documentation helps others understand what was changed, why it was changed, and how the problems were resolved.

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
-

## Why is it useful to document your work after completing a programming task?
-