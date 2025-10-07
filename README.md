# Class-Based RISC-V Processor Verification using SystemVerilog

## 🧩 Introduction
This project presents the design and **class-based functional verification** of a **32-bit RISC-V processor** using **SystemVerilog**.  
The objective is to verify each design block of the processor pipeline through modular, class-oriented testbenches to ensure correctness, modularity, and design reliability.

Each block of the processor (ALU, Control Unit, Memory, etc.) is verified individually using a dedicated SystemVerilog testbench class.  
The overall approach provides better test isolation, easier debugging, and focused coverage for each module.

---

## ⚙️ Features of RISC-V
- **Open and extensible architecture (RV32I)**.  
- **Five-stage pipeline:** Instruction Fetch, Decode, Execute, Memory, and Write Back.  
- **Load/Store-based architecture** for efficient instruction execution.  
- **Simple control unit** supporting core instruction formats.  
- **Forwarding and hazard handling** for optimized performance.  
- **Modular verification** ensuring correctness of each functional block.

---

## 🔄 RISC-V 32-bit Pipeline
The processor implements a **five-stage pipeline** to improve instruction throughput. Each stage performs a specific part of the instruction execution:

### 1. Instruction Fetch (IF)
- Fetches instructions from the **Instruction Memory** using the **Program Counter (PC)**.  
- PC is incremented or updated for branches.  
- Outputs the instruction and PC to the next stage.

### 2. Instruction Decode (ID)
- Decodes instruction fields (opcode, funct3, funct7, registers) using the **Extractor module**.  
- Reads source registers from the **Register File**.  
- Generates control signals via the **Control Unit** for ALU operations, memory access, and pipeline control.

### 3. Execution (EX)
- Performs arithmetic or logical operations in the **ALU**.  
- Calculates branch targets and evaluates branch conditions.  
- Uses **Forwarding Unit** to handle data hazards.  
- Pipeline register `EXRegister` passes results to the next stage.

### 4. Memory Access (MEM)
- Reads from or writes to **Data Memory** for load/store instructions.  
- Updates memory address and data based on ALU results.  
- Pipeline register `MEMRegister` passes outputs to Write-Back.

### 5. Write-Back (WB)
- Writes the results of ALU operations or memory loads back into the **Register File**.  
- Ensures that the processor’s architectural state is correctly updated for the next instructions.  
- Pipeline register `WBRegister` ensures correct timing.

### ⚡ Pipeline Highlights
- **Data Forwarding:** Resolves read-after-write hazards by forwarding data from later stages to earlier stages.  
- **Control Signals:** Generated at ID stage, used across the pipeline to control ALU, memory, and write-back.  
- **Pipeline Registers:** `IDRegister`, `EXRegister`, `MEMRegister`, and `WBRegister` store intermediate data between stages.  
- **Hazard Management:** Forwarding and pipeline registers minimize stalls and maintain correct instruction execution order.

---

## 🧠 About the Design

The processor design consists of several SystemVerilog modules, each representing a component of the RISC-V datapath and control path.

| File Name | Description |
|------------|-------------|
| **Adder1.sv**, **Adder2.sv** | Perform arithmetic addition used for PC increment and branch address generation. |
| **ALU_64_bit.sv** | Implements arithmetic and logical operations for instruction execution. |
| **ALU_Control.sv** | Generates control signals for ALU operations based on funct fields. |
| **And_Gate.sv** | Simple logical AND gate used in branch control logic. |
| **Control_Unit.sv** | Decodes instructions and produces control signals for the pipeline. |
| **Data_Memory.sv** | Performs load and store operations in the Memory stage. |
| **design.sv** | Top-level integration of all processor modules. |
| **EXRegister.sv** | Pipeline register connecting Execution and Memory stages. |
| **extractor.sv** | Extracts opcode, funct3, funct7, and register indices from instructions. |
| **Forwarding_Unit.sv** | Manages data hazards by forwarding results to dependent stages. |
| **IDRegister.sv** | Pipeline register between Instruction Decode and Execution. |
| **Instruction_Memory.sv** | Stores instruction set used during program execution. |
| **MEMRegister.sv** | Pipeline register connecting Memory and Write-Back stages. |
| **mux1_2x1.sv**, **mux1_3x1.sv**, **mux2_2x1.sv**, **mux2_3x1.sv**, **mux3_2x1.sv** | Multiplexers for data path selection and forwarding logic. |
| **parser.sv** | Parses instruction fields for decode and verification use. |
| **program_counter.sv** | Maintains and updates the current instruction address. |
| **WBRegister.sv** | Pipeline register used during Write-Back stage. |
| **registerfile.sv** | Contains 32 general-purpose registers for computation and storage. |

---

## 🧪 Verification using SystemVerilog

Verification is performed using **class-based testbenches** for each design block rather than a unified UVM-style environment.  
Each module has a **dedicated testbench file** that defines:
- A **test class** with input stimulus.  
- A **reference output check** (self-checking or monitored manually).  
- Waveform analysis for output signal validation.

### Testbench Files Overview

| Testbench File | Verified Design Block |
|----------------|-----------------------|
| **adder1_test.sv**, **adder2_test.sv** | Verifies addition logic correctness. |
| **ALU_test.sv** | Validates arithmetic and logical operation results. |
| **ALU_control_test.sv** | Tests generation of ALU control signals. |
| **and_gate_test.sv** | Checks logical AND gate functionality. |
| **control_unit_test.sv** | Verifies instruction decoding and control signal generation. |
| **data_memory_test.sv** | Tests load and store memory operations. |
| **EXRegister_test.sv**, **IDRegister_test.sv**, **MEMRegister_test.sv**, **WBRegister_test.sv** | Verify pipeline register data transfer and control. |
| **extractor_test.sv** | Checks correct extraction of instruction fields. |
| **ForwardingUnit_test.sv** | Tests forwarding paths and hazard control. |
| **Instruction_Memory_test.sv** | Validates instruction fetch operations. |
| **mux_test.sv** | Verifies multiplexers’ selection logic. |
| **parser_test.sv** | Ensures correct parsing of binary instruction data. |
| **program_counter_test.sv** | Tests PC increment and branch address update. |
| **RegisterFile_test.sv** | Validates read/write operations on register file. |
| **signal_declaration.sv** | Contains common signal and interface declarations used by testbenches. |
| **files.sv** | Includes shared definitions for test integration. |
| **run_file.sv** | Acts as a top-level run configuration file. |
| **testbbench.sv** | Integrates all block-level testbenches for execution. |

---

## ⚡ How the Testbench Works

1. **Initialization:** The testbench instantiates the module under test (MUT).  
2. **Class Creation:** A verification class is created for each block with methods for applying stimulus and checking outputs.  
3. **Stimulus Generation:** Inputs are applied to test various logical and functional conditions.  
4. **Simulation Execution:** The module’s response is captured and analyzed.  
5. **Validation:** Outputs are compared with expected behavior (either manually or within class methods).  
6. **Waveform Analysis:** Waveforms are viewed to confirm correct timing and logic operation.

This approach simplifies **unit-level verification**, helping isolate design issues and confirm module reliability before system-level integration.

---

## 📊 Output Analysis

- **Waveforms** demonstrate correct pipeline data flow and module responses.  
- Each testbench validates a specific design block independently.  
- Successful simulations confirm correct instruction decoding, data forwarding, and register operations.  
- Observations are made using standard waveform viewers such as **GTKWave** for timing and logical verification.

---

## 🧾 Conclusion
This project demonstrates a **modular, class-based verification approach** for a 32-bit RISC-V processor design in **SystemVerilog**.  
By testing each design block individually through class-based testbenches, it ensures accuracy, simplifies debugging, and provides a structured foundation for full system-level verification in future work.

---

## 📚 Tools Used
- **Language:** SystemVerilog  
- **Processor Architecture:** RISC-V (RV32I)  
- **Simulation Environment:** Any SystemVerilog-compatible simulator (e.g., Icarus Verilog, QuestaSim, VCS)  
- **Waveform Viewer:** GTKWave  

---

## 👩‍💻 Author
**Priyanka S**  
VLSI Design and Verification Enthusiast 
