# Hardware Modelling using Verilog

 Pipeline Implementation of a Processor 

Key Points : 

Any instruction can "add", "load", "branch"

It is important to know that the RISC processor we are looking is at "MIPS32".

Division of instruction execution cycle into five important steps:
|1|IF| Instruction Fetch |
|2|ID| Instuction Decode |
|3|EX| Execution / Effective Address Calculation |
|4|MEM| Memory Access / Branch Completition |
|5|WB| Register Write Back |

What is Instruction cycle?

Instruction Cycle refers to a time period that is required for the execution of a complete instruction.

Let us look into each of the instruction set in detail

## Step 1 : INSTRUCTION FETCH

We are fetching instruction from the memory. We know that the Program Counter(PC) already contain the address of the next instructions.So, simply whatever is there in PC from that memory location we read that is instruction fetch.

### ---> Every MIPS32 is of 32 bits
### ---> Every memory word is of 32 bits & has a unique address.
### ---> For a branch instruction new value of PC may be target address. PC is not updated in this stage.

Note : The new value is stored in a register NPC, for byte addressable memory, PC has to be incremented by 4.

###  IF :     
     IR <--- Mem[PC];
     NPC <--- PC + 1;


## Step 2 : INSTRUCTION DECODE

We are trying to decode the Opcode and find
out what kind of instruction it is? Is it add, subtract, multiply or what. And in parallel while decoding is going on as I have said; we also do some register prefetching.

We need to prefetch the registers, not only that assuming that there will be a 16-bit immediate data, we will take that last 16-bit of that instruction and we will be doing a sign extension to 32-bits.

### ---> Opcode is 6 bits(bits 31:26)
### ---> First source operand is (25:21)
### ---> Second Source operand is (bits 20:16)
### ---> 16 bit immediate data (bits 15:0)
### ---> 26 bit immediate data (bits 25:0)

Decoding is done parallel with reading the register operands rs and rt.
In similar way, immediate data are sign extended.


### ID
        A <--- Reg[rs];
        B <--- Reg[rt];
        Imm <---(IR 15)^16 ## IR 15-0 // Sign 16bit immediate field 
        Imm1 <--- (IR 25)^6 ## IR 25-0 // Sign 26bit immediate field 


## Step 3 : EXECUTION
Here we, actually an arithmetic logic unit is used. Here we
execute the instruction or for some instructions, we can we have to compute the effective
address.

![Untitled Diagram drawio (5)](https://github.com/Sameekshapu/Hardware-Modelling/assets/109358747/2922c604-7695-410b-87cc-ac7e75a3f709)

The load instruction that we talked about was like this; load let us say R5, 56, R12. So, the value of 56 and R12 they will be added and the
result of the addition will be your memory address, from where the data will be loaded into R5.

In the load instruction no other arithmetic calculations required, only this addition to compute the effective address or the operand
address. So, that is, what is mentioned here in the EX stage; for such load and store instructions, we can also do the effective address calculation.

## Step 4 : MEMORY ACCESS (MEM) / BRANCH COMPLETION

Here we can actually do the memory access, read and write from memory and also for branch instruction, we can also decide whether to branch or not and the last stage WB, it is register write back.


## Step 5 : REGISTER WRITE BACK (WB) 

Let us say I have an ADD R1, R2, R3 instruction; so, R2 and R3 will be added; the result will be stored in R1. So, the result stored in R1; this will be taking place in the WB stage last stage, WB stands for Write-back, Register Write-back.















