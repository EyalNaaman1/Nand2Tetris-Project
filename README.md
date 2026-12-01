# Nand2Tetris: Building a Computer from First Principles

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![HDL](https://img.shields.io/badge/HDL-Hardware%20Description-555)
![Jack](https://img.shields.io/badge/Jack-OOP%20language-orange)
![Projects](https://img.shields.io/badge/projects-12%2F12-success)

A complete, working computer system built from the ground up, starting with a single **NAND gate** and ending with a **compiler, a virtual machine and an operating system** that run real interactive programs.

Completed as part of the *Nand2Tetris* course (Hebrew University of Jerusalem), based on *The Elements of Computing Systems* by Noam Nisan and Shimon Schocken.

---

## The stack I built

```
 ┌──────────────────────────────────────────────┐
 │  Jack programs (games, apps)      Project 9  │
 ├──────────────────────────────────────────────┤
 │  Operating system (Jack)          Project 12 │
 ├──────────────────────────────────────────────┤
 │  Jack compiler (Python)       Projects 10–11 │
 ├──────────────────────────────────────────────┤
 │  VM translator (Python)        Projects 7–8  │
 ├──────────────────────────────────────────────┤
 │  Assembler (Python)               Project 6  │
 ├──────────────────────────────────────────────┤
 │  Machine language (Hack asm)      Project 4  │
 ├──────────────────────────────────────────────┤
 │  CPU, memory, computer (HDL)   Projects 3, 5 │
 ├──────────────────────────────────────────────┤
 │  ALU and adders (HDL)             Project 2  │
 ├──────────────────────────────────────────────┤
 │  Logic gates from NAND (HDL)      Project 1  │
 └──────────────────────────────────────────────┘
```

Every layer is built only from the layer beneath it, so a program written in a high-level language ends up running on gates I designed.

## Highlights

**Software toolchain (~3,700 lines of Python)**
- **Assembler** (Project 6): two-pass translation of Hack assembly to binary, with a symbol table for labels and variables.
- **VM translator** (Projects 7–8): turns stack-based VM code into Hack assembly. Handles arithmetic and logic, all memory segments, branching, and the full **function call/return protocol** (stack frames, saved pointers, bootstrap code).
- **Jack compiler** (Projects 10–11): a tokenizer, a **recursive-descent parser** and a code generator with **scoped symbol tables**. It compiles an object-oriented language (classes, methods, constructors, arrays, strings) into VM code. Tested on full programs such as *Pong* and *Square*.

**Hardware (HDL)**
- 15 elementary gates (And, Or, Xor, Mux, DMux and their 16-bit and multi-way versions), all built from NAND.
- Half and full adders, a 16-bit adder and incrementer, and the **ALU**.
- Registers, a program counter and a RAM hierarchy from 8 words up to 16K.
- The **Hack CPU** and a full computer that runs machine-language programs.
- **Extensions beyond the base course:** shift-left/shift-right chips, an extended ALU (`ExtendAlu`) and a CPU variant (`CpuMul`). The VM translator also supports `shiftleft` and `shiftright` commands.

**Operating system (Project 12)**, written in Jack:
- `Math`: multiplication, division and square root using bitwise algorithms (the hardware has no multiply instruction).
- `Memory`: heap allocation and deallocation with a **free-list allocator**.
- `Screen`, `Output`, `Keyboard`, `String`, `Array`, `Sys`: graphics, text output, input handling and boot.

**Original game (Project 9):** an arcade game in Jack. The player moves left and right to dodge falling shapes (arrows, boxes, monsters, swords, X's), and each shape dodged scores a point. Built with object-oriented design and manual memory management.

## Repository layout

| Folder | Project | Language |
|---|---|---|
| `01` | Boolean logic | HDL |
| `02` | Boolean arithmetic and ALU | HDL |
| `03` | Sequential logic: registers, RAM, PC | HDL |
| `04` | Machine language | Hack assembly |
| `05` | Computer architecture: CPU, memory | HDL |
| `06` | Assembler | Python |
| `07` | VM I: stack arithmetic | Python |
| `08` | VM II: program control | Python |
| `09` | High-level programming: game | Jack |
| `10` | Compiler I: syntax analysis | Python |
| `11` | Compiler II: code generation | Python |
| `12` | Operating system | Jack |

## Running the tools

Each software project has an executable wrapper (requires Python 3, Unix-like OS):

```bash
cd Nand2Tetris/06 && make && ./Assembler add/Add.asm          # → Add.hack
cd Nand2Tetris/08 && make && ./VMtranslator FunctionCalls/NestedCall
cd Nand2Tetris/11 && make && ./JackCompiler Pong              # → .vm files
```

The HDL chips, `.asm` and `.vm` output can be run and checked with the official [Nand2Tetris software suite](https://www.nand2tetris.org/software) (Hardware Simulator, CPU Emulator, VM Emulator) using the `.tst` / `.cmp` test scripts in each folder.

## What this project shows

- How a computer works at every level, from gates to the OS
- Compiler construction: lexing, parsing, symbol tables and code generation
- Low-level memory management and calling conventions
- Systematic, test-driven work across 12 dependent projects

---

Course framework and specifications © Noam Nisan and Shimon Schocken, [nand2tetris.org](https://www.nand2tetris.org), used under CC BY-NC-SA 3.0.
