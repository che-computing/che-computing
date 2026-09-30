# che-computing

Course materials for CHEG 667-013: Chemical Engineering Computing.

## Overview

This repository contains examples and starting points for student work in computational chemical engineering. The course covers:

- **Command line interface**: navigating the file system, file manipulation, pipes and redirects, shell scripting
- **Python scientific computing stack**: NumPy, SciPy, Matplotlib, PIL
- **Data management**: pandas and techniques for heterogeneous and large datasets
- **Numerical methods**: nonlinear algebraic equations, differential equation systems, numerical integration
- **Large language models**: training a GPT from scratch, running local models, retrieval-augmented generation, neural networks
- **Interactive computing**: Jupyter notebooks for visualization and exploration
- **Computational packages**: g-PROMS, ANSYS CFD, M-Star, Aspen Plus, and more

Students will complete a final project creating an interactive visualization of a chemical engineering phenomenon from existing literature.

## Prerequisites

Familiarity with Python basics: variable types, loops, and functions. Some Python fundamentals will be reviewed in the course.

## How to Use This Repository

1. **Clone the repository** (one time):
   ```bash
   git clone https://github.com/che-computing/che-computing.git
   ```

2. **Check for updates** and pull if available:
   ```bash
   git fetch
   git status
   git pull   # if updates are available
   ```

3. **Do your work** in the `students/` directory — instructor updates will never modify this folder

4. **Save your work locally** with commits:
   ```bash
   git add .
   git commit -m "description of work"
   ```

This is a pull-only workflow. See [git_instructions.md](git_instructions.md) for detailed guidance.

## AI Policy

We encourage the use of LLMs (ChatGPT, Claude, GitHub Copilot, etc.) as coding tools in this course. See [ai_policy.md](ai_policy.md) for guidelines and resources.

## Repository Structure

| Folder | Contents |
|--------|----------|
| `Computing_Setup/` | Getting your machine ready: know your hardware, git basics, editors |
| `Introduction/` | Python, Jupyter, NumPy, plotting, and pandas intro (lectures 1-3) |
| `Python_Basics/` | Python fundamentals review |
| `CLI/` | Command line interface lecture slides |
| `CLI_Walkthrough/` | Hands-on command line walkthrough: navigation, files, pipes, processes, scripting |
| `Tidy_Data/` | Data organization with pandas |
| `Visualization/` | Matplotlib and data visualization |
| `Scientific_Computing_Stack/` | NumPy, SciPy, and numerical methods |
| `Computer_Vision/` | Image capture and processing with OpenCV |
| `LLMs/` | Large language models: nanoGPT, Ollama, RAG, neural networks |
| `Coding_with_AI/` | Working effectively with AI coding assistants |
| `Projects/` | Project templates and examples |
| `students/` | Student work directory |
