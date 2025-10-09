PacmanAI

AI agents for a Pac-Man–style environment, implemented in Java. The project explores classic search strategies and game-playing heuristics to navigate mazes, eat pellets efficiently, and avoid ghosts.

✨ Features
• Search-based agents: pathfinding over the pellet graph (e.g., greedy/shortest-path variants).
• Pellet efficiency: logic consistent with a “thrifty pellet eater” strategy (minimize wasted moves).
• Extensible design: clean separation of agents, game state, and graph utilities for rapid experiments.
• Course framework integration: packages under edu.bu.pas.pacman.* (drop in your class harness).

🧭 Project Structure

pacmanAI/
├── data/         # Sample maps, maze assets, and input data
├── doc/          # Notes/specs/diagrams for the project
├── lib/          # Framework or helper jars/classes
├── src/          # Java source (agents, graphs, utils, game integration)
└── pacman.srcs   # IDE/project metadata


🚀 Getting Started

Prerequisites

Java 17+ (recommended)

An IDE like IntelliJ IDEA or VS Code (Java extension)

Clone the repo

git clone https://github.com/yashkedia2026/pacmanAI.git
cd pacmanAI


Open & Run

Open the folder in your IDE.

Set the project SDK to Java 17 or higher.

Build the project.

Run the main class (for example GameLauncher, Main, or your course-provided harness).

🧠 Implemented Components
• Agents – SearchAgent base with pluggable strategies and a “thrifty pellet eater.”
• Graph utilities – Pellet graph abstraction (vertices, edges, distance metrics).
• Game integration – Hooks for reading game state (Pacman, ghosts, pellets) and returning actions.

🧪 How to Experiment
• Swap strategies – Implement BFS, DFS, Uniform Cost, or A* agents.
• Tune heuristics – Adjust distance metrics or pellet prioritization.
• Custom maps – Add new layouts to the data/ folder.

📁 Data & Assets
• Place maze/layout files in data/.
• Keep any third-party libraries in lib/ with licenses if required.

🧩 Coding Style
• Use Java 17 features if compatible with your course runner.
• Prefer modular, testable code.

🤝 Contributing

Create a feature branch:

git checkout -b feat/my-experiment


Commit your changes:

git commit -m "Add A* agent with Manhattan heuristic"


Push and open a PR:

git push origin feat/my-experiment

