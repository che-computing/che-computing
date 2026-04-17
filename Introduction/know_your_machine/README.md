# Know Your Machine

**CHEG 667-013 -- Chemical Engineering with Computers**  
Department of Chemical and Biomolecular Engineering, University of Delaware

---

## Key idea

Understand the basic hardware and software of the computer you are working on.

## Key goals

- Identify your operating system, CPU, RAM, storage, and GPU
- Understand what these components do and why they matter for computing tasks
- Learn commands to query your system on macOS, Linux, and Windows (WSL)

---

As engineers, we should know our tools. You would not run a reactor without knowing its volume, pressure rating, and materials of construction. The same principle applies to computing: before we write code, train models, or analyze data, we should understand the machine we are working on.

This module is a hands-on survey. Run the commands below on your own machine and record what you find. By the end, you should be able to answer: *What is my computer, and what can it do?*


## 1. Operating system

Your operating system (OS) manages the hardware and provides the environment where all your programs run. The three major OS families are:

- **macOS** -- Apple's OS, based on Unix (Darwin kernel). Runs on Intel and Apple Silicon (M1/M2/M3/M4) hardware. Closely related to iOS, watchOS, and other Apple systems. (These are all, in fact, computers!)
- **Linux** -- Open-source Unix-like OS. Many distributions exist (Ubuntu, Fedora, etc.). Common on servers, clusters, and in WSL.
- **Windows** -- Microsoft's OS. For this course, we use the Windows Subsystem for Linux (WSL) to access a Unix environment.

### Find your OS version

**macOS:**
In the terminal, use the command
```bash
sw_vers
```

**macOS (GUI):** Apple menu > About This Mac. Shows the macOS version, chip (e.g., Apple M3), and memory.

**Linux / WSL:**
```bash
cat /etc/os-release
uname -a
```

**Windows (GUI):** Settings > System > About. Shows the edition (Home, Pro), version, and processor.

**Windows (PowerShell):**
```powershell
Get-ComputerInfo | Select-Object OsName, OsVersion, OsArchitecture
```

The `uname -a` command (in a terminal) shows the kernel version and architecture. You will see something like `x86_64` (Intel/AMD) or `aarch64`/`arm64` (ARM, including Apple Silicon).

> **Exercise 1:** Run the commands above. What OS and version are you running? What architecture?


## 2. CPU (processor)

The CPU (Central Processing Unit) executes your code. Key properties:

- **Architecture**: `x86_64` (Intel/AMD) or `arm64` (Apple Silicon, some Windows laptops). This affects which software binaries you can run.
- **Cores**: Modern CPUs have multiple cores that can work in parallel. More cores help with parallel tasks (compiling, running simulations, some ML training).
- **Clock speed**: Measured in GHz. Higher is faster for single-threaded tasks, but clock speed alone does not tell the whole story.

### Find your CPU

**macOS:**
```bash
sysctl -n machdep.cpu.brand_string
sysctl -n hw.ncpu
```

The first command shows the CPU model. The second shows the total number of cores (including efficiency and performance cores on Apple Silicon).

**macOS (GUI):** Apple menu > About This Mac shows the chip (e.g., "Apple M3 Pro"). For core count, open Activity Monitor > CPU tab or run the command above.

**Linux / WSL:**
```bash
lscpu
```

This shows the CPU model, architecture, number of cores, and clock speed.

**Windows (GUI):** Settings > System > About shows the processor name. For more detail, open Task Manager (Ctrl+Shift+Esc) > Performance > CPU. This shows cores, logical processors, and clock speed.

**Windows (PowerShell):**
```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed
```

### Why it matters

When you ran nanoGPT training with `--device=cpu`, every matrix multiplication ran on the CPU. A CPU with more cores and higher clock speed will train faster, but even a fast CPU is orders of magnitude slower than a GPU for this kind of work. That is why we also look at GPUs below.

> **Exercise 2:** What CPU does your machine have? How many cores? What architecture?


## 3. RAM (memory)

RAM (Random Access Memory) is your computer's short-term working space. When you open a program, load a dataset, or run a model, the data lives in RAM. Key things to know:

- RAM is **volatile**: it is erased when you shut down.
- RAM is **fast**: much faster than reading from disk.
- RAM is **limited**: if you run out, the OS will start using disk as overflow ("swap"), which is extremely slow.

### Find your RAM

**macOS:**
```bash
sysctl -n hw.memsize | awk '{printf "%.0f GB\n", $1/1024/1024/1024}'
```

**macOS (GUI):** Apple menu > About This Mac shows memory (e.g., "18 GB"). For current usage, open Activity Monitor > Memory tab.

**Linux / WSL:**
```bash
free -h
```

This shows total, used, and available memory. The `-h` flag makes the output human-readable (GB instead of bytes).

**Windows (GUI):** Settings > System > About shows "Installed RAM". For current usage, open Task Manager (Ctrl+Shift+Esc) > Performance > Memory.

**Windows (PowerShell):**
```powershell
[math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB, 1)
```

### Why it matters

When you run `ollama` with a 4.7 GB model like `llama3`, those 4.7 GB of model weights are loaded into RAM (or VRAM if using a GPU). If your machine has 8 GB of RAM total, that does not leave much room for the OS, your editor, a browser, and the model. Students with 8 GB machines may need to use smaller models (like `gemma3:1b` at 815 MB).

> **Exercise 3:** How much RAM does your machine have? Run `free -h` (Linux/WSL) or check Activity Monitor (macOS). How much is currently in use?


## 4. Storage (disk)

Storage is where your files, programs, and OS live permanently. Unlike RAM, it persists when you shut down. The two main types:

- **SSD (Solid State Drive)**: Fast, no moving parts. Standard on modern laptops.
- **HDD (Hard Disk Drive)**: Slower, mechanical. Sometimes used for bulk storage.

### Find your storage

**macOS:**
```bash
df -h /
```

**macOS (GUI):** Apple menu > About This Mac > More Info > Storage. Shows total capacity, used space, and a breakdown by category.

**Linux / WSL:**
```bash
df -h /
```

**Windows (GUI):** Settings > System > Storage. Shows total capacity and usage per drive. You can also open File Explorer, right-click the C: drive, and select Properties.

**Windows (PowerShell):**
```powershell
Get-Volume | Where-Object DriveLetter -eq 'C' | Select-Object DriveLetter, @{N='Size(GB)';E={[math]::Round($_.Size/1GB)}}, @{N='Free(GB)';E={[math]::Round($_.SizeRemaining/1GB)}}
```

The output shows total size, used space, and available space for your main disk.

### Why it matters

The nanoGPT repository, Ollama models, Python environments, and datasets all take disk space. A quick accounting for this course:

| Item | Approximate size |
|------|-----------------|
| nanoGPT repo | ~50 MB |
| Ollama models (all from section 02) | ~17 GB |
| Python venv with PyTorch | ~3 GB |
| Course repository | ~100 MB |

If you are low on storage, be selective about which Ollama models you download, and use `ollama rm model_name` to remove ones you no longer need.

> **Exercise 4:** How much total storage does your machine have? How much is free? Is it an SSD or HDD? (On macOS, check Apple menu > About This Mac > More Info. On Linux, `lsblk` shows disk devices.)


## 5. GPU (graphics processor)

A GPU (Graphics Processing Unit) was originally designed for rendering graphics, but its architecture (thousands of small cores optimized for parallel math) makes it excellent for machine learning. There are three common situations:

- **NVIDIA GPU (discrete)**: Found in gaming laptops and workstations. Supports CUDA, which PyTorch uses for fast training. This is the best case for ML work.
- **Apple Silicon GPU (integrated)**: The M1/M2/M3/M4 chips include a GPU that PyTorch can use via MPS (Metal Performance Shaders). Faster than CPU, slower than a dedicated NVIDIA GPU.
- **Intel/AMD integrated GPU**: Built into the CPU. Not usable by PyTorch. Use `--device=cpu`.

### Find your GPU

**macOS (Apple Silicon):**
```bash
system_profiler SPDisplaysDataType
```

If you see "Apple M1" (or M2, M3, M4), you have an integrated GPU that supports MPS.

**macOS (GUI):** Apple menu > About This Mac shows the chip. Apple Silicon chips (M1/M2/M3/M4) all include a GPU.

**Linux / WSL (NVIDIA):**
```bash
nvidia-smi
```

If this command works, you have an NVIDIA GPU and the drivers are installed. It shows the GPU model, driver version, and memory. If the command is not found, you either do not have an NVIDIA GPU or the drivers are not installed.

**Windows (GUI):** Task Manager (Ctrl+Shift+Esc) > Performance > GPU. This shows the GPU name (e.g., "NVIDIA GeForce RTX 4060" or "Intel UHD Graphics"), memory, and utilization. Many laptops have two GPUs: an integrated one (Intel/AMD) for everyday use and a discrete one (NVIDIA) for heavy work.

**Windows (PowerShell):**
```powershell
Get-CimInstance Win32_VideoController | Select-Object Name, AdapterRAM, DriverVersion
```

**No GPU or unsure:**

```bash
python -c "import torch; print('CUDA:', torch.cuda.is_available()); print('MPS:', torch.backends.mps.is_available())"
```

This tells you what PyTorch can use on your machine.

### Why it matters

Training nanoGPT on CPU takes minutes for our small Shakespeare model. On a GPU, the same task takes seconds. The difference grows dramatically with model size. This is why large language models are trained on clusters of thousands of GPUs.

For this most of this course, CPU is fine for all exercises. GPU acceleration is a bonus, not a requirement.

> **Exercise 5:** What GPU (if any) does your machine have? Can PyTorch use it? Run the Python check above.


## 6. Putting it all together

Fill in this table for your machine:

| Component | Your machine |
|-----------|-------------|
| Operating system | |
| OS version | |
| Architecture (x86_64 / arm64) | |
| CPU model | |
| CPU cores | |
| RAM (total) | |
| Storage (total / free) | |
| GPU | |
| PyTorch device (cpu / mps / cuda) | |

### One-line system summary

**macOS:**
```bash
echo "$(sw_vers -productName) $(sw_vers -productVersion), $(sysctl -n machdep.cpu.brand_string), $(sysctl -n hw.ncpu) cores, $(sysctl -n hw.memsize | awk '{printf "%.0f GB", $1/1024/1024/1024}') RAM"
```

**Linux / WSL:**
```bash
echo "$(uname -o) $(uname -r), $(lscpu | grep 'Model name' | sed 's/.*: *//' ), $(nproc) cores, $(free -h | awk '/Mem:/ {print $2}') RAM"
```

> **Exercise 6:** Fill in the table above. Compare with a classmate. How are your machines different? How might those differences affect your experience in this course?


## 7. Keeping a machine log

Engineers keep logs for lab equipment, process equipment, and instruments. Your computer deserves the same treatment. Create a document called `machine_log` in your personal files (not necessarily in the course repo) and start it with the spec table from section 6. It should be a simple format -- a text, rich text, or markdown file.

While you are at it, *give your machine a name* if you have not already. (On macOS: System Settings > General > About > Name. On Linux: `hostnamectl set-hostname yourname`. On Windows: Settings > System > About > Rename this PC.) A named machine is easier to reference in logs, SSH configs, and conversation, especially once you have more than one. Put the name at the top of your log.

After that, add a dated entry whenever you:

- **Install or upgrade the OS** or major software
- **Change system configuration** (environment variables, shell settings, drivers, WSL setup)
- **Encounter a problem and solve it** (the error, what you tried, what worked)
- **Upgrade hardware** (new RAM, new drive, etc.)

Keep entries short. Date, what changed, and the outcome. When something breaks months later, you will be glad you wrote down what you changed and when. This is especially valuable when troubleshooting: knowing what was different before the problem started is often the fastest path to a fix.

> **Exercise 7:** Start your machine log. Put the spec table at the top and add an entry for today.


## Additional resources

- [Crash Course Computer Science](https://www.youtube.com/playlist?list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo) -- episodes 1-10 cover hardware fundamentals (transistors, ALU, registers, RAM, CPU, instructions) at a reasonable pace
- J. Clark Scott, *But How Do It Know?* -- a short, readable book that builds a computer from logic gates up. Good for understanding what is actually happening inside the machine.
- `htop` -- an interactive process viewer for the terminal that shows CPU, memory, and process usage in real time. Install with `brew install htop` (macOS) or `sudo apt install htop` (Linux/WSL). Try running it!
