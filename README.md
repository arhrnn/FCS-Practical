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

| Sr. No. | Practical Title | Key Topics / Tools | File |
| :---: | :--- | :--- | :--- |
| **1** | Installation, Configuration and Customization of Linux on VirtualBox | Oracle VM VirtualBox, Ubuntu LTS | [`Practical_1.txt`](./Practical_1/Practical_1.txt) |
| **2** | Introduction to GCC Compiler, Compilation, Execution, Time Stamping and Makefile | `gcc`, `stat`, `touch`, `make`, `Makefile` | [`Practical_2.txt`](./Practical_2/Practical_2.txt) |
| **3** | Basic Commands of Linux OS | `ls`, `cd`, `cp`, `mv`, `rm`, `cat`, `less`, `whereis`, `whatis` | [`Practical_3.txt`](./Practical_3/Practical_3.txt) |
| **4** | Directory-Oriented Commands in Linux | `cd`, `pwd`, `mkdir`, `rmdir` | [`Practical_4.txt`](./Practical_4/Practical_4.txt) |
| **5** | Basic System and User Status Commands in Linux | `whoami`, `id`, `who`, `sudo`, `uname`, `uptime`, `free`, `man` | [`Practical_5.txt`](./Practical_5/Practical_5.txt) |
| **6** | Process Creation and Management using System Calls | `fork()`, `exec()`, `wait()` in C | [`Practical_6.txt`](./Practical_6/Practical_6.txt) |
| **7** | Linux Memory Management Commands and Allocation System Calls | `free`, `vmstat`, `pmap`, `malloc()`, `sbrk()`, `mmap()` | [`Practical_7.txt`](./Practical_7/Practical_7.txt) |
| **8** | Basic Concepts of Version Control and Fundamental Git Operations | `git init`, `add`, `commit`, `diff`, `log` | [`Practical_8.txt`](./Practical_8/Practical_8.txt) |
| **9** | Basic Linux Command-Line Operations for File Management and Command Help | `head`, `tail`, `man`, `whatis`, `--help` | [`Practical_9.txt`](./Practical_9/Practical_9.txt) |
| **10** | Creating and Managing a GitHub Repository and Synchronizing Repositories | `git remote`, `push`, `clone`, `fetch`, `pull` | [`Practical_10.txt`](./Practical_10/Practical_10.txt) |
| **11** | Cloud Computing Service Models (IaaS, PaaS, and SaaS) | Google Compute Engine, App Engine, Google Docs | [`Practical_11.txt`](./Practical_11/Practical_11.txt) |
| **12** | Creating and Configuring a Cloud-Based Virtual Machine | GCP VM Instance, SSH, Linux CLI | [`Practical_12.txt`](./Practical_12/Practical_12.txt) |
| **13** | Understanding Virtualization using VirtualBox | Hypervisor, Guest OS setup | [`Practical_13.txt`](./Practical_13/Practical_13.txt) |
| **14** | Analyzing Computer System Performance using Linux Monitoring Commands | `top`, `htop`, `vmstat`, `iostat`, `free` | [`Practical_14.txt`](./Practical_14/Practical_14.txt) |

## Repository Contents

```text
.
├── FCS_Practical_2610990759.pdf   # Overall practical file (PDF)
├── Practical_1/
│   └── Practical_1.txt
├── Practical_2/
│   └── Practical_2.txt
├── Practical_3/
│   └── Practical_3.txt
├── Practical_4/
│   └── Practical_4.txt
├── Practical_5/
│   └── Practical_5.txt
├── Practical_6/
│   └── Practical_6.txt
├── Practical_7/
│   └── Practical_7.txt
├── Practical_8/
│   └── Practical_8.txt
├── Practical_9/
│   └── Practical_9.txt
├── Practical_10/
│   └── Practical_10.txt
├── Practical_11/
│   └── Practical_11.txt
├── Practical_12/
│   └── Practical_12.txt
├── Practical_13/
│   └── Practical_13.txt
├── Practical_14/
│   └── Practical_14.txt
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
