# Overview

Welcome to the home page of my CPU wiki. This wiki will serve as documentation and as a journal hub for my work. As tedious as it is, I like to document everything I do so others can see how I designed my CPU step-by-step.<br>

The goal of this project is to initially create a basic RISC-V CPU. Over time, more advanced features and extensions to the base ISA will be implemented.

# Hardware and Tools Used

I'm designing my CPU on an [Arty Z7-20 board](https://digilent.com/reference/programmable-logic/arty-z7/start) using Vivado 2024.1.

# Part I: RV32I

First, I will implement a single-cycle RISC-V processor. It is the simplest architecture to implement and I will use this as a stepping stone to implement more complex, realistic designs.<br>

## Memory Units

I will start by adding the memory units of the CPU. Since I'm doing a single-cycle design, I will need to separate the program and data memories, making this a classic [Harvard-style architecture](https://www.geeksforgeeks.org/harvard-architecture/#).<br>

The memory units I will add are:
- Data Memory
- Program Memory
- Register File
	- General Purpose Registers: `x0 - x31`
	- Program Counter: `pc`

<ins>Data Memory</ins>

For the data memory, I will create a custom data memory block to support byte enables (for byte-addressable memory).<br>

The data memory block is simply an array of 8-bit registers. There are 8192 registers in this array, making the address field 12 bits. In the overall block design, I will make the address field 32 bits but I will only use 12 of those bits in the addressing.

![image](https://github.com/user-attachments/assets/8d12a2f6-d2a3-4f4f-8d3d-9f910a8caa15)

<ins>Program Memory</ins>

For the program memory, I will add a 32-bit ROM (Distributed Memory Generator) with 10 bits dedicated for the address. The Data Memory block has 8 inputs and 1 output.<br>

Inputs
- clk: System Clock
- arst: System Reset
- signext: 0 = Do not sign-extend dout value | 1 = Sign-extend dout value
- load: Loads the memory data stored in the specified address onto dout.
- store: Stores din into the specified address.
- addr: Memory address
- din: Input data

Outputs
- dout: Loaded memory data

![image](https://github.com/user-attachments/assets/197c4b5e-b03b-4098-8118-4f2c46991b1e)

<ins>Register File</ins>

According to the RISC-V spec, there are 32 general-purpose registers including a program counter register. The zero register (x0) is always zero so I connected the write enable and the d ports to zero. The Register File sub-block has 8 inputs and 3 outputs.<br>

Inputs
- clk: System Clock
- arst: System Reset
- wData: Data to write registers with
- PC_In: Program Counter value input
- we: Write Enable
- rd: Destination Register
- rAddr1: Source Register 1
- rAddr2: Source Register 2

Outputs
- PC_Out: Program Counter value output
- rs1: Source Register 1 value
- rs2: Source Register 2 value

![image](https://github.com/user-attachments/assets/bbc3d9a2-3a09-4ea5-a6c5-f2d0f5956db9)

## ALU

Up next is the ALU, which is our arithmetic and logical engine. I will use the ALU that has a 3-bit opcode to implement the following functions:
- 000 = ADD/SUB
- 001 = SLL (Shift Left Logical)
- 010 = SLT (Set if Less Than)
- 011 = SLTU (Set if Less Than (Unsigned))
- 100 = XOR
- 101 = SRL/SRA (Shift Right Logical / Shift Right Arithmetic)
- 110 = OR
- 111 = AND
<br>

I will use the `funct3` bit fields of the instruction to give to the ALU as the "Opcode", which will determine which function to mux out.<br>

### ADD

Because I'm stubborn, I want to structurally design the CPU. For the adder, I want to implement a [Carry Lookahead adder](https://www.geeksforgeeks.org/carry-look-ahead-adder/#) just for fun.

### SUB

I'm going to add to the adder (yes, that pun was intended) by negating the B input. Remember, A - B is simply A + (-B).  I could just put in the "Subtractor module" but I want to share the same adder module for both functions considering in the RISC-V ISA, the SUB instruction is literally just the ADD instruction with one bit change (funct7[5] = 1). We will call this bit "negate" for the ALU mux between ADD and SUB. The negate input will be controlled by the control unit. When negate = 0, Sum = A + B + (Cin = 0) = A + B. When negate = 1, "Sum" = A + ~B + (Cin = 1) = A - B.

![image](https://github.com/user-attachments/assets/d1c0ec80-ec4c-4ac6-b884-dd1be619e27c)

### Shift Left Logical

Up next is the Shift Left Logical (SLL) instruction.

![image](https://github.com/user-attachments/assets/3aecc7e3-744e-4c42-86a8-fc125d50275b)

### Set if Less Than (Signed)

For the Set if Less Than (SLT) instruction, I will need to add flags for the ALU.

- N = Result is Negative
	- Result is negative if the most significant bit, Result[31] is 1. The most significant bit determines the sign and if it is 1, that means the value is negative.
	- `N = Result[31]`
        - ![image](https://github.com/user-attachments/assets/40c042f0-7575-45dd-91d1-f7e21423cbb3)
- Z = Result is Zero
	- Result is zero if the 32-bit NOR gate is 1. Remember, a NOR gate can only be 1 if both values are zero.
	- `Z = Result[31] ⊽ Result[30] ⊽ ... Result[1] ⊽ Result[0]`
        - ![image](https://github.com/user-attachments/assets/42e3e852-c3d0-4939-8769-5bd7c7847757)
- C = Carry Out
	- We will use the carry out from the CLA32 block for this
        - ![image](https://github.com/user-attachments/assets/82d72b04-91a9-4276-a78b-ff03d851b9b2)
- V = Overflow
	- The result overflowed if these conditions are true:
		1. The A operand and Sum have different signs.
			- `A[31] ⊕ Sum[31]`
		2. Either the A and B operands have the same sign and the ALU is performing addition OR the A and B operands have different signs and the ALU is performing subtraction.
			- `((A[31] ⊙ B[31]) ∧ ¬Negate) ∨ ((A[31] ⊕ B[31]) ∧ Negate)`
	- `V = (A[31] ⊕ Sum[31]) ∧ (((A[31] ⊙ B[31]) ∧ ¬Negate) ∨ ((A[31] ⊕ B[31]) ∧ Negate))`

![image](https://github.com/user-attachments/assets/c00098c3-65fd-4f92-acb7-ee5ff79f7dd2)

Now that I've added flags to the ALU, I can use these flags for comparisons using *Table 5.2* from the Digital Design book. According to the table, A is less than B as signed values if (A + (-B)) causes `Sum[31] ⊕ V` to be true. 

![image](https://github.com/user-attachments/assets/12fcd4fa-173f-4557-b07a-5545351f5225)

### Set if Less Than (Unsigned)

I will do the exact same thing from SLT except this time the comparison will be unsigned. To determine if A < B as unsigned, `¬Cout` must be true.

![image](https://github.com/user-attachments/assets/39d974c9-2454-4f7e-913c-695aa25da7d3)

### XOR

This one is pretty easy. I just simply added a 32-bit XOR gate for this one.

![image](https://github.com/user-attachments/assets/6ec14877-9cfa-4031-94a5-b59a1869c5ca)

### Shift Right Logical

Similarly to the Shift Left Logical, I will add in the shifter module but instead set it up in Logical Right Shift mode.

![image](https://github.com/user-attachments/assets/d7f3a8e7-d655-4912-b3c3-1881944e688e)

### Shift Right Arithmetic

Since the SRA instruction shares the same opcode with SRL, I will use the special bit to differentiate the two similarly with ADD vs SUB. I will mux out the two logical shift and arithmetic shift with a multiplexer.

![image](https://github.com/user-attachments/assets/48475383-d133-4b97-bc41-36e5512133a6)

### OR

I just simply added a 32-bit OR gate for this one.

![image](https://github.com/user-attachments/assets/f7e9d03b-4443-4e16-901d-df7e2e088c06)

### AND

I just simply added a 32-bit AND gate for this one. With the base ALU complete, here is what it looks like:

![image](https://github.com/user-attachments/assets/d9a20635-fbec-4fc9-bbfa-e88dc1935ccc)

## Control Unit

Instead of using structural modeling to describe the control unit, I will just basic behavioral modeling since that will make adding new instructions easiest. Check `control_unit.v` to see how the control unit works. I just made all the instruction permutations I need in a giant case statement. From the 32-bit instruction, the control unit will have several outputs:
- ALU_Op: The 3-bit ALU opcode
- Negate: Signals the ALU to negate B (used for subtraction or comparing A to B for SLT/SLTU)
- RegWrite: Signals the Register File to write data to a destination register
- B_Src: Selects whether to use rs2 or the immediate value as B for the ALU
- MemSigned: Signals the Data Memory block to sign extend dout or not
- MemWrite: Signals the Data Memory block to store data in memory
- MemRead: Signals the Data Memory block to load data from memory onto dout
- MemSize: Signals the Data Memory block whether the data to load or store is a byte (00), a half word (01), or a word (10). MemSize = 11 is an invalid code.
- BEQ: Instruction is a BEQ instruction
- BNE: Instruction is a BNE instruction
- BLT: Instruction is a BLT instruction
- BGE: Instruction is a BGE instruction
- BLTU: Instruction is a BLTU instruction
- BGEU: Instruction is a BGEU instruction
- LUI: Instruction is a LUI instruction
- AUIPC: Instruction is a AUIPC instruction
- JAL: Instruction is a JAL instruction
- JALR: Instruction is a JALR instruction
- Valid: Instruction is valid

![image](https://github.com/user-attachments/assets/8b7a934f-fc5c-45cf-927c-b3d3aa42ad8c)

## CPU Datapath

My base ALU is now complete with all of the base RV32I arithmetic/logical operations included. Now it's time to connect these blocks together:

![image](https://github.com/user-attachments/assets/c5ac7115-5a65-4ae6-a15c-6a273981c98d)

### Fetching Instructions

For the CPU to even execute anything, it needs to be given instructions. Instructions are stored in the Program Memory block and are received from inputting a program counter value into the address.<br>

The Program Counter value is stored in the `pc` register in the Register file.

![image](https://github.com/user-attachments/assets/8e22ad34-d392-442c-8c01-af7431b5f4cd)

To fetch instructions, connect the PC_Out from the register file to the address input of the program memory. I also went ahead and connected the clock and reset pins to the clock and reset inputs of the data memory and register file blocks.

![image](https://github.com/user-attachments/assets/e18e52c0-d276-41e0-9de0-80140ff63d45)

But to update the program counter and execute the next instruction, I have to add 4 to the program counter and update the program counter value on the next clock cycle.

![image](https://github.com/user-attachments/assets/f40315e3-6200-4e1f-bac6-44f36cfa4294)

With this current setup, the CPU can now fetch sequential instructions by always adding 4 to the current program counter. However, the rest of the components need to be attached and eventually I will need to implement branching logic. That will come later.<br>

### ADDI

For the first part of my instructions, I need to initialize the registers with some values. I can't do much of anything when all the register values are zeroes. The *ADDI* instruction will be used to insert 12-bit immediate values. <br>

To implement the `ADDI` function, I first need to break apart and decode the instruction. Instruction[6:0] represent the OpCode. I will input that into the CPU control unit.<br>

Instruction[11:7] is the destination register or the "Write_Register" in my register file and Instruction[14:12] is the funct3 field. Instruction[19:15] is the first source register or "Read Register 1" in my register file. I will split the instruction bits for the Read_Register1 input and put Reg1_out into the "A" port of the ALU. RegWrite from the control unit connects to the `we` port of the Register File. <br>

Instruction[31:20] is the 12-bit sign-extended immediate value to add to the value of the rs1. All I have to do here is have the 32-bit immediate value be determined by the control unit and connect that to the "B" port of the ALU.<br>

Here is the top-level circuit with the ADDI instruction implemented:

![image](https://github.com/user-attachments/assets/cb093f15-1aef-4d1d-977b-481a7d53f401)

### Finishing the Base Datapath

Now that I've implemented the ADDI instruction, it's not too much work to modify the datapath to support the rest of the ALU instructions: `ADD, SUB, SLL, SLLI, SLT, SLTI, SLTU, SLTIU, XOR, XORI, SRL, SRLI, SRA, SRAI, OR, ORI, AND, and ANDI`. I needed to implement ADDI first since I needed a way to initialize registers with values in the program.<br>

I need to connect Instruction[24:20] to Read_Register to represent "rs2", the second register address. I also need to select between the sign-extended immediate from the previous ADDI instruction or Reg2_Out. This will be controlled by the Control Unit.<br>.

![image](https://github.com/user-attachments/assets/13ba1485-ab8f-4978-86c0-457cd9a2f800)

### Store and Load

Now all of the ALU operations are implemented and the datapath has been set up for them. It's time to implement memory-based instructions (store/load). MemSigned from the Control Unit connects to `signext` of the Data Memory block. MemWrite goes to the store port. MemRead goes to the load port. MemSize[1:0] goes to size[1:0]. The ALU result connects to the addr port. rs2 from the Register File connects to din.

![image](https://github.com/user-attachments/assets/b86ff9b5-751e-4822-9411-19be173f7fb6)

Finally, I need to mux between dout and the ALU result. The selection bit will be MemRead since on load instructions, the data output from the Data Memory block will be used.

![image](https://github.com/user-attachments/assets/8d98c116-c5b8-4699-bdee-5c54cc9824fb)

### Conditional Jumps

I have now successfully implemented the load and store commands. We're getting close to a fully working single-cycle CPU. But there's a problem. I now need to implement branching instructions; otherwise, programs will just run exactly in order.<br>

To support branching instructions, the CPU needs to choose between using (PC + 4) or (PC + Sign_Extended_Immediate).<br>

![image](https://github.com/user-attachments/assets/5ecb9630-715c-4de1-88ef-1064d621b83b)

In the block design, I created a new sub-block to help determine if a branch will be taken.

![image](https://github.com/user-attachments/assets/89f6883d-2f19-4639-9f18-59b60e4042f4)

![image](https://github.com/user-attachments/assets/e56c43df-a184-4612-95d9-dbe80a2809e4)

### Upper Immediate (Finishing Base ISA)

To finish the RV32I, I added multiplexers to accommodate the LUI, AUIPC, JAL, and JALR instructions. For LUI instructions, a multiplexer needs to select between rs1 and 0 so rd = 0 + immediate.

![image](https://github.com/user-attachments/assets/92013d48-61af-4d35-be46-770f0cb79651)

For AUIPC and JAL instructions, two more multiplexers are needed. One mux selects between the LUI mux output and the Program Counter input. This is so we can add the current program counter with some number to store in a destination register.

![image](https://github.com/user-attachments/assets/7f8d9623-5114-4327-a576-3c498e37aaf1)

The other MUX selects between the B_Src mux and the +4 constant so for JAL instructions, the result will be PC + 4 stored into `rd`. For AUIPC, the result will be PC + imm into `rd`. 

![image](https://github.com/user-attachments/assets/9c116d25-b0dd-49f3-8f5e-af9e37398847)

For the final piece, for JALR instructions, two more muxs are needed. One to select between the ALU_Memory Mux and `PC + 4`. For JALR instructions, PC + 4 can be stored in a destination register. Also, the jump address will be calculated by the ALU, so we will pass that directly into the PC_In input.

Here is my [block design circuit PDF](https://github.com/user-attachments/files/17091499/riscv.pdf)

## Verifying RV32I

To help with debugging, I'm going to use ILAs (Internal Logic Analyzers). I will add the ILA in the Register File to spoof the data.

![image](https://github.com/user-attachments/assets/06fd46b3-328b-43fa-8ad8-2dd3ddca61e1)

To use a sample program, I used [RISC-V Sample Programs](https://github.com/riscv-software-src/riscv-tests). To get this to work, I need to install the [RISC-V GNU toolchain](https://github.com/riscv-collab/riscv-gnu-toolchain).

After installing the toolchain, I configured and compiled the assembly code in the riscv-test repository. After compilation, I created object dumps for the programs.

`risc64-unknown-elf-objcopy -O binary (SRC) (DEST)`

After creating the object dump, I translated the binary code into a hexdump: `hexdump -v -e '4/1 "%02x" ",\n"' (SRC).duump > (DEST).hex.

To make the contents readable for Xilinx, I need to translate this into a .coe file to initialize ROM memory with. All I have to do is add the lines:<br>
`MEMORY_INITIALIZATION_RADIX=16;`<br>
`MEMORY_INITIALIZATION_VECTOR=`

And add the comma at the last instruction with a semicolon. Finally, add the coefficients file.

![image](https://github.com/user-attachments/assets/6889a293-d4f4-4e8e-a363-322800e5f7b1)


# Part II: RV32IM

[TBD]

# Part III: RV32IMF

[TBD]

# Part IV: RV32IMFD

[TBD]

# Part V: RV32IMFD+Zicsr

[TBD]

# Part VI: RV32IMAFD+Zicsr

[TBD]

# Part VII: RV32IMAFD+Zicsr+Zifencei (RV32G)

[TBD]

# Part VIII: Pipelined Microarchitecture

[TBD]

# Part IX: Branch Prediction

[TBD]

# Part X: Out-of-Order Execution

[TBD]

# Part XI: Privileged Spec

[TBD]

# Helpful Resources

Here are some useful online resources I frequently referenced to help me design my CPU:
* Digital Design and Computer Architecture (RISC-V Edition) by Harris & Harris
* Computer Organization and Design: The Hardware or Software Interface (RISC-V Edition) by David A. Patterson and John L. Hennessy
* [Unprivileged RISC-V Instruction Set Manual (Volume 1)](https://drive.google.com/file/d/1uviu1nH-tScFfgrovvFCrj7Omv8tFtkp/view)
* [All About Circuits](https://www.allaboutcircuits.com/textbook/digital/)
* [GeeksforGeeks](https://www.geeksforgeeks.org/digital-electronics-logic-design-tutorials/)
* [Neso Academy - Digital Electronics YouTube Playlist](https://www.youtube.com/playlist?list=PLBlnK6fEyqRjMH3mWf6kwqiTbT798eAOm)

