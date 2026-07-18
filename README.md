# DSA-ZERO2HERO

A progressive collection of Data Structures & Algorithms implementations in C++, moving from programming fundamentals to advanced concepts — culminating in two full applied systems (a custom Git clone and a multi-module emergency dispatch simulator) that combine multiple structures into working software.

## What's in here

### Core Data Structures
- **Arrays** (`MyArray.h`) — custom dynamic/multi-dimensional array built from scratch, no `std::vector`
- **Linked Lists** (`Linked List/`) — singly and doubly linked list implementations, plus linked-list-backed **Queue** and **Stack** variants (`Linked List and Queue/`, `Linked List and Stack/`)
- **Trees** (`Trees/`) — binary tree with level-order insertion (via a custom linked queue), height/degree calculation, node search, and deletion; `General Tree/` extends this to n-ary trees
- **Graphs** (`Graphs/`) — weighted, directed graph using a linked-list-of-nodes-with-edges representation (custom `Node`/`Edge` classes, not adjacency matrices); `Graphs with Linked Adjacency/` is an alternate adjacency-list implementation
- **Sorting** (`Sorting/sorting.cpp`) — a set of classic sorting algorithms implemented and compared
- **Patterns** (`Pattern/`) — console pattern-printing exercises (loops/nested-loop practice)

### Applied Systems

**Git Clone** (`Git Clone/`) — a miniature version control system built from the ground up:
- SHA-256 file hashing (via `picosha2.h`) to detect changes
- Blob storage for file contents (`.minigit/blobs/`)
- Commit chaining — each commit links to its parent, forming a real commit history
- Directory scanning (tree traversal) to detect tracked/untracked/modified files
- Demonstrates: hashing, linked lists, tree traversal, and a real append-only commit graph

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

This is the strongest single piece in the repo for showing DSA applied to a real problem: it uses a custom array, a queue, a stack, and a weighted graph with Dijkstra all in one coherent system, rather than as isolated exercises.

## Why this structure

The repo is organized as a learning progression — each top-level folder is a self-contained topic you can build and run independently — before the two "capstone" folders (`Git Clone/` and `Project/`) show those same structures composed together into real applications.

## Building

Each topic folder has its own `main.cpp` and can be compiled independently, e.g.:
```bash
g++ -std=c++17 "Linked List/main.cpp" "Linked List/ll.cpp" -o ll_demo
```
`Project/` and `Git Clone/` each include a `Makefile` for their multi-file builds:
bash
cd Project && make
cd "Git Clone" && make
