# Lab 02: Benchmarking Basics

I counted basic operations and timed five functions (constant, log, linear, n log n,
quadratic) at n = 1,000 to 8,000. Counts matched theory exactly (quadratic = n(n-1)/2
= 499,500 at n = 1,000). When n doubled, timing ratios were about 2 for linear,
about 2.2 for n log n, and about 4 for quadratic. Constant and log were too fast to
time reliably.

For the duplicate checkers, Version 1 (nested loops) and Version 2 (AI-written, hidden
loop via `in` on a slice) both had ratios near 4, so both are Θ(n²). Version 3 (set)
had ratios near 2, so it is Θ(n), at the cost of Θ(n) extra memory. At n = 8,000,
Version 1 took 1.32 s and Version 3 took 0.00045 s.

Files: lab02_arizala.ipynb, growth.png