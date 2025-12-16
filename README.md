# Object Oriented Programming Lab (Semester 3)

![Learning Project](https://img.shields.io/badge/learning-project-blue)

Hands-on C++ lab exercises for a semester-long Object Oriented Programming course. The repository is organized by assignments, experiments, and exercises to practice core OOP constructs, basic data structures, and I/O handling.

## What's Inside
- Assignments: Structured problem sets (Assignment 1, Assignment 2)
- Experiments: Smaller focused tasks grouped by experiment number
- Exercises: Practice problems (exercise1, exercise2)
- Project: Space for a larger consolidation task
- License: BSD 3-Clause

## Repository Layout
- Assignment 1/ and Assignment 2/: Semester problem sets
- Experiment */: Short, focused practice files
- exercise*/: Additional practice problems
- Project/: Space for a larger build or capstone
- Docs: README, LICENSE, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY

## How to Use
1) Install a C++17-compatible compiler (e.g., g++ from MinGW or Clang/LLVM).
2) Pick a source file under the desired folder and compile it, for example:
	- `g++ -std=c++17 -Wall -Wextra -pedantic Assignment 1/expt1.cpp -o expt1`
	- `./expt1`
3) Tweak inputs in `main()` or add functions to explore concepts like classes, inheritance, polymorphism, and file handling.

## Contributing
- Fork or branch, make focused changes, and keep commits clear.
- Prefer small, single-purpose pull requests.
- Run a quick compile of the files you touch and fix warnings where possible.
- See CONTRIBUTING.md for details.

## Code of Conduct
This is a welcoming learning space. Please review CODE_OF_CONDUCT.md before contributing.

## Learning Goals
- Practice core OOP: classes, constructors, operator overloading, inheritance, and polymorphism.
- Strengthen fundamentals: arrays, strings, simple data structures, and file I/O.
- Build comfort with the compile-run-debug loop and warning-free builds.

## Repository Tips
- Each folder is independent; compile only the file you need.
- Keep outputs and temporary binaries out of version control.
- Prefer descriptive comments where logic is non-obvious; avoid cluttering simple code.
- Use warnings-as-errors for stricter practice: add `-Werror` while iterating locally.
- Open an issue using the provided templates if you spot mistakes or unclear instructions.
