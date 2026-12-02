# Analysis-of-Algorithms-Project

An experimental benchmarking and algorithm analysis project comparing four routing optimization strategies—**Brute Force**, **Dynamic Programming (Held-Karp)**, **Greedy (Nearest Neighbor)**, and **2-Opt Local Search**—across scaled delivery datasets (`10` to `10,000` stops), paired with an interactive web presentation hosted on GitHub Pages.

**Live Site:** [https://a-bally.github.io/Analysis-of-Algorithms-Project/](https://a-bally.github.io/Analysis-of-Algorithms-Project/)

---

## Project Overview

Finding an optimal delivery route across multiple stops is an NP-hard optimization problem (a variant of the Traveling Salesperson Problem). While exact algorithms guarantee the shortest path, their runtime grows exponentially or factorially as the number of stops increases.

This project evaluates the trade-off between **solution optimality** and **computational scalability** by:
1. Implementing exact and heuristic routing algorithms in Java (`AAProject/`).
2. Benchmarking execution time, memory overhead, and route distance across structured subsets of `amazon_delivery.csv` ranging from `10` to `10,000` stops.
3. Presenting the theoretical complexity analysis, experimental results, and an interactive route simulator on the web.

---

## Algorithms Evaluated

| Algorithm | Category | Time Complexity | Space Complexity | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Brute Force** | Exact | O(n!) | O(n) | Tiny datasets (n \le 10) to verify true optimal baselines |
| **Dynamic Programming** | Exact | O(n^2 \cdot 2^n) | O(n \cdot 2^n) | Small datasets (n \le 20) where exact solutions are still feasible |
| **Greedy (Nearest Neighbor)** | Constructive Heuristic | O(n^2) | O(n) | Fast initial route generation on large datasets |
| **2-Opt** | Local Search Heuristic | O(n^2) per pass | O(n) | Refining initial routes to eliminate path crossings at scale |

---

## Repository Structure

```text
Analysis-of-Algorithms-Project/
├── AAProject/              # Java source code, algorithm implementations, and benchmark runner
├── assets/                 # Images, diagrams, charts, and static media for the web report
├── index.html              # Home page and executive project summary
├── problem.html            # Problem statement and real-world routing constraints
├── solution.html           # Proposed algorithmic workflow and hybrid methodology
├── algorithms.html         # Pseudocode and step-by-step walkthroughs of each algorithm
├── complexity.html         # Asymptotic time and space complexity proofs
├── dataset.html            # Breakdown of amazon_delivery.csv and tier generation (10–10,000 stops)
├── results.html            # Experimental runtime and route distance comparison tables
├── simulator.html          # Interactive browser-based route visualization and algorithm simulator
├── visualizations.html     # Performance graphs and scalability charts
├── technologies.html       # Languages, IDEs, libraries, and deployment tools used
├── team.html               # Team members, roles, and individual contributions
├── resources.html          # Academic references, dataset sources, and documentation
├── styles.css              # Global stylesheet for the multi-page web application
└── README.md               # Project documentation
Getting Started
1. Running the Java Benchmarks
Clone the repository to your local machine:

Bash
git clone [https://github.com/a-bally/Analysis-of-Algorithms-Project.git](https://github.com/a-bally/Analysis-of-Algorithms-Project.git)
cd Analysis-of-Algorithms-Project
Open the project in Eclipse (using the included .project metadata) or your preferred Java IDE, or compile from the terminal:

Bash
javac -d bin AAProject/src/*.java
java -cp bin Main
Select the target dataset tier (10 up to 10,000 stops) to run timing and path-cost benchmarks. (Note: Exact algorithms are capped at smaller stop counts to prevent memory exhaustion and excessive runtimes.)

2. Viewing the Web Showcase Locally
Open index.html directly in any modern web browser, or run a lightweight local server:

Bash
python -m http.server 8000
Then visit http://localhost:8000 in your browser.

Technologies Used
Core Algorithms & Benchmarking: Java

Frontend & Interactive Simulator: HTML5, CSS3, JavaScript

Hosting & Version Control: Git, GitHub, GitHub Pages

Team
Andreanna Bally — Group Leader, Main & Graph

Corine Etienne — 2-Opt

Maria Guzman — Dynamic Programming

Santi Espinosa — Greedy

Stephanie Georges — Brute Force

(See team.html for detailed project responsibilities.)
