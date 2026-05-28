# Computing Setup

A short, hands-on guide to getting your machine ready for scientific computing work. Inspect your hardware and operating system, install git, and learn enough to clone and pull from public repositories — the essentials before starting any computing course or project.

## Sections

| # | Topic | Description |
|---|-------|-------------|
| [01](01-know-your-machine/) | **Know your machine** | Identify your OS, CPU, RAM, storage, and GPU. Learn the commands to query each on macOS, Linux, and Windows, and understand how the WSL virtual machine differs from the physical hardware. |
| [02](02-git-basics/) | **Git basics** | Install git, configure your identity, clone a public repository, and pull updates. Pull-focused — authentication and pushing come later. |

This guide is designed for students starting a computing course, but should be useful for anyone setting up a new machine or getting acquainted with one they already own. A follow-on module on git collaboration (authentication, branching, merging, pushing) is planned.

## Prerequisites

- A terminal — Terminal or iTerm on macOS, any terminal emulator on Linux, or PowerShell on Windows
- No prior command line or git experience required

**Windows users — no extra setup to start.** You can work through most of module 01 using PowerShell alone. You will want the Windows Subsystem for Linux (WSL) before tackling module 02 (git) and the optional WSL section at the end of module 01. See [WSL.md](WSL.md) when you get there.

## Getting started

You can read each module right here on the web — no setup is needed to begin. Once you have completed module 02 (git), you can optionally clone the repository for offline access:

```bash
git clone https://lem.che.udel.edu/git/furst/computing-setup.git
cd computing-setup
```

Each section has its own `README.md` with a walkthrough and exercises.

## Next steps

Once you are comfortable with your machine and can pull updates with git, learn to *use* the command line:

- [**cli-walkthrough**](https://lem.che.udel.edu/git/furst/cli-walkthrough) — a hands-on tour of the Unix command line: navigation, file manipulation, searching, processes, scripting, and remote access. The natural sequel to this guide.

## License

MIT

## Author

Eric M. Furst, University of Delaware
