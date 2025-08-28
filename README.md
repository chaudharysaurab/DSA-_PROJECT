# DSA-_PROJECT
# DSA_Project --- C++ Menu-Driven DSA Library

This project is a **menu-driven C++ program** that demonstrates core
**Data Structures and Algorithms (DSA)**, based on the summer training
curriculum described in the report. It includes arrays, linked lists,
stacks, queues, hash maps, heaps, trees, graphs, and dynamic programming
examples.

------------------------------------------------------------------------

## Features Implemented

### 🔹 Arrays

-   Rotation using reversal algorithm
-   Maximum subarray sum (Kadane's algorithm)
-   Binary search on sorted array

### 🔹 Linked List

-   Insert elements
-   Delete by value
-   Reverse list
-   Detect cycle

### 🔹 Stack

-   Push, pop, top operations
-   Balanced parentheses checker

### 🔹 Queue

-   Circular queue with dynamic resizing

### 🔹 HashMap (Separate Chaining)

-   Insert (put)
-   Get
-   Delete (erase)
-   Print contents

### 🔹 Heap (Min-Heap)

-   Insert
-   Extract minimum
-   Heap sort

### 🔹 Binary Search Tree (BST)

-   Insert
-   Delete
-   Search
-   Inorder traversal

### 🔹 Graph

-   BFS (Breadth-First Search)
-   DFS (Depth-First Search)
-   Dijkstra's shortest path algorithm

### 🔹 Dynamic Programming

-   0/1 Knapsack (Bottom-up DP)
-   Longest Increasing Subsequence (O(n log n))
-   Matrix Chain Multiplication (Classic DP)

------------------------------------------------------------------------

## Project Structure

Currently, everything is contained in a **single file** (`main.cpp`) for
simplicity. It can be modularized into multiple headers and source files
if needed.

    DSA_Project/
    │── main.cpp        # Contains all implementations and menu

------------------------------------------------------------------------

## Build Instructions

### On Linux / Mac:

``` bash
g++ -std=c++17 -O2 -pipe -static -s -o dsa_project main.cpp
./dsa_project
```

### On Windows (MinGW):

``` bash
g++ -std=c++17 -O2 -o dsa_project.exe main.cpp
dsa_project.exe
```

------------------------------------------------------------------------

## Sample Run

    ================ DSA Project Menu ================
    1. Arrays
    2. Linked List
    3. Stack
    4. Queue
    5. HashMap (Chaining)
    6. Heap (MinHeap + Sort)
    7. BST
    8. Graph (BFS/DFS/Dijkstra)
    9. Dynamic Programming (Knapsack/LIS/MCM)
    0. Exit
    Choice: 1

    --- Arrays Demo ---
    Enter n: 5
    Enter 5 integers: 1 2 3 4 5
    Original: 1 2 3 4 5
    Rotate right by k. Enter k: 2
    After rotate: 4 5 1 2 3
    Max subarray sum (Kadane): 15 (length=5)
    Binary search. Enter target: 3
    Sorted: 1 2 3 4 5
    Index of target: 2

------------------------------------------------------------------------

## Future Improvements

-   Split into **modular headers/source files**
-   Add **unit tests**
-   Implement more advanced algorithms (Segment Tree, Fenwick Tree,
    Trie)
-   GUI or Web-based visualization

------------------------------------------------------------------------

## Author

👨‍💻 **Saurab Kumar Chaudhary**\
Summer Training Project --- *Splen Technologies and Education Pvt Ltd*\
Topic: *Data Structures and Algorithms 
