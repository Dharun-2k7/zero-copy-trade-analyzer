# zero-copy-trade-analyzer
A C++ trade log analyzer focused on zero copy parsing, parallel aggregation, and low latency data processing principles for quant/HFT oriented systems.

# Zero Copy Trade Analyzer

This is a beginner systems project written in C++.

I am building this project to improve my understanding of:

- Zero copy parsing using std::string_view
- Safe memory handling using std::span
- Parallel aggregation using threads
- Writing performance-aware C++ code

The idea is to simulate processing a large trade log (Ticker, Price, Volume) and compute statistics like VWAP efficiently.

---

## Why I’m Building This

I’m preparing for Software Engineering roles in quantitative finance / HFT environments, where handling large data feeds with low latency and minimal memory overhead is important.

This project is a hands on way for me to:

- Move beyond competitive programming
- Practice systems level thinking
- Learn modern C++ properly

---

## Learning Resources

- *A Tour of C++ (Bjarne Stroustrup)*
- C++20 documentation (cppreference)
- Concurrency and memory model references
- Various low latency system design articles

---

## Current Status

Just getting started.
Initial focus: single threaded correct version.
Parallelization and optimizations will be added step by step.
