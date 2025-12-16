# Contributing Guidelines

Thanks for helping improve this learning repository. Please keep changes focused and easy to review.

## Getting Started
- Use a C++17 toolchain (g++ or Clang) and run a compile for the files you modify.
- Keep generated binaries and editor temp files out of version control.

## Making Changes
- Prefer small, single-purpose pull requests.
- Write clear commit messages: what changed and why.
- Add brief comments only when logic is non-obvious; avoid clutter.
- If you rename or move files, update references in documentation.

## Code Quality
- Compile with warnings enabled: `g++ -std=c++17 -Wall -Wextra -pedantic your_file.cpp -o your_file`.
- Fix warnings in touched files when practical.
- Keep formatting consistent with the surrounding code.

## Reporting Issues
- Describe the task or bug clearly.
- Include the file path(s) and minimal steps to reproduce.
- Mention compiler, platform, and any error output.

## Behavior Expectations
- Be respectful and constructive. See CODE_OF_CONDUCT.md.
