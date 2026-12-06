# Fundamentals of Computer Science (26CSE0107) — Practical File

This repository contains the lab practical file and coursework for **Fundamentals of Computer Science (26CSE0107)**, submitted in partial fulfillment of the **Bachelor of Engineering in Computer Science & Engineering** at **Chitkara University, Punjab**.

## Student & Course Details

| Field | Details |
| :--- | :--- |
| **Student Name** | Arhan Mondal |
| **Roll Number** | 2610990759 |
| **Course** | Fundamentals of Computer Science (`26CSE0107`) |
| **Program** | B.E. Computer Science & Engineering |
| **Semester / Batch** | 1st Semester, 2026 |
| **Institution** | Chitkara University, Punjab |

## Index of Practicals

| Sr. No. | Practical Title | Key Topics / Tools |
| :---: | :--- | :--- |
| **1** | Installation, Configuration and Customization of Linux on VirtualBox | Oracle VM VirtualBox, Ubuntu LTS |
| **2** | Introduction to GCC Compiler, Compilation, Execution, Time Stamping and Makefile | `gcc`, `stat`, `touch`, `make`, `Makefile` |
| **3** | Basic Commands of Linux OS | `ls`, `cd`, `cp`, `mv`, `rm`, `cat`, `less`, `whereis`, `whatis` |
| **4** | Directory-Oriented Commands in Linux | `cd`, `pwd`, `mkdir`, `rmdir` |
| **5** | Basic System and User Status Commands in Linux | `whoami`, `id`, `who`, `sudo`, `uname`, `uptime`, `free`, `man` |
| **6** | Process Creation and Management using System Calls | `fork()`, `exec()`, `wait()` in C |
| **7** | Linux Memory Management Commands and Allocation System Calls | `free`, `vmstat`, `pmap`, `malloc()`, `sbrk()`, `mmap()` |
| **8** | Basic Concepts of Version Control and Fundamental Git Operations | `git init`, `add`, `commit`, `diff`, `log` |
| **9** | Basic Linux Command-Line Operations for File Management and Command Help | `head`, `tail`, `man`, `whatis`, `--help` |
| **10** | Creating and Managing a GitHub Repository and Synchronizing Repositories | `git remote`, `push`, `clone`, `fetch`, `pull` |
| **11** | Cloud Computing Service Models (IaaS, PaaS, and SaaS) | Google Compute Engine, App Engine, Google Docs |
| **12** | Creating and Configuring a Cloud-Based Virtual Machine | GCP VM Instance, SSH, Linux CLI |
| **13** | Understanding Virtualization using VirtualBox | Hypervisor, Guest OS setup |
| **14** | Analyzing Computer System Performance using Linux Monitoring Commands | `top`, `htop`, `vmstat`, `iostat`, `free` |

## Repository Contents

```text
.
├── Fundamentals_of_Computer_Science_Practical_File_Formatted-v2.docx   # Final formatted practical file
├── programs/                                                           # (Optional) C source files & Makefiles
│   ├── hello.c
│   ├── calc/
│   ├── fork_demo.c
│   ├── exec_demo.c
│   ├── wait_demo.c
│   └── sbrk_demo.c
└── README.md
```

## Tools & Environment Used

* **Operating System:** Ubuntu Linux (64-bit)
* **Virtualization:** Oracle VM VirtualBox
* **Compiler & Build Tools:** GCC, GNU Make (`build-essential`)
* **Version Control:** Git & GitHub
* **Cloud Platform:** Google Cloud Platform (Compute Engine & App Engine)

## How to Run the C Programs (Optional)

If you include the C source files from Programs 2, 6, and 7 in this repository, they can be compiled and executed on Linux using:

```bash
gcc -Wall <filename>.c -o <output_name>
./<output_name>
```

For the multi-file calculator project (Program 2):

```bash
make
./test.exe
make clean
```