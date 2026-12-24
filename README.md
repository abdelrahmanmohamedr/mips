# Single-Cycle MIPS Subset Processor (Verilog)

A single-cycle 32-bit MIPS subset processor written in Verilog HDL, covering most R-type,
I-type and J-type instructions. The datapath, control unit, ALU and ALU-control are split
into one module per block under `rtl/`.

## Architecture

```mermaid
flowchart LR
    PC[pc] --> IM[instruction_mem<br/>1 KB, read-only]
    IM -->|opcode| CU[control_unit]
    IM -->|funct| AC[alu_control_]
    IM -->|rs, rt, rd| RF[register_file<br/>32 x 32]
    IM -->|imm16| EXT[sign_zero_extinsion<br/>sign/zero extend]
    RF -->|operand A| ALU[alu<br/>32-bit]
    EXT -->|operand B / rt| MUXA{AluSrc mux}
    RF --> MUXA --> ALU
    AC -->|alu_control 4b| ALU
    ALU -->|out, zero, ovf, neg| WB[write_data_reg mux]
    ALU --> DM[data_mem<br/>1 KB byte-addressed]
    RF -->|store data| DM
    DM --> WB
    PC -->|PC + 4| WB
    ALU --> BR[pcsrc_value<br/>branch decode]
    BR -->|PCsrc| NPC{next-PC mux}
    IM -->|target| NPC
    NPC --> PC
    WB -->|write_data| RF
    CU --> RF
    CU --> DM
    CU --> BR
```

## Supported Instruction Set (from `control_unit.v`)

- **R-type** (`opcode 0x00`, decoded by `funct`): `add`, `addu` (sub path), `sub`, `and`,
  `or`, `nor`, `xor`, `slt`, `sll`, `srl`, `sra`, `mult`, `div`, `jr`, `jalr`.
- **Branches**: `beq`, `bne`, `blez`, `bgtz`, `bgez`, `bltz`, `bgezal`, `bltzal`
  (link variants write `PC + 4` to the register file via `MemToReg = 2'b10`).
- **Jumps**: `j`, `jal`.
- **I-type ALU**: `addi`, `slti`, `andi`, `ori`, `xori`, `lui` (logical ops zero-extend the
  immediate in `sign_zero_extinsion.v`).
- **Loads / stores**: `lb`, `lh`, `lw`, `sb`, `sh`, `sw`.

The ALU (`alu.v`) produces `zero`, `overflow`, `negative` and carry flags, which
`pcsrc_value.v` combines per branch class to generate `PCsrc`.

## Folder Structure

```
mips/
├── rtl/                          # Design sources (one block per file)
│   ├── mips.v                    # Top level + free-running mips_tb
│   ├── pc.v                      # Program counter
│   ├── instruction_mem.v         # 1 KB instruction memory ($readmemh)
│   ├── register_file.v           # 32 x 32 register file ($readmemh)
│   ├── control_unit.v            # Main decoder
│   ├── alu_control_.v            # funct -> ALU operation decode
│   ├── alu.v                     # 32-bit ALU with flags (+ alu_ts tb)
│   ├── data_mem.v                # 1 KB byte-addressed data memory
│   ├── sign_zero_extinsion.v     # Immediate sign/zero extension
│   ├── write_data_reg.v          # Write-back mux (ALU / memory / PC+4)
│   └── pcsrc_value.v             # Branch condition logic
├── .gitignore
└── README.md
```

The per-module testbenches (`alu_ts`, `contro_unit_tb`, `pcts`, `register_file_ts`,
`data_mem_ts`, `instruction_mem_ts`) are embedded at the bottom of their design files, and
`mips_tb` (a free-running clock with no external stimulus) lives inside `rtl/mips.v`; they
were left in place rather than splitting the files.

## Tools

No simulator scripts are committed with this repository. The design is plain Verilog-2001 and
simulates with any mainstream Verilog simulator, for example QuestaSim/ModelSim:

```tcl
vlib work
vlog rtl/*.v
vsim -voptargs=+acc work.mips_tb
add wave /*
run -all
```

or Icarus Verilog:

```sh
iverilog -o mips.vvp rtl/*.v
vvp mips.vvp
```

## Notes for Simulation

- `instruction_mem` loads its program with `$readmemh("instructions.mem", ...)` and
  `register_file` initializes registers with `$readmemh("register.mem", ...)`. These hex
  files are **not included** in the repository - provide them (plain hex, one byte or word per
  line as appropriate) in the simulator's working directory before running.
- Synthesis is not part of this repository; this is a simulation-only datapath model.
