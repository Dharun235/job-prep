# Debugging round

**What it is:** you get an unfamiliar codebase with a bug or failing tests. Find it and fix it in 45–60 min while explaining. Stripe and Retool run this format. Embedded and robotics companies use "fix this code" tasks too.

**What they grade:** a calm, systematic process, more than the fix itself.

## Method (say each step out loud)

1. **Reproduce:** run it and make the bug happen.
2. **Read the error:** the full stack trace and the failing test.
3. **Narrow it down:** add prints/logging or breakpoints, and halve the search space each step.
4. **Form one hypothesis**, then test it.
5. **Make the smallest fix.**
6. **Prove it:** re-run, add a test, and explain the root cause.

## Practice (best method)

Take a **closed bug issue** in an open-source repo you use (OpenCV, kornia, supervision, ROS 2 packages):
1. Check out the commit **before** the fix.
2. Reproduce the bug and find it yourself (time-box: 45 min).
3. Compare with the real fix in the merged pull request.

Do one a week.

## Tools to be fluent in

- **Python:** `breakpoint()` / [pdb](https://docs.python.org/3/library/pdb.html), VS Code debugger, `pytest -x -k name`
- **C/C++:** `gdb` basics (break, run, bt, print, next)
- **git:** `git log -p`, `git bisect`
