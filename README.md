# Problem Solving Journey

My JavaScript problem-solving practice — solutions, explanations and Jest tests, organised by platform and problem number.

[![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Jest](https://img.shields.io/badge/Tested%20with-Jest-C21325?style=flat-square&logo=jest&logoColor=white)](https://jestjs.io)
[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](./.github/workflows/ci.yml)

## Overview

This repository tracks my data-structures and algorithms practice in JavaScript. Every problem lives in its own numbered folder containing:

- `solution.js` — the implementation as an ES module
- `solution.test.js` — Jest unit tests covering the solution
- `README.md` — problem statement, explanation, complexity analysis and tags

A GitHub Actions workflow runs the test suite on every push and pull request to `main`.

## Problem Sets

| Platform       | Status         | Problems                                                                 |
| -------------- | -------------- | ------------------------------------------------------------------------ |
| **Codeforces** | 18 solved      | [Browse Codeforces solutions](./codeforces/README.md)                    |
| **LeetCode**   | In progress    | [LeetCode tracker](./leetcode/README.md) — solutions will be added soon  |

### Codeforces

Solved problems (with full explanations and tests):

`001` Watermelon · `002` Way Too Long Words · `003` Theatre Square · `004` Only One Digit · `005` Next Round · `006` Domino Piling · `007` Football · `008` Team · `009` Tram · `010` Helpful Maths · `011` Petya and Strings · `012` Beautiful Matrix · `013` Word Capitalization · `014` Elephant · `015` Wrong Subtraction · `016` B++ · `017` Boy or Girl · `019` Fashionable Array

See the [Codeforces index](./codeforces/README.md) for links to each problem, topic and solution.

## Repository Structure

```text
problem-solving-journey/
├── .github/workflows/ci.yml     # Runs the Jest suite on push / pull request
├── codeforces/                  # Codeforces problems (001 … 019)
│   ├── README.md                # Index table of solved problems
│   └── 001-watermelon/
│       ├── README.md            # Problem, approach and complexity
│       ├── solution.js
│       └── solution.test.js
├── leetcode/                    # LeetCode tracker (solutions in progress)
│   └── README.md
├── package.json                 # Jest test scripts
└── README.md
```

## Run Locally

### Prerequisites

- Node.js 18 or newer

### 1. Clone the repository

```bash
git clone https://github.com/frksarkar/problem-solving-journey.git
cd problem-solving-journey
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the tests

```bash
npm test              # run the full Jest suite once
npm run test:watch    # re-run tests on file changes
```

## Adding a New Problem

Create a folder inside the matching platform directory using this layout:

```text
platform/problem-number-problem-name/
├── solution.js
├── solution.test.js
└── README.md
```

Then:

1. Add a row for the problem to the platform index table (for example `codeforces/README.md`).
2. Write clean, well-commented code exported as the default function.
3. Add Jest tests covering normal cases, edge cases and examples.
4. Update the problem README with the approach, complexity and tags.

Pull requests are welcome — please keep each problem self-contained and make sure `npm test` passes before opening one.

## Author

**Omar Faruk Sarkar** — Full-Stack Engineer

- GitHub: [@frksarkar](https://github.com/frksarkar)
- Portfolio: [frksarkar.com](https://www.frksarkar.com)
- LinkedIn: [frk-sarkar](https://www.linkedin.com/in/frk-sarkar/)
- Email: [frksarkar1@gmail.com](mailto:frksarkar1@gmail.com)
