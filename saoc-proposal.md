MLIR support for LDC

**Student: Asadbek**

**Mentor: Nicholas Wilson**

## The Project:
The LDC compiler currently contains limited, unused MLIR stubs. This project establishes a functional, end-to-end MLIR backend for LDC. MLIR is a compiler infrastructure built on LLVM that represents a program at several levels of abstraction at once, instead of jumping straight from the D AST to LLVM's low-level IR. Each level is a dialect: operations and types tailored to a domain (functions, arithmetic, loops, GPU memory spaces). A dialect stays closer to the source language than LLVM IR, so transformations against it can "see" structure that already gone by the time code reaches LLVM IR. MLIR supports progressive lowering: a program is rewritten from a high-level dialect down through lower-level dialects and finally into the llvm dialect, which maps directly onto LLVM IR. This project brings that pipeline to LDC.

We will reuse existing dialects, each mapping onto a piece of D and unlocking optimizations hard or impossible in LLVM IR:

  - `func` - functions and calls abstractly, independent of calling convention or ABI.
  - `arith` - integer/float arithmetic, comparisons, and casts in a structured, strongly-typed form, easier to analyze than raw LLVM instructions.
  - `scf` (structured control flow) - loops and conditionals as nested regions with explicit bounds, instead of LLVM's flat basic blocks, so transformations like vectorization can reason directly about a loop's bounds rather than rediscovering it from a control-flow graph.
  - `affine` -  a stricter dialect for loops/array accesses with linear index expressions, unlocking polyhedral optimizations (tiling, fusion, interchange) unavailable once lowered past this level.
  - `memref` - memory buffers with explicit layout and, for GPUs, explicit memory space, a good fit for DCompute's global/local/private address spaces.
  - `tensor`/`linalg` — for future ML-style kernel optimizations.


### Motivation:
I am highly interested in making heterogeneous computing faster in LDC and DCompute. Because MLIR is higher-level abstraction than LLVM, we can express D constructs closer to how they appear in source and layer D-specific optimization on top later,although introducing an actual D dialect is outside the scope of this proposal. With this project I want to do the groundwork of adding foundational MLIR support to LDC and compile DCompute kernels into MLIR dialects, which opens pathways to eventually leveraging the optimization strategies used by modern ML Compiler frameworks.

### Benefit to the D community:
Allows utilization of higher-level advanced optimizations for D code and opens potential ways to leverage ML compiler framework optimizations.

### Will the project be completed in 4 months:
Yes. The milestones below place the mandatory infrastructure, inlineMLIR, and BetterC AST-visitor work inside the 4-month window, with structured control flow and progressive lowering as the final core goal. I restricted scope to BetterC to keep the timeline feasible, and I plan fewer courses this winter semester to accommodate the 20 hrs/week commitment. I intend to keep extending MLIR support in LDC, including a DCompute target, beyond SAOC.

### Technical Approach:
I will lower D AST progressively through `func`, `arith`, `scf`, and `affine` into the MLIR `llvm` dialect, then translate that into an `llvm::Module` merged with LDC's existing LLVM IR output.

#### Phase 1 - setup MLIR infrastructure:
Add MLIR into LDC's build (CMake changes, linking required MLIR libraries), register the dialects we use, and set up the MLIR context, pass-manager scaffolding, and lowering pipeline down to the `llvm` dialect. No user-visible feature yet, but the prerequisite for everything else.

#### Phase 2: implement `inlineMLIR` aking to `inlineIR`:
With infrastructure in place, modify LDC's parser glue layer to accept an `LDC_inline_mlir` pragma (akin to `LDC_inline_ir`), parse the templated MLIR IR string with MLIR's own parser, verify it, and lower it through the `llvm` dialect into LLVM IR. First concrete, user-facing MLIR feature.

#### Phase 3: BetterC AST -> MLIR IR:
Create an MLIR-specific AST visitor targeting the BetterC subset of D, mapping fundamental types and operations into the `func` and `arith` dialects.

#### Phase 4: Structured Control Flow and Progressive Lowering Pipeline:
Expand the visitor to handle loops and conditionals via `scf`, and finalize the lowering pipeline so higher-level dialects reliably reach the `llvm` dialect and, from there, an `llvm::Module`.

#### Phase 5: Testing & Documentation:
Write tests for the MLIR backend to ensure correct code generation, and document how to use MLIR in LDC.

#### Project Milestones:
**Weeks 1-2:** Set up MLIR infrastructure — build integration, dialect registration, pass-manager scaffolding, and the lowering skeleton down to the `llvm` dialect.

**Weeks 3-5:** Implement `inlineMLIR`: pragma parsing, MLIR IR parsing/verification, and lowering through the `llvm` dialect into LLVM IR merged with LDC's output.

**Weeks 6-10:**  Develop the MLIR AST visitor targeting the BetterC subset, lowering fundamental types and operations to the `func` and `arith` dialects.

**Weeks 11-15:** Expand the visitor to handle `scf` (loops, conditionals) and finalize the progressive lowering pipeline down to an `llvm::Module`. 

**Week 16-17**: Finalize code-generation tests, refine documentation, and clean up the C++ backend integration.
