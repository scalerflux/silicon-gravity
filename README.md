

# 🚀 Full-Stack Silicon Architecture & eBPF Computational Storage

Welcome to my central repository for my journey into Full-Stack Silicon Design. I am an undergraduate student at IIT Madras (BS in Electronic Systems), and this repository tracks my progress from writing software emulators to building a physical PCIe-attached NVMe storage controller with a custom RISC-V eBPF JIT compiler.

## 🎯 The Ultimate Goal: The eBPF Computational Storage Thesis
My degree capstone project focuses on solving the "Data Gravity" bottleneck in modern data centers.
* **The Problem:** GPUs process data faster than standard SSDs can send it over the PCIe bus, causing massive latency.
* **The Solution:** Offloading compute directly to the storage drive using the NVMe TP4091 standard.
* **The Implementation:** I am building a custom RISC-V SoC on an FPGA that intercepts eBPF bytecode sent from a host Linux machine, JIT-compiles it to native RISC-V assembly, and filters data locally before sending it back over the bus.

---

## Architecture Overview
Host Linux Machine
  │
  │  eBPF bytecode (via NVMe TP4091)
  ▼
PCIe Bus
  │
  ▼
FPGA-based RISC-V SoC  ◄─── this repo
  ├── eBPF bytecode interceptor
  ├── RISC-V JIT compiler
  ├── Local storage controller
  └── Filtered result → back over PCIe

## 🗺️ The Roadmap & Index

This repository is structured chronologically to reflect my learning path.

### Phase 1: The Golden Model (Software Emulation)
*Status: [In Progress ⏳]*
Building a functional, cycle-accurate RISC-V emulator in Python to serve as the ground truth for hardware verification.
* 📁 `Phase_1_Software_Emulation/python_riscv_emulator`
* **Key Resources:**
  * [Low Level JavaScript: RISC-V CPU in TypeScript](https://youtube.com/playlist?list=PLP29wDx6QmW4sXTvFYgbHrLygqH8_oNEH)
  * [OpenSecurityTraining2: Arch1005 RISC-V Assembly](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Arch1005_IntroRISCV+2024_v1/about)

### Phase 2: The Hardware Forge (RTL & SystemVerilog)
*Status: [Upcoming 📅]*
Translating the Python model into physical logic gates using SystemVerilog. This phase aligns with my IITM Digital System Design course and targets the YSYX open-source tapeout.
* 📁 `Phase_2_RTL_Core_Design/systemverilog_core`
* **Key Resources:**
  * [IIT Madras: Digital System Design Lectures](https://youtu.com/TiAB8RZIdlk?si=DLLzNYkI-B9C4o9b)
  * [Marco's RISC-V Processor Design Course](https://www.youtube.com/playlist?list=PLB5Z-U4c9FXYbAibn4c6oD0I5Z_yYh8q9) (Note: Check for specific playlist link)
  * [NPTEL: Hardware Modeling using Verilog](https://nptel.ac.in/courses/106105165)
  * [YSYX (One Student One Chip) Pipeline](https://ysyx.oscc.cc/en/)

### Phase 3: Systems & SoC Integration
*Status: [Upcoming 📅]*
Connecting the bare-metal CPU to memory controllers and AXI buses to create a complete System-on-Chip.
* 📁 `Phase_3_SoC_Integration/rvfpga_projects`
* **Key Resources:**
  * [EdX: RVfpga (LinuxFoundationX)](https://www.edx.org/learn/computer-programming/the-linux-foundation-computer-architecture-with-an-industrial-risc-v-core)
  * [Ben Eater: Build a 6502 Computer](https://youtube.com/playlist?list=PLowKtXNTBypFbtuVMUVXNR0z1mu7dp7eH) (For address decoding intuition)
  * [Prof. Onur Mutlu: Advanced Computer Architecture](https://www.youtube.com/user/OnurMutluLectures) (Focus on Memory Wall/PIM)

### Phase 4: The Storage Prototype (Mini-Thesis)
*Status: [Upcoming 📅]*
Building a bare-metal FPGA controller that accepts read/write commands over a basic bus (UART/SPI) to prove data movement capability.
* 📁 `Phase_4_The_Storage_Prototype/fpga_uart_controller`

### Phase 5: The eBPF Computational Thesis
*Status: [Upcoming 📅]*
The final integration: Writing the host Linux driver to send eBPF, and the RISC-V JIT compiler to execute it.
* 📁 `Phase_5_The_Thesis/linux_nvme_driver`
* 📁 `Phase_5_The_Thesis/riscv_jit_compiler`
* **Key Resources:**
  * [Andreas Kling: Prototyping a JS JIT Compiler](https://youtube.com/playlist?list=PLMOpZvQB55bcTsXzRcBjHJJb52OGWwNjr) (For compiler mechanics)
  * [Asahi Lina Linux Kernel Streams](https://www.youtube.com/@AsahiLina) (For driver bring-up methodology)
  * [NPTEL: Compiler Design](https://nptel.ac.in/courses/106105190)

---

## 🛠️ Toolchain & Environment
* **Hardware:** Dell Optiplex 3090 SFF (Engineering Workstation), Various FPGAs (TBD).
* **OS:** Ubuntu Linux.
* **Simulation/Synthesis:** Verilator, Yosys, GTKWave.
* **Languages:** Python, C, SystemVerilog, RISC-V Assembly, Bash/Tcl.

---
*This repository is actively maintained as part of the IIT Madras BS in Electronic Systems degree program.*
