# Lab: Time Complexity & Algorithmic Trade-Offs

## Overview

This program is a C++20 project designed to demonstrate and analyze the performance trade-offs between different algorithms for sorting and searching data. It provides a clear, empirical look at how algorithmic complexity (Big O notation) impacts real-world performance as the size of the dataset grows ($N = 50, 500, 2000$).

The study focuses on two key areas:

1. **Building a Sorted Dataset**: It compares two methods for creating a sorted list of products:
   * **Sequential Insertion**: Adding items one by one into a list while maintaining sorted order. This has a time complexity of **$O(N^2)$**.
   * **Batch Sorting**: Adding all items to an unsorted list and then sorting it in a single operation using `std::sort`. This has a time complexity of **$O(N \log N)$**.
2. **Searching for Data**: Once the data is sorted, it compares two search algorithms across 1,000 randomized runs:
   * **Linear Search**: Iterating through each item in the list until the target is found. This has a time complexity of **$O(N)$**.
   * **Binary Search**: Efficiently finding an item in a *sorted* list by repeatedly dividing the search space in half. This has a time complexity of **$O(\log N)$**.

## Project Files & Deliverables

- `main.cpp` — Orchestrates the performance study for `N = 50, 500, 2000` (`BATCH_TEST_RUNS = 1000`).
- `Product.h` / `Product.cpp` — `Product` class representing catalog items.
- `SearchLab.h` / `SearchLab.cpp` — `SearchLab` container managing raw `Product*` pointers (Rule of Three) and instrumented sorting/searching methods.
- `CMakeLists.txt` — CMake build configuration (`BinarySearchSort`, C++20).
- `program_output.txt` — Captured console output from running `BinarySearchSort.exe`.
- `Analytical_Report.txt` — Complete numbered answers (1–12) referencing empirical results and code traces.
- `sorting_cost_chart.png` — Sorting/Insertion total comparisons chart (logarithmic Y-axis).
- `searching_cost_chart.png` — Linear vs. Binary Search average comparisons chart (linear Y-axis).

## Build and Run

### Standalone Compilation (Clang++)

```powershell
clang++ -std=c++20 -O2 main.cpp Product.cpp SearchLab.cpp -o BinarySearchSort.exe
.\BinarySearchSort.exe
```

### CMake Build

```powershell
cmake -B build -S .
cmake --build build
.\build\Debug\BinarySearchSort.exe
```

## Empirical Results Summary

| Dataset Size ($N$) | Sequential Insertion $O(N^2)$ Total (Avg/Item) | Batch Sort $O(N \log N)$ Total (Avg/Item) | Linear Search $O(N)$ Empirical Avg | Binary Search $O(\log N)$ Empirical Avg | Search Efficiency Gain |
| --- | ---: | ---: | ---: | ---: | ---: |
| 50 | 1,225 (24.50) | 154 (3.08) | 26.01 | 8.69 | 3.0x |
| 500 | 124,750 (249.50) | 3,077 (6.15) | 251.20 | 15.00 | 16.8x |
| 2000 | 1,999,000 (999.50) | 16,319 (8.16) | 1011.54 | 18.95 | 53.4x |

### Sorting / Insertion Cost (Logarithmic Scale)

![Sorting / Insertion Cost Comparison](sorting_cost_chart.png)

### Searching Cost (Linear Scale)

![Searching Cost Comparison](searching_cost_chart.png)

## Key Terms

* **Comparison**: The fundamental operation counted by the program to measure performance. In the context of this program, it refers to comparing two `Product` IDs to determine their relative order.
* **Time Complexity (Big O Notation)**: A way to describe how the runtime of an algorithm scales with the size of the input ($N$).
  * **$O(N^2)$**: Performance is proportional to the square of the input size. This is generally inefficient for large datasets.
  * **$O(N \log N)$**: A very efficient sorting complexity. Performance grows slightly faster than linear.
  * **$O(N)$**: Linear complexity. The runtime grows directly with the input size.
  * **$O(\log N)$**: Logarithmic complexity. The runtime grows very slowly, even for very large datasets. This is the hallmark of an extremely efficient search algorithm.
* **Sequential Insertion**: Building a sorted list by scanning for the insertion point of each new element, leading to $O(N)$ work per insertion and $O(N^2)$ total cost.
* **Batch Sort**: Sorting an entire collection of items at once using `std::sort` in $O(N \log N)$ time.
* **Linear Search**: A simple search method that checks every element in a list sequentially until the desired element is found.
* **Binary Search**: A fast search algorithm that requires the list to be sorted. It works by repeatedly halving the portion of the list that could contain the item.

## How to Interpret the Results

The program runs the performance study for `N = 50`, `N = 500`, and `N = 2000`, printing a detailed analysis for each.

### [1] Sorting / Insertion Cost Comparison

* **Sequential Insertion ($O(N^2)$)**: Represents the cost of building the list by inserting items one by one. This number grows quadratically as $N$ increases (1,225 at $N = 50$ to 1,999,000 at $N = 2000$).
* **Batch Sort ($O(N \log N)$)**: Represents the cost of sorting the list all at once. This method is significantly more efficient than sequential insertion, especially for large $N$ (122.49x fewer comparisons at $N = 2000$).

### [2] Search Cost Comparison

* **Linear Search ($O(N)$)**: The Empirical Average stays close to the Theoretical Average of **$N/2$**.
* **Binary Search ($O(\log N)$)**: The Empirical Average remains bounded below the Theoretical Worst case of **$\sim 2 \cdot (\lfloor \log_2 N \rfloor + 1)$** (due to two ID comparisons per loop iteration in `SearchLab::binarySearch`), growing from 8.69 at $N = 50$ to 18.95 at $N = 2000$.

### Conclusion

* **Initial Load**: It is far more efficient to use a **Batch Sort ($O(N \log N)$)** to prepare your data than to build a sorted list via **Sequential Insertion ($O(N^2)$)**.
* **Search Time**: Once the data is sorted, **Binary Search ($O(\log N)$)** provides vastly superior performance compared to **Linear Search ($O(N)$)**.
