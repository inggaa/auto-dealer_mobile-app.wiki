# Machine-level Code

How does the source code is being processed to executable?
1. C preprocessor expands the source code to include any files specified with #include commands and to expand any macros,s pecified with #define declarations.
2. The compiler generates assembly code versions of the two source files having names p1.s and p2.s.
3. The assembler converts the assembly code into binary object-code files p1.o and p2.o.
  > Object code is one form of machine code—it contains binary representations of all of the instructions, but the addresses of global values are not yet filled in.
4. The linker merges these two object-code files along with code implementing library functions (e.g., printf) and generates the final executable code file p.

## Data Formats
Go to page 202. Then, copy Figure 3.1

> word = 16-bit
> double word = 32-bit
> quad word = 64-bit



# Procedures
Program stack is used to manipulate passing both data (in the form of procedure parameters and return values) and to control from one part of a program to another.

## Stack Frame Structure
A call stack is composed of 1 or many several stack frames. Each stack frame corresponds to a call to a function or procedure which has not yet terminated with a return. The stack frames are arranged according to the sequence of execution in the program. The topmost part of the stack is the ones in the most nested part of the program (subfunctions). The lowest part is the main functions which call the subfunctions in the upper stack frames.

The topmost stack frame is delimited by two pointers, with register %ebp serving as the frame pointer, and register %esp serving as the stack pointer. 

The stack grows toward lower addresses and the stack pointer %esp points to the top element of the stack. Data can be stored on and retrieved from the stack using the pushl and popl instructions. Space for data with no specified initial value can be allocated on the stack by simply decrementing the
stack pointer by an appropriate amount. Similarly, space can be deallocated by incrementing the stack pointer.

![](https://github.com/inggaa/auto-dealer_mobile-app/blob/master/stack-frame-structure.png)
![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/8a/ProgramCallStack2_en.png/350px-ProgramCallStack2_en.png)

To use a stack frame, a thread keeps two pointers, one is called the Stack Pointer (SP), and the other is called the Frame Pointer (FP). SP always points to the "top" of the stack, and FP always points to the "top" of the frame. Additionally, the thread also maintains a program counter (PC) which points to the next instruction to be executed.

Pushing an item on to the stack adjusts the stack pointer by the size of the item (either decrementing or incrementing, depending on the direction in which the stack grows in memory), pointing it to the next cell, and copies the new top item to the stack area.

Space can be allocated on the stack either by using push instructions or by subtracting offsets from the stack pointer. 

## Transferring Control
The instructions supporting procedure calls and returns are shown in the following table:

Instruction      Description<br/>
call Label       Procedure call<br/>
call *Operand    Procedure call<br/>
leave            Prepare stack for return<br/>
ret              Return from call<br/>

`call Label or call *Operand `
The call instruction push a return address on the stack and jump to the start of the called procedures. The return address is the address of the instruction after the call.

The ret instruction pops an address off the stack and jumps to this location. 

The leave instruction can be used to prepare the stack for returning. (**Can't see the significance**)
A leave instruction can be used to deallocate a stack frame

## Register Usage Conventions

Registers %eax, %edx, and %ecx are classified as caller-save registers. When procedure Q (caller) is called by P(callee), it can overwrite these registers without
destroying any data required by P. Registers %ebx, %esi, and %edi are classified as callee-save registers. This means that Q must save the values of any of these registers on the stack before overwriting them, and restore them before returning, because P (or some higher-level procedure) may need these values for its future computations.

Procedure P computes y before calling Q, but it must also ensure that the value
of y is available after Q returns. It can do this by one of two means:
. It can store the value of y in its own stack frame before calling Q; when Q returns, procedure P can then retrieve the value of y from the stack. In other
words, P, the caller,saves the value.

It can store the value of y in a callee-save register. If Q, or any procedure
called by Q, wants to use this register, it must save the register value in its
stack frame and restore the value before it returns (in other words, the callee
saves the value). When Q returns to P, the value of y will be in the callee-save
register, either because the register was never altered or because it was saved
and restored.

> Underflow happens when we try to pop an item from an empty stack. Overflow happens when we try to push more items on a stack than it can hold. 