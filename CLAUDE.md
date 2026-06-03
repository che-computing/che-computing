# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Course materials repository for CHEG 667-013 (chemical engineering computing). Contains lecture materials, examples, and student workspace.

## Course Module Structure

- `Introduction/` - Course introduction materials
  - `lecture_1/` - Python, Jupyter, NumPy intro
  - `lecture_2/` - Lorenz system, continued intro
  - `lecture_3/` - Plotting (matplotlib) and pandas intro
- `Python_Basics/` - Python fundamentals
- `CLI/` - Command-line interface usage
- `Tidy_Data/` - Data organization and cleaning (pandas)
  - `data_lecture_1/` - Pokemon dataset, pandas exercises, CSV data
- `Visualization/` - Data visualization (matplotlib, etc.)
- `Scientific_Computing_Stack/` - NumPy, SciPy, and numerical methods
- `Projects/` - Course projects
- `students/` - Student work directory (not modified by instructors)

## Git Workflow

- **Main branch**: `main` — active development and student access. Instructors commit here directly or via short-lived feature branches.
- **Archived**: `initial-build-out` — early scaffolding branch, frozen ~4 months ago. All useful content was migrated to `main`; do not commit to it.
- **Remote**: https://github.com/che-computing/che-computing.git
- Students use a pull-only workflow (see `git_instructions.md`).
