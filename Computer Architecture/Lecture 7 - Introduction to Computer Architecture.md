# Lecture 7: Introduction to Computer Architecture

> Computer Architecture — Final Exam Review  
> Source: Lec8_Introduction to Part 2.pdf (13 slides)

## 1. Syllabus Outline (Slides 2, 13)

| Stage | Topics |
|---|---|
| Preparation | Number systems and codes; Boolean algebra |
| Logic Design (Part 1) | Logic gates and circuits; simplification; combinational circuits |
| Computer Architecture (Part 2) | Processor performance; assembly language; processor datapath and control; pipelining; memory hierarchy (cache) |

Part 2 builds on the logic design studied in Part 1. The course focuses on the concepts behind the inner working of a computer, rather than detailed hardware implementation.

## 2. Computer Organization vs. Computer Architecture (Slide 3)

| Computer Organization | Computer Architecture |
|---|---|
| Electronic engineer's view | Assembly programmer's view |
| Focuses on hardware organization and implementation | Focuses on a higher-level abstract view of the computer |

The aim of the course is to understand how a computer works internally, with emphasis on conceptual understanding.

## 3. Von Neumann Architecture (Slide 4)

Proposed by John von Neumann and others in 1945, as stated in the lecture.

**Stored-memory concept:** both the program (instructions) and data are stored in memory.

The main components are the processor, memory and devices. Buses transport data between components.

![Von Neumann architecture: processor, memory and devices connected by a bus](assets/lecture-7/von-neumann.svg)

The diagram on slide 4 groups control, datapath and registers under the processor; cache under memory; and input/output under devices.

## 4. Components of a Computer (Slide 5)

| Component | Function |
|---|---|
| Datapath | Reads data from memory, processes it and writes it back to memory |
| Control | Sends signals that determine the operations of datapath, memory and I/O |
| Registers | Fast intermediate storage for values and control information |
| Memory | Stores programs and data |
| Input | Supplies data to the computer (keyboard, mouse) |
| Output | Presents processing results to the user (display) |
| Bus | Transfers data between components (slide 4) |
| Cache | Shown within the memory block on slide 4; studied later in the course |

I/O = Input/Output.

**Key distinction:** the datapath performs operations; control determines which operations take place.

## 5. How Software Controls Hardware (Slide 6)

Programs written in high-level languages (e.g., C, C++, Java) must be translated into instructions that the processor can execute.

![Translation from high-level language to machine language](assets/lecture-7/translation.svg)

| Level / Tool | Meaning |
|---|---|
| High-level language | Human-readable program, e.g., A + B |
| Compiler | Translates the high-level program into assembly language in the lecture's simplified model |
| Assembly language | Symbolic instructions, e.g., add A, B |
| Assembler | Translates assembly instructions into machine-language instructions |
| Machine language | Binary instructions executed by the processor |

The right-hand diagram on slide 6 gives a C array-swap example: a temporary variable saves v[k], v[k+1] is copied into v[k], and the temporary value is copied into v[k+1]. The MIPS assembly version uses arithmetic, loads, stores and a return instruction before translation to binary.

**Source note:** the slide's short addition example and 16-bit binary sequence illustrate the translation process. They are not presented here as a verified MIPS instruction encoding. The diagram is a conceptual pipeline, not a claim that every programming language uses exactly these translation steps.

## 6. Instruction Set Architecture (ISA) (Slides 7–8)

ISA is the part of computer architecture related to programming, as seen by the programmer and compiler.

It exposes the capabilities of the processor through a set of well-defined instructions.

- **Interface:** connects hardware (HW) and software (SW).
- **Abstraction:** allows different hardware implementations of the same ISA.

![ISA abstraction layers between software and hardware](assets/lecture-7/isa-layers.svg)

Slide 7 places applications, operating systems, compilers and firmware above the ISA. Below it are the processor, memory organization, I/O system, datapath and control, followed by digital design, circuit design and physical layout.

The lecture places the ISA, computer organization and datapath/control in Part 2, while digital design belongs to Part 1. Circuit design and layout relate to electrical/electronic engineering.

### 6.1 ISA Examples (Slide 9)

| ISA | Examples of implementations or families from the slide | Context in the lecture |
|---|---|---|
| x86-32 (IA-32) | Intel 80486, Pentium 2/3/4, Core i3/i5/i7/i9; AMD K5/K6, Athlon, Duron, Sempron | PC market |
| MIPS | R2000, R3000, …, R10000 | Common RISC teaching example |
| ARM | ARMv1–v7, StrongARM, ARM Cortex | Embedded systems |

RISC = Reduced Instruction Set Computer.

**Key idea:** each ISA can have a family of chips, meaning multiple hardware implementations.

The table follows the lecture's historical examples and market descriptions; it is not a current market survey. Some listed x86 processor families also support 64-bit operation.

### 6.2 ISA Design Issues (Slide 10)

| Issue | Design question |
|---|---|
| Programmable storage | How is storage available to programs organized? |
| Data types and structures | How are different kinds of data encoded and represented? |
| Instruction formats | How are instructions represented? |
| Addressing modes | How are data items and instructions located and accessed? |
| Exceptional conditions | How should the architecture handle exceptional events? |

These are design topics introduced by the slide, not detailed implementation rules.

## 7. The Life of a Program (Slide 11)

![Program life cycle from high-level source to execution](assets/lecture-7/program-life.svg)

| Step | Operation | Result |
|---|---|---|
| 1. Write | Create a program in a high-level language | Source program |
| 2. Compile | Translate the program into assembly language | Assembly program |
| 3. Assemble | Translate assembly into machine language | Machine-language program |
| 4. Link | Combine multiple machine-language programs into one | Linked program |
| 5. Load | Place the program into computer memory | Program in memory |
| 6. Execute | Run the program using the processor | Program execution |

**Do not confuse:** compiler (high-level → assembly), assembler (assembly → machine code), linker (combine modules), and loader (place program in memory).

## 8. Code Execution: Instruction Execution Cycle (Slide 12)

![Fetch, decode and execute cycle](assets/lecture-7/instruction-cycle.svg)

| Stage | Action |
|---|---|
| Fetch | Fetch the next instruction from memory into the processor |
| Decode | Decode the instruction |
| Execute | Get operands, execute the instruction, and store the execution result |

An operand is a value used by an instruction. For example, in an addition instruction, the two values being added are operands.

The cycle repeats for the next instruction. This lecture presents a conceptual three-stage cycle; detailed datapath, control and pipelining are studied later.

---

## Final Exam Quick Review

| Topic | Key idea |
|---|---|
| Organization | Electronic engineer's view |
| Architecture | Assembly programmer's abstract view |
| Von Neumann | Processor, memory and devices connected by buses |
| Stored-memory concept | Data and programs stored in memory |
| Datapath vs. Control | Performs operations vs. directs operations |
| Registers | Fast intermediate storage |
| ISA | Hardware/software interface; well-defined instructions |
| ISA examples | x86-32, MIPS, ARM |
| Compiler | High-level → assembly |
| Assembler | Assembly → machine language |
| Linker | Combine programs/modules |
| Loader | Put program in memory |
| Execution cycle | Fetch → Decode → Execute |

**Common mistakes**
- Confusing computer architecture with hardware implementation.
- Confusing ISA with a specific processor chip.
- Mixing the roles of datapath and control.
- Confusing compiler, assembler, linker and loader.
- Forgetting to obtain operands and store the result during execution.

> Source note: all 13 slides are covered. The five SVG diagrams are redrawn study illustrations based on the source diagrams. The lecture is introductory and contains no performance calculations or detailed instruction-format formulas; these are not added here.
