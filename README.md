# assembly_debut

## Description
A place to explore the fundamentals of x86-64 Assembly, as a first step to learn how computers work and executes instruction.
We'll explore how cpu and linux executes operations, registers, memory, data representation, and many more. 
The goal is to master assembly and be able to debug and write code using it, and eventually build the skills needed for reverse engineering.

## What we've built so far
- **rectangle.asm** : Draws the outline of a rectangle
- **circle.asm** : Draws a full circle
- **print_numbers.asm** : Contains a procedure that prints signed and unsigned integers to the terminal

## Indivdual progress

### Ali :
#### What I've learned so far
##### Day 0 (before assembly)
- Differentes number-base representations (binary, decimal, hexadecimal, octal).
- Number-base conversions.
- Negative integers representation.
- Computer architecture basics (registers, cpu, ram).
- Binary arithmetic (addition, substraction).
- Bitwise operations (AND, OR, XOR, NAND, NOT, bit shifting).

##### Day 1
- Printing a buffer 
- Defining data using NASM directives : `db`, `dw`, `equ`
- Storing data in registers
- Arithmetic operations : `add`, `mul`, `sub`
- Creating loops (regular and nested loops)
- Comparing values using `cmp`
- Conditionnal and unconditionnal jumps : `jge`, `jle`, `jg`, `jl`, `je`, `jmp` 
- Understanding registers sizes
- Using labels to define data and code locations
- Understanding low-level program execution and how the CPU processes instructions

##### Day 2
- Integer divisions: `div bl` (al <- ax / bl AND ah <- ax % bl)
- Inter to ASCII conversion
- Printing signed and unsigned integers
- Using `call` and `ret`

#### Donut Quest

**Goal:** To build own mathematical engine in x86-64 Assembly, then use it to render a rotating 3D donut directly in the terminal.

##### 1. Mathematical Engine

###### 1.1. Fundamental Operations

- [x] Print negative numbers.
- [ ] Implement binary float representation (sign, mantissa, exponent).
- [ ] Print float numbers.
- [ ] Implement integer-to-floating-point conversion.
- [ ] Implement float-to-integer conversion.
- [ ] Implement float addition.
- [ ] Implement float subtraction.
- [ ] Implement float multiplication.
- [ ] Implement floating division.
- [ ] Implement rounding.
- [ ] Handle division by zero and special values.

###### 1.2. Mathematical Functions

- [ ] Implement absolute value.
- [ ] Implement integer exponentiation.
- [ ] Implement factorial.
- [ ] Implement degrees-to-radians conversion.
- [ ] Implement `sin(x)` using a Taylor series.
- [ ] Implement `cos(x)` using a Taylor series.
- [ ] Implement `tan(x)`.
- [ ] Test.

##### 2. Rendering Engine

###### 2.1. 2D Rendering

- [x] Draw a perfect circle.
- [ ] Implement a frame buffer.
- [ ] Draw points and lines.

###### 2.2. 3D Rendering

- [ ] Define the torus geometry.
- [ ] Rotate the circle around an axis.
- [ ] Apply a second rotation to tilt the torus.
- [ ] Calculate 3D coordinates.
- [ ] Implement perspective projection.
- [ ] Implement a depth buffer.
- [ ] Implement directional lighting.
- [ ] Map brightness to ASCII characters.
- [ ] Render the complete frame into a buffer.

###### 2.3. Animation

- [ ] Implement the animation loop.
- [ ] Increment rotation angles every frame.
- [ ] Return the cursor home using `ESC[H`.
- [ ] Implement a frame delay.
- [ ] Control animation speed.
- [ ] Prevent unnecessary terminal flickering.

###### 2.4. Interactive Controls

- [ ] Read keyboard input without waiting for Enter.
- [ ] Implement non-blocking input.
- [ ] Arrow keys or WASD change rotation direction.
- [ ] Adjust rotation speed.
- [ ] Space pauses/resumes animation.
- [ ] `q` quits.
- [ ] Restore terminal settings on exit.

---

**Final Milestone:** A fully animated, interactive 3D ASCII donut running in the Linux terminal, powered entirely by my own mathematical engine.

**Technologies:** x86-64 Assembly · NASM · Linux


## Resources :
### BOOKS :
- [x86-64 Assembly Language Programming with Ubuntu (PDF)](Resources/Assembly.pdf)
    - Author : Ed Jorgensen
    - License: CC BY-NC-SA 4.0

### LINKS :
- [NASM documentation](https://www.nasm.us/doc/)
- [NASM tutorial](https://cs.lmu.edu/~ray/notes/nasmtutorial/)

## How to Run 
### Prerequisites
- A Linux machine
- NASM
- GNU Linker (`ld`)

### Install NASM
- On Ubuntu/Debian :
```
sudo apt install nasm
```

- On Arch Linux :
```
sudo pacman -S nasm
```

### Install GNU Binutils (ld)
- On Ubuntu/Debian :
```
sudo apt install binutils
```

- On Arch Linux :
```
sudo pacman -S binutils
```

### Assemble
```
nasm -f elf64 file.asm -o file.o
```

### Link
```
ld file.o -o file
```

### Run
```
./file
```
