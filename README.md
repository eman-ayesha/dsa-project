# DSA-ZERO2HERO

A progressive collection of Data Structures & Algorithms implementations in C++, moving from programming fundamentals to advanced concepts, culminating in a full-scale emergency dispatch simulator that combines multiple data structures into a working software system.

### Core Data Structures
- **Arrays** (`MyArray.h`) — custom dynamic/multi-dimensional array built from scratch, no `std::vector`
- **Linked Lists** (`Linked List/`) — singly and doubly linked list implementations, plus linked-list-backed **Queue** and **Stack** variants (`Linked List and Queue/`, `Linked List and Stack/`)
- **Trees** (`Trees/`) — binary tree with level-order insertion (via a custom linked queue), height/degree calculation, node search, and deletion; `General Tree/` extends this to n-ary trees
- **Graphs** (`Graphs/`) — weighted, directed graph using a linked-list-of-nodes-with-edges representation (custom `Node`/`Edge` classes, not adjacency matrices); `Graphs with Linked Adjacency/` is an alternate adjacency-list implementation
- **Sorting** (`Sorting/sorting.cpp`) — a set of classic sorting algorithms implemented and compared
- **Patterns** (`Pattern/`) — console pattern-printing exercises (loops/nested-loop practice)

### Applied System

**Emergency Response / Dispatch System** (`Project/`) — a 7-module simulation of a 911-style dispatch platform:

| Module | Responsibility |
|---|---|
| Module-1 | Case/incident management |
| Module-2 | Dispatch queue (FIFO unit assignment) |
| Module-3 | Unit pool (available responders) |
| Module-4 | History stack (action log / undo) |
| Module-5 | **Map & shortest path** — weighted graph of locations, Dijkstra's algorithm to compute the fastest route/time between an incident and the nearest unit |
| Module-6 | Database — JSON-backed persistence (`json.hpp`) |
| Module-7 | Emergency response protocol — ties the modules together into the end-to-end dispatch flow |

This capstone project demonstrates how multiple data structures work together in a real-world application. Rather than showcasing isolated implementations, it integrates a custom array, queue, stack, weighted graph, and Dijkstra's shortest path algorithm into a complete emergency dispatch workflow.
