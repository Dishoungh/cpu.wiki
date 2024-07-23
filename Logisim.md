# Overview

This wiki page details, step-by-step, how I was able to design my RISC-V CPU in Logisim. Logisim is a digital circuit simulator tool, originally created by Dr. Carl Burch. However, the original Logisim has been discontinued. Since then, a different group of developers has been working on fork of Logisim called [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution). I'll use this to simulate my design. I personally like Logisim since it helps me visualize how my design works before I transition into implementing my CPU in HDL.

# Part I: Implementing RV32I (Single Cycle Architecture)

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

To build, the data memory, I will need to address to multiple RAM blocks that are byte-addressable. Each RAM block must be able to store or load up to 4 bytes. I must be able to select between storing or loading data. Whether I'm storing or loading data, I need to flag to this RAM block to treat the data as a 8-bit byte, 16-bit halfword, or 32-bit full word.<br>

For the RAM block, there are 9 inputs and 1 output.

- Inputs
	- Unsigned0_Signed1: This will be an input to the bit extenders. In these, I can choose to either zero extend or "one" extend the output. If I choose the "sign mode" on the bit extenders, it will sign extend if I choose load a byte unsigned. If I choose the "input mode" on the bit extenders, it will blindly one or zero extend depending on the input. If I want it to correctly load a byte/half word signed or unsigned with the correct extension, I need to AND the unsigned/signed input flag with the **most significant bit** of the respective data output. That's why I included AND gates at the bit extenders.
		- ![Unsigned_or_Signed_RAM_Block](https://github.com/user-attachments/assets/a31a8ab8-6484-4cde-88da-941d38a00709)
	- Reset: This will asynchronously clear the contents of the RAM to a known state. No instruction will have access to this pin, but this will be here in case if I need it for any init state.
	- Enable: This will enable either the loading or storing modes of the RAM block. This is for when I place this RAM block in outer circuit blocks. I will use the lower 24 bits of the address as the address inputs of the RAM blocks and use the upper 8 bits to decode the enables for those blocks.
	- Load: This will flag the RAM modules in the RAM block to output data.
	- Store: This will flag the RAM modules in the RAM block to save data from the "Data_In" input.
	- Size_Flag: This is a 2 bit input that will signal the RAM block if I want to store or load a byte (8 bits), a half word (16 bits), or a full word (32 bits). If an invalid size flag is detected, the RAM block shouldn't do anything.
		- 00 = Store/Load Byte
		- 01 = Store/Load Half Word
		- 10 = Store/Load Word
		- 11 = Invalid
	- Address: This is a 24-bit input that will address the individual bytes in the RAM modules.
	- Clock: This is the clock signal to synchronously control the RAM modules.
	- Data_In: This is a 32 bit input that will be stored if the store input is enabled. The "Size_Flag" input will determine if a byte, a half word, or a full word will be stored.
- Outputs
 	- Data_Out: This is a 32 bit output that represents the data that is being loaded if the Load input is enabled. The "Size_Flag" input will determine if a byte, a half word, or a full word will be loaded.

![RAM_Block](https://github.com/user-attachments/assets/51715349-5d00-4843-9ca6-90e2ab947268)

Now that the RAM block is implemented, I will decode 16 of these blocks to total my data memory to 256MB (16 * 16 MB = 256 MB).<br>

![Data_Memory](https://github.com/user-attachments/assets/28ad58a2-60f6-4744-94a0-d07dd20a8510)

<ins>Program Memory</ins>

For the program memory, I will simply add one Read-Only Memory (ROM) module that is 256 with an address with of 8 bits. The maximum is 24 bits (16 MB) but that will just make program files needlessly large. 8 bits is just fine for the purposes of this project.

![Program_Memory](https://github.com/user-attachments/assets/c1d51fa4-7bb0-49c6-9f17-f2d463d12466)

<ins>Register File</ins>

According to the RISC-V spec, there are 32 general-purpose registers including a program counter register. In this module, I have 8 inputs and 3 outputs.

- Inputs
	- Read_Register1: This is a 5 bit input that will be our "rs1" from the R,I,S, and B-type instruction formats. It connects to the select bits of a multiplexer that selects which register data that will output as the first register operand.
	- Read_Register2: This is a 5 bit input that will be our "rs2" from the R,S, and B-type instruction formats. It connects to the select bits of a multiplexer that selects which register data that will output as the second register operand.
	- Write_Data: This is a 32 bit input that will be the data to write, assuming the Write_Enable bit is asserted. 
	- Clock: This is our clock signal.
	- Reset: The registers are reset asynchronously. If this input asserts then all of the registers will reset. This is mainly to hard-initialize the registers to a known state.
	- Write_Register: This is a 5 bit input that is connected to the select bits of a 5-to-32 decoder. The decoder controls the write enable bits of each register, with exception to x0 since that will always be hardcoded to a value of 0.
	- Write_Enable: This is the enable input for the decoder to select a register to write to. If enabled, the decoder will select based on the Write_Register value. Otherwise, no register is selected.
	- PC_In: This is the program counter value to update the pc register to. The pc register always has its write enable bit to 1 since the program counter register will always be written at every clock cycle.
- Outputs 
	- Reg1_Out: This is a 32 bit output that is the register data of the first register operand.
	- Reg2_Out: This is a 32 bit output that is the register data of the second register operand.
	- PC_Out: This is a 32 bit output that represents the current program counter value.

![Register_File](https://github.com/user-attachments/assets/ea931b3d-1153-42d7-8280-fce8bdaca4b7)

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

For the first submodule of the ALU, I will create a 32-bit adder. I could just use Logisim's built-in adder module, but I want to manually implement a more advanced version of an adder circuit such as a [Carry Lookahead adder](https://www.geeksforgeeks.org/carry-look-ahead-adder/#) just for fun.

<ins>Half Adder</ins>

My half adder is a standard half adder unit with S = A XOR B and C = A AND B.

![Half_Adder](https://github.com/user-attachments/assets/cbc6d437-a7e9-493d-bbe5-8abd63c5ee47)

<ins>Full Adder</ins>

For a classic full adder, it combines 2 half adders along with an OR gate for the carry out.

![Full_Adder](https://github.com/user-attachments/assets/96fc243c-4d45-4aea-b38f-303b67594bc5)

<ins>4-Bit Carry Generator</ins>

For our CLA, I will preemptively generate 4 carry bits with one singular carry in. I could try to generate all 32 carry bits, but that is not reasonable. 4 carry bits is large enough at that. One of the biggest pitfalls of the CLA is while it is fast, it gets complex and way too time-consuming to create for a large number of bits. The only reason I even managed to create a CLA4 block was at least Logisim allowed me to copy and paste the same sub-circuit.<br>

For me to create a 32 bit adder with this sub-block, I will need to cascade the CLA4 block 8 times. Yes, that means carry bits will still ripple through these CLA blocks, but having 8 carry bits ripple is a lot better than 32 for a classical Ripple Carry Adder. In a logic simulator that doesn't take propagation delay into account, it doesn't matter, but I still wanted to implement this for my own learning purposes.<br>

Propagate: `Pi = Ai ⊕ Bi`<br>
Generate: `Gi = Ai ∧ Bi`<br>

Carry: C(i+1) = Gi ∨ (Pi ∧ Ci) = (Ai ∧ Bi) ∨ ((Ai ⊕ Bi) ∧ Ci)

- C0 = Cin<br>
- C1 = G0 ∨ (P0 ∧ C0) = `(A0 ∧ B0) ∨ ((A0 ⊕ B0) ∧ Cin)`<br>
- C2 = G1 ∨ (P1 ∧ C1) = (A1 ∧ B1) ∨ ((A1 ⊕ B1) ∧ (`(A0 ∧ B0) ∨ ((A0 ⊕ B0) ∧ Cin)`))<br>
- C3 = G2 ∨ (P2 ∧ C2) = (A2 ∧ B2) ∨ ((A2 ⊕ B2) ∧ (A1 ∧ B1) ∨ ((A1 ⊕ B1) ∧ (`(A0 ∧ B0) ∨ ((A0 ⊕ B0) ∧ Cin)`)))<br>
- C4 = G3 ∨ (P3 ∧ C3) = (A3 ∧ B3) ∨ ((A3 ⊕ B3) ∧ ((A2 ∧ B2) ∨ ((A2 ⊕ B2) ∧ (A1 ∧ B1) ∨ ((A1 ⊕ B1) ∧ (`(A0 ∧ B0) ∨ ((A0 ⊕ B0) ∧ Cin)`)))))<br>

**As you can see, as the bits increase, the complexity increases dramatically, which is probably why when you Google "32-bit Carry Lookahead adder", the most you'll find is design with cascaded carry lookadhead sub blocks.**

![CLA4](https://github.com/user-attachments/assets/8a518fae-b6e5-46ac-b4fb-2c6a99be1b1e)

<ins>32-Bit Carry Lookahead Adder</ins>

Now, all I have to do is cascade 8 CLA4 blocks for a 32-bit adder module.

![Adder](https://github.com/user-attachments/assets/95e4242f-06e8-489c-83db-3429e80fd39e)

### SUB

I'm going to add to the adder (yes, that pun was intended) by negating the B input. Remember, A - B is simply A + (-B).  I could just put in the "Subtractor module" but I want to share the same adder module for both functions considering in the RISC-V ISA, the SUB instruction is literally just the ADD instruction with one bit change (funct7[5] = 1). I'll use that bit change to mux out a positive or negative secondary operand while keeping the ADD and SUB instruction using the same funct3 ALU opcode. I've also added in a multiplexer to connect the ALU opcode bit field and an additional mux to select between B and -B for addition or subtraction.

![Add_Sub](https://github.com/user-attachments/assets/6a41d19e-a5a7-4863-a54e-1f8a1e2e8227)

### Shift Left Logical

Up next is the Shift Left Logical (SLL) instruction. This will be a simple addition. I will just add in Logisim's built-in shifter module.

![Shift_Left_Logical](https://github.com/user-attachments/assets/476d8b25-9d4d-4576-8957-c82ff72d9e2d)

### Set if Less Than (Signed)

For the Set if Less Than (SLT) instruction, I will need to add flags for the ALU.

- N = Result is Negative
	- Result is negative if the most significant bit, Result[31] is 1. The most significant bit determines the sign and if it is 1, that means the value is negative.
	- `N = Result[31]`
- Z = Result is Zero
	- Result is zero if the 32-bit NOR gate is 1. Remember, a NOR gate can only be 1 if both values are zero.
	- `Z = Result[31] ⊽ Result[30] ⊽ ... Result[1] ⊽ Result[0]`
- C = Carry Out
	- We will use the carry out from the CLA32 block for this, but that's not enough. There can only be a carry out on only addition or subtraction operations (when ALU_Op = 000). We can use a 3-input NOR gate for this and then AND that with the carry out.
	- `C = (ALU_Op[2] ⊽ ALU_Op[1] ⊽ ALU_Op[0]) ∧ Cout`
- V = Overflow
	- The result overflowed if these conditions are true:
		1. The A operand and Sum have different signs.
			- `A[31] ⊕ Sum[31]`
		2. Either the A and B operands have the same sign and the ALU is performing addition OR the A and B operands have different signs and the ALU is performing subtraction.
			- `((A[31] ⊙ B[31]) ∧ ¬ALU_Src) ∨ ((A[31] ⊕ B[31]) ∧ ALU_Src)`
	- `V = (A[31] ⊕ Result[31]) ∧ (((A[31] ⊙ B[31]) ∧ ¬ALU_Src) ∨ ((A[31] ⊕ B[31]) ∧ ALU_Src))`

![Adding_Status_Flags](https://github.com/user-attachments/assets/b1887571-e4a2-49b6-a643-5b22b570232b)

Now that I've added flags to the ALU, I can use these flags for comparisons using *Table 5.2* from the Digital Design book. According to the table, A is less than B as signed values if (A + (-B)) causes `Sum[31] ⊕ V` to be true. 

![SLT](https://github.com/user-attachments/assets/96268692-d815-4ae7-b8e5-706ba2992c45)

**Note: The reason I omitted one of the conditions for Overflow from the Digital Design book was because I need to take into account that other instructions that need to use the adder such as SLT/SLTU don't share the same opcode as ADD/SUB.**

### Set if Less Than (Unsigned)

I will do the exact same thing from SLT except this time the comparison will be unsigned. To determine if A < B as unsigned, `¬Cout` must be true.

![SLTU](https://github.com/user-attachments/assets/c0a29d1f-dc94-4f3b-a24a-29183cc27e91)

### XOR

This one is pretty easy. I just simply added a 32-bit XOR gate for this one.

![XOR](https://github.com/user-attachments/assets/f86a1101-f363-43c1-9cd3-82415bf64188)

### Shift Right Logical

Similarly to the Shift Left Logical, I will add in the shifter module but instead set it up in Logical Right Shift mode.

![Shift_Right_Logical](https://github.com/user-attachments/assets/1c6a4149-bb1e-45db-9e08-ef6cfb2d19e0)

### Shift Right Arithmetic

Since the SRA instruction shares the same opcode with SRL, I will use the special bit to differentiate the two similarly with ADD vs SUB. I will mux out the two logical shift and arithmetic shift with a multiplexer.

![Shift_Right_Arithmetic](https://github.com/user-attachments/assets/e6a23c79-e7ab-4d95-9202-5e59b4a3f30e)

### OR

I just simply added a 32-bit OR gate for this one.

![OR](https://github.com/user-attachments/assets/b8c8b6d1-0528-4fb5-bda8-663346973435)

### AND

I just simply added a 32-bit AND gate for this one.

![AND](https://github.com/user-attachments/assets/afd5d1bd-8850-4a9a-9e70-11c7c4365645)

## CPU Datapath

My base ALU is now complete with all of the base RV32I arithmetic/logical operations included. If I wish to add more to it, I will do that later. Now it's time to connect these blocks together to implement each instruction one at a time.

![Basic_Blocks_No_Connection](https://github.com/user-attachments/assets/01fb0d39-e527-432e-aafd-e6c9bb04f6e1)

### Fetching Instructions

For the CPU to even execute anything, it needs to be given instructions. Instructions are stored in the Program Memory block and are received from inputting a program counter value into the address.<br>

The Program Counter value is stored in the `pc` register in the Register file.

![Program_Counter_Fetching_Instruction](https://github.com/user-attachments/assets/6107324d-36ef-4924-a7fe-fd9742006949)

To fetch instructions, connect the PC_Out from the register file to the address input of the program memory. I also went ahead and connected the clock and reset pins to the clock and reset inputs of the data memory and register file blocks.

![Connecting_Program_Counter](https://github.com/user-attachments/assets/7f80d549-acbf-4e35-847e-4eb641582b83)

But to update the program counter and execute the next instruction, I have to add 4 to the program counter and update the program counter value on the next clock cycle.

![Adding_4_to_Program_Counter](https://github.com/user-attachments/assets/6292569f-c020-40f9-86ec-bd67a5c725b1)

With this current setup, the CPU can now fetch sequential instructions by always adding 4 to the current program counter. However, the rest of the components need to be attached and eventually I will need to implement branching logic. That will come later.<br>

### ADDI

For the first part of my instructions, I need to initialize the registers with some values. I can't do much of anything when all the register values are zeroes. The *ADDI* instruction will be used to insert 12-bit immediate values. <br>

In the Program Memory module, I can directly edit the instructions in a hex editor and save/load a file.<br>

To implement the `ADDI` function, I first need to break apart and decode the instruction. Instruction[6:0] represent the OpCode. I will input that into the CPU control unit.<br>

Instruction[11:7] is the destination register or the "Write_Register" in my register file.<br>

Instruction[14:12] is the funct3 field, which is the ALU_Op input. The obvious thought is to directly connect funct3 to the ALU_Op, but I will actually input it to the Control Unit since I know there will be some other instructions that may or may not have the ALU operation encodings. I will go ahead and connect funct7[5] or Instruction[30] to the Control Unit as well. Since, for now, there is no logic to determine the ALU_Op and ALU_Src outputs yet, I will just connect a plain wire from the funct3/funct7_5 inputs to the ALU_Op/ALU_Src outputs respectively as shown in the screenshot for the Control Unit below.<br>

![Control_Unit](https://github.com/user-attachments/assets/3119dbf6-9608-4792-8f43-b335f472819c)

Instruction[19:15] is the first source register or "Read Register 1" in my register file. I will split the instruction bits for the Read_Register1 input and put Reg1_out into the "A" port of the ALU.<br>

Instruction[31:20] is the 12-bit sign-extended immediate value to add to the value of the rs1. All I have to do here is place a bit extender that will be sign-extended and connect that to the "B" port of the ALU.<br>

After that, I must make a connection to the Write_Enable input of the Register File. I'll have the Control Unit handle this. For now, there's no logic since we're assuming all ADDI instructions will write to some destination register. So, the RegWrite output will always be 1.

![Control_Unit2](https://github.com/user-attachments/assets/629b7b1d-64ca-4fb7-9dc9-be63f6c80c50)

Here is the top-level circuit with the ADDI instruction implemented:
![ADDI_Implemented](https://github.com/user-attachments/assets/417fc656-423c-4410-a56c-7750fb2568e5)

### ALU Datapath

Now that I've implemented the ADDI instruction, it's not too much work to modify the datapath to support the rest of the ALU instructions: `ADD, SUB, SLL, SLLI, SLT, SLTI, SLTU, SLTIU, XOR, XORI, SRL, SRLI, SRA, SRAI, OR, ORI, AND, and ANDI`. I needed to implement ADDI first since I needed a way to initialize registers with values in the program.<br>

I need to connect Instruction[24:20] to Read_Register to represent "rs2", the second register address. I also need to select between the sign-extended immediate from the previous ADDI instruction or Reg2_Out. This will be controlled by the Control Unit.<br>

![Adding_Wires_for_ADD](https://github.com/user-attachments/assets/b6aa28e4-7236-4bf3-a59c-f0076e70baa7)

In the Control Unit, now I need some logic to control the outputs because, right now, we're just hard-setting these outputs to certain values with no logic. The ALU_Op output will equal the funct3 input ONLY on these specific opcodes:
- 0010011 (ADDI/SLTI/SLTIU/XORI/ETC)
- 0110011 (ADD/SUB/SLL/SLT/SLTU/ETC)

Otherwise, the ALU_Op will be all zeroes...for now. The ALU_Src will only equal funct7[5] only on R-type instructions (Opcode = 0110011). Also, ALU_Src will equal 1 for all B-type instructions (Opcode = 1100011) since branches are comparisons and comparing use subtraction. This also means I will likely have to add input pins to the Control Unit for the ALU flags.<br>

The RegWrite output will only equal 1 for instructions with a destination register field:
- LUI (Opcode = 0110111)
- AUIPC (Opcode = 0010111)
- JAL (Opcode = 1101111)
- JALR (Opcode = 1100111)
- LB/LH/LW/LBU/LHU (Opcode = 0000011)
- ADD/SUB/SLT/ETC (Opcode = 0110011)
- ADDI/SLTI/XORI/ETC (Opcode = 0010011)

The B_Src will only equal 1 for instructions that use an immediate value instead of a secondary register value.
- LUI (Opcode = 0110111)
- AUIPC (Opcode = 0010111)
- JAL (Opcode = 1101111)
- JALR (Opcode = 1100111)
- LB/LH/LW/LBU/LHU (Opcode = 0000011)
- SB/SH/SW (Opcode = 0100011)
- ADDI/SLTI/XORI/ETC (Opcode = 0010011)

![Control_Unit](https://github.com/user-attachments/assets/080e21ca-2c8a-4a94-afd8-70443ee035d1)

This is the completed circuit for the ADD instruction.

![Completed](https://github.com/user-attachments/assets/d2189e28-3aa5-442b-ae57-61103b2f837d)

### Store and Load

Now all of the ALU operations are implemented and the datapath has been set up for them. It's time to implement memory-based instructions (store/load). To implement the store instructions (SB/SBU/SH/SHU/SW), I have to make more adjustments to the Control Unit. The Control Unit now has to output these signals:

- MemSigned: This signals to the Data memory controller to sign extend a loaded value.
	- This signal only goes high only on these load instructions: LB and LH
- MemWrite: This enables the data memory block to store a value.
	- This signal only goes high on store instructions (SW/SH/SB)
- MemRead: This enables the data memory block to read a value.
	- This signal only goes high on load instructions (LW/LH/LHU/LB/LBU)
- Size_Flag: This tells the data memory block if the CPU is storing/loading a byte, a half word, or full word
	- Size_Flag[1]: Since Size_Flag = 11 means invalid, I actually only care about when Size_Flag[1] is zero. Size_Flag[1] is zero only on these instructions: LB, LBU, LH, LHU, SB, and SH.
	- Size_Flag[0]: Since Size_Flag = 11 means invalid, I actually only care about when Size_Flag[0] is zero. Size_Flag[0] is zero only on these instructions: LB, LBU, LW, SB, and SW.

![Control_Unit_Modifications](https://github.com/user-attachments/assets/fd284376-c106-4d99-912a-68a4f9981d9c)

In the top-level circuit, I need to connect the ALU result to the Address port of the data memory since the ALU will add offsets for target address on data memory. Also, I'll connect the new outputs of the control unit to the appropriate ports of the data memory. Since for store instructions, rs2 is the source register that carries the value to store in data memory, I'll connect Reg2_Out to Data_In of the Data Memory block.<br>

![Connecting_to_Data_Memory](https://github.com/user-attachments/assets/57d22cf9-f4f0-44b1-a4db-62a7f7250618)

Because the store instruction now has the immediate bits separated, the CPU needs to control two different immediate sources: one from Instruction[31:20] or Instruction[31:25,11:7]. To select between the two, I'll use a multiplexer and the MemWrite output from the Control Unit will act as the selector since the CPU uses Instruction[31:25,11:7] to generate the immediate only on store instructions.

![Immediate_Source](https://github.com/user-attachments/assets/d1585a44-e2ea-414f-99e3-d75cc9700c63)

For the final piece of the puzzle, now I need to connect Data_Out from the Data Memory block to the Write_Data that is already taken by the ALU Result. I will simply add another multiplexer that will select whether to use the ALU Result or the Data Out from memory. The MemRead output from the Control Unit will act as the selector.

![Connecting_Memory_to_Regfile](https://github.com/user-attachments/assets/55cdf99c-1ad9-4d96-87de-a249eb45809a)

### Conditional Jumps

I have now successfully implemented the load and store commands. We're getting close to a fully working single-cycle CPU. But there's a problem. Up until this point, my programs were running sequentially. I now need to implement branching instructions.<br>

To support branching instructions, the CPU needs to choose between using (PC + 4) or (PC + Sign_Extended_Immediate). In branch instructions, the immediate field is broken up into multiple fields.
- Instruction[31] = Immediate[12]
- Instruction[30:25] = Immediate[10:5]
- Instruction[11:8] = Immediate[4:1]
- Instruction[7] = Immediate[11]

I have to expand the immediate source multiplexer to support 4 sources of immediates:
- 00 = I-Type Immediate = Sign_Ext(Instruction[31:20])
- 01 = S-Type Immediate = Sign_Ext(Instruction[31:25,11:7])
- 10 = B-Type Immediate = Sign_Ext({Instruction[31,7,30:25,11:8],1'b0})
- 11 = Invalid (For this, I'll connect an immediate of 0 as a default but the control unit will be designed to where this case should never happen)

![Adding_Immediate_Source](https://github.com/user-attachments/assets/05737251-37e9-4d39-8ab9-862ccdf845f1)

In the control unit, I already connected the ALU flags (Negative, Zero, Carry, and Overflow) as inputs and I will use these to determine to take a branch or not based on the instruction:
- BEQ: A branch is taken when rs1 = rs2 (Zero = 1)
- BNE: A branch is taken when rs1 =/= rs2 (Zero = 0)
- BLT: A branch is taken when rs1 < rs2 (Negative ⊕ Overflow = 1)
- BGE: A branch is taken when rs1 >= rs2 (Negative ⊙ Overflow = 1)
- BLTU: A branch is taken when rs1 < rs2 (Carry = 0)
- BGEU: A branch is taken when rs1 >= rs2 (Carry = 1)

Also, I made another circuit optimization by replacing the routing for funct3 field to a decoder to make the circuit slightly simpler.<br>

![Control_Unit_Modifications](https://github.com/user-attachments/assets/ec8e2f94-5a38-4042-9ef1-5bb1165f4d93)

With the new BranchFlag output from the Control Unit, I simply just connected that to a mux and added an additional mux to select (PC + 4) or (PC + Immediate).

![Attaching_BranchFlag](https://github.com/user-attachments/assets/ab66bb61-157c-4a3b-a857-73a6c7bb955b)

### Upper Immediate

In the Control Unit, I created two more outputs:
- LUI_Flag
- AUIPC_Flag

![Control_Unit_Modifications](https://github.com/user-attachments/assets/97c1e487-7574-4430-bd51-cccbc644b8e7)

The reason is I may need to create more datapath modifications to accommodate the U-type instructions. For LUI and AUIPC instructions, I need to create an additional immediate source. This immediate source takes Instruction[31:12] and create an immediate at the upper 20 bits and the lower 12 bits are zeroed out. I will create another mux to select between this immediate source or the others. 

![Additional_Immediate_Source](https://github.com/user-attachments/assets/3feb624a-cef9-4521-8802-7fcef78c164a)

After creating another immediate source, I created other mux to determine the A operand of the ALU. One for the PC for the AUIPC instruction. In that instruction, the ALU will calculate (PC + Immediate[31:12]), so I need to put the Program Counter value into A. For the LUI instruction, I don't want the Regfile to output any of the internal register values since the rs1 and rs2 fields are covered by the Immediate[31:12], so it's possible for a non-zero value to be passed into the Read_Register1 input. To counter this, I placed another mux to where if LUI_Flag = 0, the normal Reg1_Out will pass through. If LUI_Flag = 1, a value of zero is passed through since the ALU Result will be (0 + Immediate[31:12]). I don't want a nonzero value added onto the immediate.

![Top-Level-Circuit](https://github.com/user-attachments/assets/711d90c9-8ad1-4674-b2c7-575969fa341d)

### Completing the Base ISA

There are two instructions left to implement: Jump-and-Link (JAL) and Jump-and-Link-Regster (JALR). These instructions unconditionally change the program counter, resulting in a jump. In the Control Unit, I'm going to be lazy and add two outputs for the JAL and JALR AND gates.

![Control_Unit_Modifications](https://github.com/user-attachments/assets/9e0fed9f-1ed5-44fe-bcaf-02cf4b2896d7)

In the top level, I need to add yet another immediate source. This time, whenever a JAL instruction is detected, the immediate generated will be SignExtended{Instruction[31], Instruction[19:12], Instruction[20], Instruction[30:21], 1'b0}. Now that there are branch-type and jump-type instructions, I have to tie the select of the PC Source mux to the JAL and JALR flags now. What I'll do is OR the BranchFlag and JAL_Flag outputs and put that into the select of the MUX.

![Additional_Immediate_Source](https://github.com/user-attachments/assets/8aa2fa9f-0d9f-4c2d-ae15-d95f2150f6bd)

After that, I have to create 3 more MUX.

- Right before the B port of the ALU, I have to select between (Reg2_Out or Immediate) or the constant 4. In JAL instructions, I have to store PC + 4 in the destination register. The AUIPC already forwards the PC value so I'll use that to add PC + 4 from the ALU and place the result into the destination register.
- Right before the Write_Data port of the Regfile, I need to select between the (ALU_Result or Memory_Result) or PC + 4. The reason for this is for JALR, I need to use the ALU to calculate rs1 + immediate for the new PC value.
- Right before the PC_In port of the Regfile, I need to select between (PC + 4) or (PC + Imm). This is probably not the most efficient way to solve this structural dependency issue, but I need to swap between using PC + 4 or PC + Imm from the PC_Adder or the ALU. I hope that the final circuit below will make my intentions a bit clearer.

![Complete_Circuit](https://github.com/user-attachments/assets/148b7726-e3a3-4f12-942d-f5fe1cf46f21)

For this test program, I want to make the program complex enough to test all of the instructions to make sure they still work with the modifications I've made. That also means that I may need to expand the program memory unit to fit more instructions. Yes, I know I could use or write my own assembler, but I'm lazy so I'll use this [instruction encoder](https://luplab.gitlab.io/rvcodecjs/) instead.
```
//Jump to "Main" (PC = PC + 384; PC + 4 --> x0) (JAL x0, 384)
0x000: 0x1800006F
0x004: 0x00000000
0x008: 0x00000000
0x00C: 0x00000000
0x010: 0x00000000
0x014: 0x00000000
0x018: 0x00000000
0x01C: 0x00000000
0x020: 0x00000000
0x024: 0x00000000
0x028: 0x00000000
0x02C: 0x00000000

Test_LUI_ADDI: // This function tests the LUI + ADDI instructions to place 32-bit words into a register
// x5 = 0x599FA000 (LUI x5, 367098)
0x030: 0x599FA2B7

// x5 = 0x599FA2B7 (ADDI x5, x5, 695)
0x034: 0x2B728293

// Return back to call to "Test_LUI_ADDI"; PC + 4 --> x6 (JALR x6, 0(x1))
0x038: 0x00008367
0x03C: 0x00000000

---------------------------------------------------------------------------------------------------------

Test_R_Type: // This function tests: ADD, SUB, SLL, SLT, SLTU, XOR, SRL, SRA, OR, and AND
// x5 = 0xDEADC000 (LUI x5, 912092)
0x040: 0xDEADC2B7

// x5 = x5 - 273 = 0xDEADBEEF (ADDI x5, x5, -273)
0x044: 0xEEF28293

// x6 = 273 (ADDI x6, x0, 273)
0x048: 0x11100313

// x7 = x5 + x6 = 0xDEADC000 (ADD x7, x5, x6)
0x04C: 0x006283B3

// x7 = x7 - x6 = 0xDEADBEEF (SUB x7, x7, x6)
0x050: 0x406383B3

// x5 = 1 (ADDI x5, x0, 1)
0x054: 0x00100293

// x6 = 25 (ADDI x6, x0, 25)
0x058: 0x01900313

// x7 = x5 << x6 = 0x02000000 (SLL x7, x5, x6)
0x05C: 0x006293B3

// x5 = 0xDEADC000 (LUI x5, 912092)
0x060: 0xDEADC2B7

// x5 = x5 - 273 = 0xDEADBEEF (ADDI x5, x5, -273)
0x064: 0xEEF28293

// x6 = 100 (ADDI x6, x0, 100)
0x068: 0x06400313

// x7 = x5 < x6 (Signed) = 1 (SLT x7, x5, x6)
0x06C: 0x0062A3B3

// x7 = x5 < x6 (Unsigned) = 0 (SLTU x7, x5, x6)
0x070: 0x0062B3B3

// x6 = -1 (ADDI x6, x0, -1)
0x074: 0xFFF00313

// x7 = x5 ^ x6 = 0xDEADBEEF ^ 0xFFFFFFFF = 0x21524110 (XOR x7, x5, x6)
0x078: 0x0062C3B3

// x5 = x5 & x7 = 0xDEADBEEF & 0x21524110 = 0 (AND x5, x5, x7)
0x07C: 0x0072F2B3

// x6 = 0x3CC (ADDI x6, x0, 972)
0x080: 0x3CC00313

// x5 = x7 | x6 = 0x21524110 | 0x000003CC = 0x215243DC (OR x5, x7, x6)
0x084: 0x0063E2B3

// x5 = 0x80000000 (LUI x5, 524288)
0x088: 0x800002B7

// x6 = 17 (ADDI x6, x0, 17)
0x08C: 0x01100313

// x7 = x5 >> x6 = 0x80000000 >> 17 = 0x00004000 (SRL x7, x5, x6)
0x090: 0x0062D3B3

// x7 = x5 >> x6 = 0x80000000 >> 17 = 0xFFFFC000 (SRA x7, x5, x6)
0x094: 0x4062D3B3

// Jump back to call to "Test_R_Type"; PC + 4 --> x19 (JALR x19, 0(x1))
0x098: 0x000089E7
0x09C: 0x00000000

---------------------------------------------------------------------------------------------------------

Test_I_Type: // This function tests: ADDI, SLLI, SLTI, SLTIU, XORI, SRLI, SRAI, ORI, and ANDI

// x28 = 50 (ADDI x28, x0, 50)
0x0A0: 0x03200E13

// x28 = x28 - 60 = -10 (ADDI x28, x28, -60)
0x0A4: 0xFC4E0E13

// x29 = 1 (ADDI x29, x0, 1)
0x0A8: 0x00100e93

// x29 = x29 << 16 = 0x00000001 << 16 = 0x00010000 (SLLI x29, x29, 16)
0x0AC: 0x010E9E93

// x30 = -1000 (ADDI x30, x0, -1000)
0x0B0: 0xC1800F13

// x31 = x30 < 1000 (Signed) = 1 (SLTI x31, x30, 1000)
0x0B4: 0x3E8F2F93

// x31 = x30 < 1000 (Unsigned) = 0 (SLTIU x31, x30, 1000)
0x0B8: 0x3E8F3F93

// x31 = x28 ^ -1 = 0xFFFFFFF6 ^ 0xFFFFFFFF = 0x00000009 (XORI x31, x28, -1)
0x0BC: 0xFFFE4F93

// x28 = 0x80000000 (LUI x28, 524288)
0x0C0: 0x80000E37

// x29 = x28 >> 31 = 0x80000000 >> 31 = 0x00000001 (SRLI x29, x28, 31)
0x0C4: 0x01FE5E93

// x29 = x28 >> 31 = 0x80000000 >> 31 = 0xFFFFFFFF (SRAI x29, x28, 31)
0x0C8: 0x41FE5E93

// x30 = 0x12345000 (LUI x30, 74565)
0x0CC: 0x12345F37

// x28 = x30 | 1656 = 0x12345000 | 0x00000678 = 0x12345678 (ORI x28, x30, 1656)
0x0D0: 0x678F6E13

// x29 = x28 & 1453 = 0x12345678 & 0x000005AD = 0x00000428 (ANDI x29, x28, 1453)
0x0D4: 0x5ADE7E93

// Jump back to call to "Test_I_Type"; PC + 4 --> x0 (JALR x0, 0(x1))
0x0D8: 0x00008067
0x0DC: 0x00000000

---------------------------------------------------------------------------------------------------------

Test_Load_Store: // This function tests: SB, SH, SW, LB, LBU, LH, LHU, and LW

// x5 = 77 (ADDI x5, x0, 77)
0x0E0: 0x04D00293

// Mem[x0 + 0] = x5 (SB x5, 0(x0))
0x0E4: 0x00500023

// x6 = -87 = 0xFFFFFFA9 (ADDI x6, x0, -87)
0x0E8: 0xFA900313

// Mem[x0 + 1] = x6 (SB x6, 1(x0))
0x0EC: 0x006000A3

// x5 = x5 << 8 = 0x4D << 8 = 0x00004D00 (SLLI x5, x5, 8)
0x0F0: 0x00829293

// x5 = x5 | 0xF1 = 0x00004DF1 (ORI x5, x5, 241)
0x0F4: 0x0F12E293

// Mem[x0 + 2] = x5 (SH x5, 2(x0))
0x0F8: 0x00501123

// x5 = x5 << 16 = 0x00004DF1 << 16 = 0x4DF10000 (SLLI x5, x5, 16)
0x0FC: 0x01029293

// x5 = x5 | 0x3FA = 0x4DF103FA (ORI x5, x5, 1018)
0x100: 0x3FA2E293

// Mem[x0 + 4] = x5 (SW x5, 4(x0))
0x104: 0x00502223

// x28 = Mem[x0 + 0] = 0x4D (LB x28, 0(x0))
0x108: 0x00000E03

// x28 = Mem[x0 + 1] = 0xFFFFFFA9 = -87 (LB x28, 1(x0))
0x10C: 0x00100E03

// x29 = Mem[x0 + 1] = 0x000000A9 = 169 (LBU x29, 1(x0))
0x110: 0x00104e83

// x30 = Mem[x0 + 2] = 0x00004DF1 (LH x30, 2(x0))
0x114: 0x00201F03

// x31 = Mem[x0 + 2] = 0x00004DF1 (LHU x30, 2(x0))
0x118: 0x00205F03

// x28 = Mem[x0 + 4] = 0x4DF103FA (LW x28, 4(x0))
0x11C: 0x00402E03

// Jump back to call to "Test_Load_Store"; PC + 4 --> x0 (JALR x0, 0(x1))
0x120: 0x00008067
0x124: 0x00000000
0x128: 0x00000000
0x12C: 0x00000000

---------------------------------------------------------------------------------------------------------

Test_Branching: // This function tests: BEQ, BNE, BLT, BGE, BLTU, BGEU

// x5 = -1 (ADDI x5, x0, -1)
0x130: 0xFFF00293

// x6 = 10 (ADDI x6, x0, 10)
0x134: 0x00A00313

// x5 = x5 + 1 (ADDI x5, x5, 1)
0x138: 0x00128293

// Branch back 1 instruction if x5 = x0 (BEQ x5, x0 -4)
0x13C: 0xFE028EE3

// Branch back 2 instructions if x5 =/= x6 (BNE x5, x6, -8)
0x140: 0xFE629CE3

// x6 = x6 + 10 (ADDI x6, x6, 10)
0x144: 0x00A30313

// x5 = x5 + 1 (ADDI x5, x5, 1)
0x148: 0x00128293

// Branch back 1 instruction if x5 < x6 (BLT x5, x6, -4)
0x14C: 0xFE62CEE3

// x6 = x6 - 10 (ADDI x6, x6, -10)
0x150: 0xFF630313

// x5 = x5 - 1 (ADDI x5, x5, -1)
0x154: 0xFFF28293

// Branch back 1 instruction if x5 >= x6 (BGE x5, x6, -4)
0x158: 0xFE62DEE3

// x5 = 5 (ADDI x5, x0, 5)
0x15C: 0x00500293

// x6 = -5 (ADDI x6, x0, -5)
0x160: 0xFFB00313

// x5 = x5 - 1 (ADDI x5, x5, -1)
0x164: 0xFFF28293

// Branch back 1 instruction if x5 < x6 (Unsigned) (BLTU x5, x6, -4)
0x168: 0xFE62EEE3

// x5 = -5 (ADDI x5, x0, -5)
0x16C: 0xFFB00293

// x6 = 5 (ADDI x6, x0, 5)
0x170: 0x00500313

// x5 = x5 + 1 (ADDI x5, x5, 1)
0x174: 0x00128293

// Branch back 1 instruction if x5 >= x6 (Unsigned) (BGEU x5, x6, -4)
0x178: 0xFE62FEE3

// Jump back to call to "Test_Branching"; PC + 4 --> x0 (JALR x0, 0(x1))
0x17C: 0x00008067

---------------------------------------------------------------------------------------------------------

Main: 

// Jump to "Test_LUI_ADDI" (PC = PC + (-336); PC + 4 --> x1) (JAL x1, -336)
0x180: 0xEB1FF0EF

// Jump to "Test_R_Type" (PC = PC + (-324); PC + 4 --> x1) (JAL x1, -324)
0x184: 0xEBDFF0EF

// Jump to "Test_I_Type" (PC = PC + (-232); PC + 4 --> x1) (JAL x1, -232)
0x188: 0xF19FF0EF

// Jump to "Test_Load_Store" (PC = PC + (-172); PC + 4 --> x1) (JAL x1, -172)
0x18C: 0xF55FF0EF

// Jump to "Test_Branching" (PC = PC + (-96); PC + 4 --> x1) (JAL x1, -96)
0x190: 0xFA1FF0EF

// To indicate completion, x1 = -1 = 0xFFFFFFFF
0x194: 0xFFF00093 // ADDI x1, x0, -1
0x198: 0x00069117 // AUIPC x2, 105 --> x2 = 0x00000198 + 0x00069000
0x19C: 0x00000013 // ADDI x0, x0, 0
0x1A0: 0xFE000EE3 // BEQ x0, x0, -4 (Never ending loop)
```

We now have a complete base CPU that utilizes the RV32I architecture. Yes, I am aware that my architecture leaves much to be desired and there is much room for improvement. The first step beyond this design is to extend the architecture to support 64 bits since Logisim is capable of handling 64 bit data for the memory elements.

# Part II: Extending RV32I (RV64I)

Just for fun, I want to extend my 32-bit CPU into a 64-bit one and design it to accommodate the RV64I ISA. According to the released spec, RV64I widens XLEN (register data length) to 64 bits. The instructions are still all 32 bits, which makes things easy for me to port over my design. There are, however, some extra instructions and changes I need to make:

- ADDIW: Adds the sign-extended 12-bit immediate to rs1 and produces a 32-bit result, ignoring overflow. Basically, the result's upper 32 bits will be zeroed out.
- ADDW/SUBW: Adds or subtracts rs1 and rs2's 32-bit values and produce a 32-bit result, ignoring overflows.
- SLLI/SRLI/SRAI: Instruction[25] is now used as shamt[5]. In RV32I, that bit was zero since the shift amount (shamt) field was only 5 bits. For RV64I, it's 6 bits. 
- SLLIW/SRLIW/SRAIW: Uses the original RV32I instruction where the shamt field is limited to 5 bits. Instruction[25] is reserved (zeroed out) and whatever the result from these instructions are will have their upper 32 bits zeroed out for a proper 32-bit.
- LD loads a 64-bit value to rd.
- LW loads a 32-bit value from memory and sign-extends the value to 64-bits. `LWU` instruction is added to not sign extend the result to 64-bits. 

## Upgrading the Regfile

First thing I need to do to upgrade my CPU to 64 bits is to change the internal registers in the Internal_Registers block. All I did was change everything from 32 bits to 64 bit lengths.

![Upgrading_Regfile](https://github.com/user-attachments/assets/d0eadb54-3245-4311-9f3d-70e5c23399b1)

## Upgrading the Program Memory

![Upgrading_Program_Memory](https://github.com/user-attachments/assets/8b824b08-491e-4f42-acca-3551bf3f8d57)

## Upgrading the Data Memory

I need to make some slight changes to the RAM block of my data memory unit since we're now adding additional parameters to how we load and store data.
- Store/Load Byte
   - Stores/Loads 8 bits (Sign extend value when loading)
- Store/Load Byte (Unsigned)
   - Stores/Loads 8 bits (Treats value as unsigned)
- Store/Load Half Word
   - Stores/Loads 16 bits (Sign extend value when loading)
- Store/Load Half Word (Unsigned)
   - Stores/Loads 16 bits (Treats value as unsigned)
- Store/Load Word
   - Stores/Loads 32 bits (Sign extend value when loading)
- Store/Load Word (Unsigned)
   - Stores/Loads 32 bits (Treats value as unsigned)
- Store/Load Long Word
   - Stores/Loads 64 bits

### RAM Block

In my RAM block, I conveniently have a Size Flag code that was reserved as "Invalid". I can use this to designate "Store/Load Long Word", which will load or store 64 bit long words.

![Upgrading_RAM_Block](https://github.com/user-attachments/assets/bd5d130c-9e82-4741-b85f-0a50b8809396)

### Data Memory Circuit

After upgrading the RAM block, upgrading the outer Data Memory block is simple.

![Upgrading_Data_Memory](https://github.com/user-attachments/assets/e203eaec-d9e7-402e-808e-c2033aeba422)

## Upgrading the ALU

Upgrading the ALU requires a few changes.

### Adder

I need to add 8 more CLA4 blocks to create a CLA64 block.

![Upgrading_CLA](https://github.com/user-attachments/assets/6bf7d8ee-edbc-4cc8-9197-b7169ab73048)

After upgrading the ALU Adder, upgrading the ALU is simple. I also wanted to rename the "ALU_Src" input to "Negate" to make it more obvious of what it does.

![Upgrading_ALU](https://github.com/user-attachments/assets/6d6a996d-e975-4d27-8582-d4c1ac68aaa2)

## Upgrading the Control Unit

To upgrade the control unit, I want to completely overhaul the control unit. Credit to [sarvel](https://sarvel.xyz/) for bringing this to my attention, but it is more realistic for me to implement the control unit / instruction decoding process via ROM than hardwiring combinational logic. I will save the ROM data contents as `Microcode`. I will also add additional outputs. The WordFlag signals that a "word instruction" is being executed, which means the upper 32-bits are ignored. The valid signals that a valid instruction is detected. This may be changed later, but to exercise a slight bit of foresight, I want the branch to be determined outside of the control unit / instruction decoder to be more "pipeline-friendly". 

![Control_Unit_ROM](https://github.com/user-attachments/assets/dee04341-4e5e-4c96-9ae3-817ab5a62d21)

### Microcode Table
| **Instruction** 	| **funct7[5]** 	| **funct3** 	| **Opcode** 	| **ROM Address** 	| **Valid** 	| **WordFlag** 	| **JALR** 	| **JAL** 	| **AUIPC** 	| **LUI** 	| **BGEU** 	| **BLTU** 	| **BGE** 	| **BLT** 	| **BNE** 	| **BEQ** 	| **MemSize** 	| **MemRead** 	| **MemWrite** 	| **MemSigned** 	| **B_Src** 	| **RegWrite** 	| **Negate** 	| **ALU_Op** 	| **Hexadecimal Control Code** 	|
|-----------------	|---------------	|------------	|------------	|-----------------	|-----------	|--------------	|----------	|---------	|-----------	|---------	|----------	|----------	|---------	|---------	|---------	|---------	|-------------	|-------------	|--------------	|---------------	|-----------	|--------------	|------------	|------------	|------------------------------	|
| LUI             	| 0             	| 000        	| 0110111    	| 0x037           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 1             	| 000        	| 0110111    	| 0x0B7           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 0             	| 001        	| 0110111    	| 0x137           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 1             	| 001        	| 0110111    	| 0x1B7           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 0             	| 010        	| 0110111    	| 0x237           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 1             	| 010        	| 0110111    	| 0x2B7           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 0             	| 011        	| 0110111    	| 0x337           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 1             	| 011        	| 0110111    	| 0x3B7           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 0             	| 100        	| 0110111    	| 0x437           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 1             	| 100        	| 0110111    	| 0x4B7           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 0             	| 101        	| 0110111    	| 0x537           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 1             	| 101        	| 0110111    	| 0x5B7           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 0             	| 110        	| 0110111    	| 0x637           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 1             	| 110        	| 0110111    	| 0x6B7           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 0             	| 111        	| 0110111    	| 0x737           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
|                 	| 1             	| 111        	| 0110111    	| 0x7B7           	| 1         	| 0            	| 0        	| 0       	| 0         	| 1       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x420030                     	|
| AUIPC           	| 0             	| 000        	| 0010111    	| 0x017           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 1             	| 000        	| 0010111    	| 0x097           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 0             	| 001        	| 0010111    	| 0x117           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 1             	| 001        	| 0010111    	| 0x197           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 0             	| 010        	| 0010111    	| 0x217           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 1             	| 010        	| 0010111    	| 0x297           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 0             	| 011        	| 0010111    	| 0x317           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 1             	| 011        	| 0010111    	| 0x397           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 0             	| 100        	| 0010111    	| 0x417           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 1             	| 100        	| 0010111    	| 0x497           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 0             	| 101        	| 0010111    	| 0x517           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 1             	| 101        	| 0010111    	| 0x597           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 0             	| 110        	| 0010111    	| 0x617           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 1             	| 110        	| 0010111    	| 0x697           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 0             	| 111        	| 0010111    	| 0x717           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
|                 	| 1             	| 111        	| 0010111    	| 0x797           	| 1         	| 0            	| 0        	| 0       	| 1         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x440030                     	|
| JAL             	| 0             	| 000        	| 1101111    	| 0x06F           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 1             	| 000        	| 1101111    	| 0x0EF           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 0             	| 001        	| 1101111    	| 0x16F           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 1             	| 001        	| 1101111    	| 0x1EF           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 0             	| 010        	| 1101111    	| 0x26F           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 1             	| 010        	| 1101111    	| 0x2EF           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 0             	| 011        	| 1101111    	| 0x36F           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 1             	| 011        	| 1101111    	| 0x3EF           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 0             	| 100        	| 1101111    	| 0x46F           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 1             	| 100        	| 1101111    	| 0x4EF           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 0             	| 101        	| 1101111    	| 0x56F           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 1             	| 101        	| 1101111    	| 0x5EF           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 0             	| 110        	| 1101111    	| 0x66F           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 1             	| 110        	| 1101111    	| 0x6EF           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 0             	| 111        	| 1101111    	| 0x76F           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
|                 	| 1             	| 111        	| 1101111    	| 0x7EF           	| 1         	| 0            	| 0        	| 1       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x480030                     	|
| JALR            	| 0             	| 000        	| 1100111    	| 0x067           	| 1         	| 0            	| 1        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x500030                     	|
|                 	| 1             	| 000        	| 1100111    	| 0x467           	| 1         	| 0            	| 1        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x500030                     	|
| BEQ             	| 0             	| 000        	| 1100011    	| 0x063           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 1       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x400808                     	|
|                 	| 1             	| 000        	| 1100011    	| 0x463           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 1       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x400808                     	|
| BNE             	| 0             	| 001        	| 1100011    	| 0x0E3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 1       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x401008                     	|
|                 	| 1             	| 001        	| 1100011    	| 0x4E3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 1       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x401008                     	|
| BLT             	| 0             	| 100        	| 1100011    	| 0x263           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 1       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x402008                     	|
|                 	| 1             	| 100        	| 1100011    	| 0x663           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 1       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x402008                     	|
| BGE             	| 0             	| 101        	| 1100011    	| 0x2E3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 1       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x404008                     	|
|                 	| 1             	| 101        	| 1100011    	| 0x6E3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 1       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x404008                     	|
| BLTU            	| 0             	| 110        	| 1100011    	| 0x363           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 1        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x408008                     	|
|                 	| 1             	| 110        	| 1100011    	| 0x763           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 1        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x408008                     	|
| BGEU            	| 0             	| 111        	| 1100011    	| 0x3E3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 1        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x410008                     	|
|                 	| 1             	| 111        	| 1100011    	| 0x7E3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 1        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 0            	| 1          	| 000        	| 0x410008                     	|
| LB              	| 0             	| 000        	| 0000011    	| 0x003           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 1           	| 0            	| 1             	| 1         	| 1            	| 0          	| 000        	| 0x400170                     	|
|                 	| 1             	| 000        	| 0000011    	| 0x403           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 1           	| 0            	| 1             	| 1         	| 1            	| 0          	| 000        	| 0x400170                     	|
| LBU             	| 0             	| 100        	| 0000011    	| 0x203           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 1           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x400130                     	|
|                 	| 1             	| 100        	| 0000011    	| 0x603           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 1           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x400130                     	|
| LH              	| 0             	| 001        	| 0000011    	| 0x083           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 01          	| 1           	| 0            	| 1             	| 1         	| 1            	| 0          	| 000        	| 0x400370                     	|
|                 	| 1             	| 001        	| 0000011    	| 0x483           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 01          	| 1           	| 0            	| 1             	| 1         	| 1            	| 0          	| 000        	| 0x400370                     	|
| LHU             	| 0             	| 101        	| 0000011    	| 0x283           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 01          	| 1           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x400330                     	|
|                 	| 1             	| 101        	| 0000011    	| 0x683           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 01          	| 1           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x400330                     	|
| LW              	| 0             	| 010        	| 0000011    	| 0x103           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 10          	| 1           	| 0            	| 1             	| 1         	| 1            	| 0          	| 000        	| 0x400570                     	|
|                 	| 1             	| 010        	| 0000011    	| 0x503           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 10          	| 1           	| 0            	| 1             	| 1         	| 1            	| 0          	| 000        	| 0x400570                     	|
| LWU             	| 0             	| 110        	| 0000011    	| 0x303           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 10          	| 1           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x400530                     	|
|                 	| 1             	| 110        	| 0000011    	| 0x703           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 10          	| 1           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x400530                     	|
| LD              	| 0             	| 011        	| 0000011    	| 0x183           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 11          	| 1           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x400730                     	|
|                 	| 1             	| 011        	| 0000011    	| 0x583           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 11          	| 1           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x400730                     	|
| SB              	| 0             	| 000        	| 0100011    	| 0x023           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 1            	| 0             	| 1         	| 0            	| 0          	| 000        	| 0x4000A0                     	|
|                 	| 1             	| 000        	| 0100011    	| 0x423           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 1            	| 0             	| 1         	| 0            	| 0          	| 000        	| 0x4000A0                     	|
| SH              	| 0             	| 001        	| 0100011    	| 0x0A3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 01          	| 0           	| 1            	| 0             	| 1         	| 0            	| 0          	| 000        	| 0x4002A0                     	|
|                 	| 1             	| 001        	| 0100011    	| 0x4A3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 01          	| 0           	| 1            	| 0             	| 1         	| 0            	| 0          	| 000        	| 0x4002A0                     	|
| SW              	| 0             	| 010        	| 0100011    	| 0x123           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 10          	| 0           	| 1            	| 0             	| 1         	| 0            	| 0          	| 000        	| 0x4004A0                     	|
|                 	| 1             	| 010        	| 0100011    	| 0x523           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 10          	| 0           	| 1            	| 0             	| 1         	| 0            	| 0          	| 000        	| 0x4004A0                     	|
| SD              	| 0             	| 011        	| 0100011    	| 0x1A3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 11          	| 0           	| 1            	| 0             	| 1         	| 0            	| 0          	| 000        	| 0x4006A0                     	|
|                 	| 1             	| 011        	| 0100011    	| 0x5A3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 11          	| 0           	| 1            	| 0             	| 1         	| 0            	| 0          	| 000        	| 0x4006A0                     	|
| ADDI            	| 0             	| 000        	| 0010011    	| 0x013           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x400030                     	|
|                 	| 1             	| 000        	| 0010011    	| 0x413           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x400030                     	|
| ADDIW           	| 0             	| 000        	| 0011011    	| 0x01B           	| 1         	| 1            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x600030                     	|
|                 	| 1             	| 000        	| 0011011    	| 0x41B           	| 1         	| 1            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 000        	| 0x600030                     	|
| SLLI            	| 0             	| 001        	| 0010011    	| 0x093           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 001        	| 0x400031                     	|
| SLLIW           	| 0             	| 001        	| 0011011    	| 0x09B           	| 1         	| 1            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 001        	| 0x600031                     	|
| SLTI            	| 0             	| 010        	| 0010011    	| 0x113           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 1          	| 010        	| 0x40003A                     	|
|                 	| 1             	| 010        	| 0010011    	| 0x513           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 1          	| 010        	| 0x40003A                     	|
| SLTIU           	| 0             	| 011        	| 0010011    	| 0x193           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 1          	| 011        	| 0x40003B                     	|
|                 	| 1             	| 011        	| 0010011    	| 0x593           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 1          	| 011        	| 0x40003B                     	|
| XORI            	| 0             	| 100        	| 0010011    	| 0x213           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 100        	| 0x400034                     	|
|                 	| 1             	| 100        	| 0010011    	| 0x613           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 100        	| 0x400034                     	|
| SRLI            	| 0             	| 101        	| 0010011    	| 0x293           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 101        	| 0x400035                     	|
| SRLIW           	| 0             	| 101        	| 0011011    	| 0x29B           	| 1         	| 1            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 101        	| 0x600035                     	|
| SRAI            	| 1             	| 101        	| 0010011    	| 0x693           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 1          	| 101        	| 0x40003D                     	|
| SRAIW           	| 1             	| 101        	| 0011011    	| 0x69B           	| 1         	| 1            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 1          	| 101        	| 0x60003D                     	|
| ORI             	| 0             	| 110        	| 0010011    	| 0x313           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 110        	| 0x400036                     	|
|                 	| 1             	| 110        	| 0010011    	| 0x713           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 110        	| 0x400036                     	|
| ANDI            	| 0             	| 111        	| 0010011    	| 0x393           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 111        	| 0x400037                     	|
|                 	| 1             	| 111        	| 0010011    	| 0x793           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 1         	| 1            	| 0          	| 111        	| 0x400037                     	|
| ADD             	| 0             	| 000        	| 0110011    	| 0x033           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 0          	| 000        	| 0x400010                     	|
| ADDW            	| 0             	| 000        	| 0111011    	| 0x03B           	| 1         	| 1            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 0          	| 000        	| 0x600010                     	|
| SUB             	| 1             	| 000        	| 0110011    	| 0x433           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 1          	| 000        	| 0x400018                     	|
| SUBW            	| 1             	| 000        	| 0111011    	| 0x43B           	| 1         	| 1            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 1          	| 000        	| 0x600018                     	|
| SLL             	| 0             	| 001        	| 0110011    	| 0x0B3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 0          	| 001        	| 0x400011                     	|
| SLLW            	| 0             	| 001        	| 0111011    	| 0x0BB           	| 1         	| 1            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 0          	| 001        	| 0x600011                     	|
| SLT             	| 0             	| 010        	| 0110011    	| 0x133           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 1          	| 010        	| 0x40001A                     	|
| SLTU            	| 0             	| 011        	| 0110011    	| 0x1B3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 1          	| 011        	| 0x40001B                     	|
| XOR             	| 0             	| 100        	| 0110011    	| 0x233           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 0          	| 100        	| 0x400014                     	|
| SRL             	| 0             	| 101        	| 0110011    	| 0x2B3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 0          	| 101        	| 0x400015                     	|
| SRLW            	| 0             	| 101        	| 0111011    	| 0x2BB           	| 1         	| 1            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 0          	| 101        	| 0x600015                     	|
| SRA             	| 1             	| 101        	| 0110011    	| 0x6B3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 1          	| 101        	| 0x40001D                     	|
| SRAW            	| 1             	| 101        	| 0111011    	| 0x6BB           	| 1         	| 1            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 1          	| 101        	| 0x60001D                     	|
| OR              	| 0             	| 110        	| 0110011    	| 0x333           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 0          	| 110        	| 0x400016                     	|
| AND             	| 0             	| 111        	| 0110011    	| 0x3B3           	| 1         	| 0            	| 0        	| 0       	| 0         	| 0       	| 0        	| 0        	| 0       	| 0       	| 0       	| 0       	| 00          	| 0           	| 0            	| 0             	| 0         	| 1            	| 0          	| 111        	| 0x400017                     	|

### ALU Adjustments

For simplicity, I'm changing my data paths slightly. I'll throw the WordFlag into the ALU so that when it makes calculations, it will ignore the upper 32 bits from the operands and the result.

![ALU_Adjustments](https://github.com/user-attachments/assets/60b1999a-3fee-4c36-af74-dfcf21fde2f7)
![Datapath_Adjustments](https://github.com/user-attachments/assets/7727a99f-27c2-4d68-a1e2-2ae489afb610)

### Adjusting the Program Code

Because there are some added instructions and XLEN now equals 64, there is some slight adjustment to the sample program I created.

```
//Jump to "Main" (PC = PC + 768; PC + 8 --> x0) (JAL x0, 768)
0x0000: 0x000000003000006F
0x0008: 0x0000000000000000

Test_LUI_ADDI_ADDIW: // This function tests the LUI + ADDI + ADDIW instructions to place 32-bit words into a register
// x5 = 0xFFFFFFFF80000000 (LUI x5, -524288)
0x0010: 0x00000000800002B7

// x5 = 0xFFFFFFFF7FFFFFFF (ADDI x5, x5, -1)
0x0018: 0x00000000FFF28293

// x5 = 0x000000007FFFFFFF (ADDIW x5, x5, 0)
0x0020: 0x000000000002829B

// Return back to call to "Test_LUI_ADDI"; PC + 8 --> x6 (JALR x6, 0(x1))
0x0028: 0x0000000000008367

---------------------------------------------------------------------------------------------------------

Test_R_Type: // This function tests: ADD, ADDW, SUB, SUBW, SLL, SLLW, SLT, SLTU, XOR, SRL, SRLW, SRA, SRAW, OR, and AND
// x5 = 0xFFFFFFFFDEADC000 (LUI x5, 912092)
0x0030: 0x00000000DEADC2B7

// x5 = x5 - 273 = 0xFFFFFFFFDEADBEEF (ADDI x5, x5, -273)
0x0038: 0x00000000EEF28293

// x5 = x5 << 28 = 0xFDEADBEEF0000000 (SLLI x5, x5, 28)
0x0040: 0x0000000001C29293

// x6 = 0x000000000321F000 (LUI x6, 12831)
0x0048: 0x000000000321F337

// x6 = x6 + 1964 = 0x000000000321F7AC (ADDI x6, x6, 1964)
0x0050: 0x000000007AC30313

// x7 = x5 + x6 = 0xFDEADBEEF321F7AC (ADD x7, x5, x6)
0x0058: 0x00000000006283B3

// x7 = x7 - x6 = 0xFDEADBEEF0000000 (SUB x7, x7, x6)
0x0060: 0x00000000406383B3

// x7 = x5 + x6 (32 bit) = 0xFFFFFFFFF321F7AC (ADDW x7, x5, x6)
0x0068: 0x00000000006283BB

// x7 = x5 - x6 (32 bit) = 0xFFFFFFFFECDE0854 (SUBW x7, x5, x6)
0x0070: 0x00000000406283BB

// x5 = 0x000000004AC11000 (LUI x5, 306193)
0x0078: 0x000000004AC112B7

// x6 = 12 (ADDI x6, x0, 12)
0x0080: 0x0000000000C00313

// x7 = x5 << x6 = 0x000000004AC11000 << 12 = 0x000004AC11000000 (SLL x7, x5, x6)
0x0088: 0x00000000006293B3

// x7 = x5 << x6 (32 bit) = 0x0000000011000000 (SLLW x7, x5, x6)
0x0090: 0x00000000006293BB

// x5 = -10 (ADDIW x5, x0, -10)
0x0098: 0x00000000FF60029B

// x6 = 10 (ADDIW x6, x0, 10)
0x00A0: 0x0000000000A0031B

// x7 = x5 < x6 = 1 (SLT x7, x5, x6)
0x00A8: 0x000000000062A3B3

// x7 = x5 < x6 = 0 (SLTU x7, x5, x6)
0x00B0: 0x000000000062B3B3

// x7 = x5 ^ x6 = 0xFFFFFFFFFFFFFFF6 ^ 0x000000000000000A = 0xFFFFFFFFFFFFFFFC (XOR x7, x5, x6)
0x00B8: 0x000000000062C3B3

// x7 = x5 | x6 = 0xFFFFFFFFFFFFFFFE (OR x7, x5, x6)
0x00C0: 0x000000000062E3B3

// x7 = x5 & x6 = 0x0000000000000002 (AND x7, x5, x6)
0x00C8: 0x000000000062F3B3

// x5 = 1 (ADDI x5, x0, 1)
0x00D0: 0x0000000000100293

// x6 = 32 (ADDI x6, x0, 32)
0x00D8: 0x0000000002000313

// x5 = x5 << x6 = 0x0000000100000000 (SLL x5, x5, x6)
0x00E0: 0x00000000006292B3

// x5 = x5 + 1 = 0x0000000100000001 (ADDI x5, x5, 1)
0x00E8: 0x0000000000128293

// x6 = 31 (ADDI x6, x0, 31)
0x00F0: 0x0000000001F00313

// x5 = x5 << x6 = 0x8000000080000000 (SLL x5, x5, x6)
0x00F8: 0x00000000006292B3

// x7 = x5 >> x6 = 0x0000000100000001 (SRL x7, x5, x6)
0x0100: 0x000000000062D3B3

// x7 = x5 >> x6 = 0x0000000000000001 (SRLW x7, x5, x6)
0x0108: 0x000000000062D3BB

// x7 = x5 >> x6 = 0xFFFFFFFF00000001 (SRA x7, x5, x6)
0x0110: 0x000000004062D3B3

// x7 = x5 >> x6 = 0xFFFFFFFFFFFFFFFF (SRAW x7, x5, x6)
0x0118: 0x000000004062D3BB

// Jump back to call to "Test_R_Type"; PC + 8 --> x19 (JALR x19, 0(x1))
0x0120: 0x00000000000089E7
0x0128: 0x0000000000000000

---------------------------------------------------------------------------------------------------------

Test_I_Type: // This function tests: ADDI, ADDIW, SLLI, SLLIW, SLTI, SLTIU, XORI, SRLI, SRLIW, SRAI, SRAIW, ORI, and ANDI

// x28 = 1 = 0x000000000000001 (ADDI x28, x0, 1)
0x0130: 0x0000000000100E13

// x28 = x28 << 32 = 0x0000000100000000 (SLLI x28, x28, 32)
0x0138: 0x00000000020E1E13

// x28 = x28 + 1 = 0x0000000100000001 (ADDI x28, x28, 1)
0x0140: 0x00000000001E0E13

// x28 = x28 + 1 (32 bit) = 0x0000000000000002 (ADDIW x28, x28, 1)
0x0148: 0x00000000001E0E1B

// x28 = x28 << 32 = 0x0000000200000000 (SLLI x28, x28, 32)
0x0150: 0x00000000020E1E13

// x28 = x28 + 1 = 0x0000000200000001 (ADDI x28, x28, 1)
0x0158: 0x00000000001E0E13

// x28 = x28 << 1 (32 bit) = 0x0000000000000002 (SLLIW x28, x28, 1)
0x0160: 0x00000000001E1E1B

// x28 = x28 << 31 = 0x0000000100000000 (SLLI x28, x28, 31)
0x0168: 0x0000000001FE1E13

// x28 = x28 + 1 = 0x0000000100000001 (ADDI x28, x28, 1)
0x0170: 0x00000000001E0E13

// x28 = x28 << 31 = 0x8000000080000000 (SLLI x28, x28, 31)
0x0178: 0x0000000001FE1E13

// x29 = x28 >> 3 = 0x1000000010000000 (SRLI x29, x28, 3)
0x0180: 0x00000000003E5E93

// x29 = x28 >> 3 (32 bit) = 0x0000000010000000 (SRLIW x29, x28, 3)
0x0188: 0x00000000003E5E9B

// x29 = x28 >> 3 = 0xF000000010000000 (SRAI x29, x28, 3)
0x0190: 0x00000000403E5E93

// x29 = x28 >> 3 (32 bit) = 0xFFFFFFFFF0000000 (SRAIW x29, x28, 3)
0x0198: 0x00000000403E5E9B

// x28 = -5 (ADDIW x28, x0, -5)
0x01A0: 0x00000000FFB00E1B

// x29 = x28 < 5 = 1 (SLTI x29, x28, 5)
0x01A8: 0x00000000005E2E93

// x29 = x28 < 5 (Unsigned) = 0 (SLTIU x29, x28, 5)
0x01B0: 0x00000000005E3E93

// x29 = x28 ^ -2048 = 0xFFFFFFFFFFFFFFFB ^ 0xFFFFFFFFFFFFF800 = 0x00000000000007FB (XORI x29, x28, -2048)
0x01B8: 0x00000000800E4E93

// x29 = x28 | -2048 = 0xFFFFFFFFFFFFFFFB | 0xFFFFFFFFFFFFF800 = 0xFFFFFFFFFFFFFFFB (ORI x29, x28, -2048)
0x01C0: 0x00000000800E6E93

// x29 = x28 & 1452 = 0xFFFFFFFFFFFFFFFB & 0x00000000000005AC = 0x00000000000005A8 (ANDI x29, x28, 1452)
0x01C8: 0x000000005ACE7E93

// Jump back to call to "Test_I_Type"; PC + 8 --> x0 (JALR x0, 0(x1))
0x01D0: 0x0000000000008067
0x01D8: 0x0000000000000000

---------------------------------------------------------------------------------------------------------

Test_Load_Store: // This function tests: SB, SH, SW, SD, LB, LBU, LH, LHU, LW, LWU, and LD

// x5 = 0xFFFFFFFFDEADC000 (LUI x5, 912092)
0x01E0: 0x00000000DEADC2B7

// x5 = x5 - 273 = 0xFFFFFFFFDEADBEEF (ADDI x5, x5, -273)
0x01E8: 0x00000000EEF28293

// x6 = 0 (ADDI x6, x0, 0)
0x01F0: 0x0000000000000313

// Mem[x6 + 0] = x5 (Byte) = 0xEF (SB x5, 0(x6))
0x01F8: 0x0000000000530023

// Mem[x6 + 8] = x5 (Half Word) = 0xBEEF (SH x5, 8(x6))
0x0200: 0x0000000000531423

// Mem[x6 + 16] = x5 (Word) = 0xDEADBEEF (SW x5, 16(x6))
0x0208: 0x0000000000532823

// Mem[x6 + 24] = x5 (Double Word) = 0xFFFFFFFFDEADBEEF (SD x5, 24(x6))
0x0210: 0x0000000000533C23

// x7 = Mem[x6 + 0] (Signed Byte) = 0xFFFFFFFFFFFFFFEF (LB x7, 0(x6))
0x0218: 0x0000000000030383

// x7 = Mem[x6 + 0] (Unsigned Byte) = 0x00000000000000EF (LBU x7, 0(x6))
0x0220: 0x0000000000034383

// x7 = Mem[x6 + 8] (Signed Halfword) = 0xFFFFFFFFFFFFBEEF (LH x7, 8(x6))
0x0228: 0x0000000000831383

// x7 = Mem[x6 + 8] (Unsigned Halfword) = 0x000000000000BEEF (LHU x7, 8(x6))
0x0230: 0x0000000000835383

// x7 = Mem[x6 + 16] (Signed Word) = 0xFFFFFFFFDEADBEEF (LW x7, 16(x6))
0x0238: 0x0000000001032383

// x7 = Mem[x6 + 16] (Unsigned Word) = 0x00000000DEADBEEF (LWU x7, 16(x6))
0x0240: 0x0000000001036383

// x7 = Mem[x6 + 24] (Double Word) = 0xFFFFFFFFDEADBEEF (LD x7, 24(x6))
0x0248: 0x0000000001833383

// Jump back to call to "Test_Load_Store"; PC + 8 --> x0 (JALR x0, 0(x1))
0x0250: 0x0000000000008067
0x0258: 0x0000000000000000

---------------------------------------------------------------------------------------------------------

Test_Branching: // This function tests: BEQ, BNE, BLT, BGE, BLTU, BGEU

// x5 = -1 (ADDI x5, x0, -1)
0x0260: 0x00000000FFF00293

// x6 = 10 (ADDI x6, x0, 10)
0x0268: 0x0000000000A00313

// x5 = x5 + 1 (ADDI x5, x5, 1)
0x0270: 0x0000000000128293

// Branch back 1 instruction if x5 = x0 (BEQ x5, x0 -8)
0x0278: 0x00000000FE028CE3

// Branch back 2 instructions if x5 =/= x6 (BNE x5, x6, -16)
0x0280: 0x00000000FE6298E3

// x6 = x6 + 10 (ADDI x6, x6, 10)
0x0288: 0x0000000000A30313

// x5 = x5 + 1 (ADDI x5, x5, 1)
0x0290: 0x0000000000128293

// Branch back 1 instruction if x5 < x6 (BLT x5, x6, -8)
0x0298: 0x00000000FE62CCE3

// x6 = x6 - 10 (ADDI x6, x6, -10)
0x02A0: 0x00000000FF630313

// x5 = x5 - 1 (ADDI x5, x5, -1)
0x02A8: 0x00000000FFF28293

// Branch back 1 instruction if x5 >= x6 (BGE x5, x6, -8)
0x02B0: 0x00000000FE62DCE3

// x5 = 5 (ADDI x5, x0, 5)
0x02B8: 0x0000000000500293

// x6 = -5 (ADDI x6, x0, -5)
0x02C0: 0x00000000FFB00313

// x5 = x5 - 1 (ADDI x5, x5, -1)
0x02C8: 0x00000000FFF28293

// Branch back 1 instruction if x5 < x6 (Unsigned) (BLTU x5, x6, -8)
0x02D0: 0x00000000FE62ECE3

// x5 = -5 (ADDI x5, x0, -5)
0x02D8: 0x00000000FFB00293

// x6 = 5 (ADDI x6, x0, 5)
0x02E0: 0x0000000000500313

// x5 = x5 + 1 (ADDI x5, x5, 1)
0x02E8: 0x0000000000128293

// Branch back 1 instruction if x5 >= x6 (Unsigned) (BGEU x5, x6, -8)
0x02F0: 0x00000000FE62FCE3

// Jump back to call to "Test_Branching"; PC + 8 --> x0 (JALR x0, 0(x1))
0x02F8: 0x0000000000008067

---------------------------------------------------------------------------------------------------------

Main: 

// Jump to "Test_LUI_ADDI" (PC = PC + (-752); PC + 8 --> x1) (JAL x1, -752)
0x0300: 0x00000000D11FF0EF

// Jump to "Test_R_Type" (PC = PC + (-728); PC + 8 --> x1) (JAL x1, -728)
0x0308: 0x00000000D29FF0EF

// Jump to "Test_I_Type" (PC = PC + (-480); PC + 8 --> x1) (JAL x1, -480)
0x0310: 0x00000000E21FF0EF

// Jump to "Test_Load_Store" (PC = PC + (-312); PC + 8 --> x1) (JAL x1, -312)
0x0318: 0x00000000EC9FF0EF

// Jump to "Test_Branching" (PC = PC + (-192); PC + 8 --> x1) (JAL x1, -192)
0x0320: 0x00000000F41FF0EF

// To indicate completion, x1 = -1 = 0xFFFFFFFFFFFFFFFF
0x0328: 0x00000000FFF00093 // ADDI x1, x0, -1
0x0330: 0x0000000000069117 // AUIPC x2, 105 --> x2
0x0338: 0x0000000000000013 // ADDI x0, x0, 0
0x0340: 0x00000000FE000CE3 // BEQ x0, x0, -8 (Never ending loop)
```

# Part III: Extending RV64I (RV64M)

[TBD]

# Part IV: Extending RV64M (RV64F)

[TBD]

# Part V: Extending RV64F (RV64D)

[TBD]

# Part VI: Pipelined Microarchitecture

[TBD]

# Part VII: Branch Prediction

[TBD]

# Part VIII: Out-of-Order Execution

[TBD]

# Part IX: Memory Fencing

[TBD]

# Part X: Zicsr Extension

[TBD]

# Part XI: Zicntr/Zihpm Extensions

[TBD]

# Part XII: Zicond Extension

[TBD]

# Part XIII: RV64A Extension

[TBD]

# Part XIV: Finishing Touches

[TBD]

