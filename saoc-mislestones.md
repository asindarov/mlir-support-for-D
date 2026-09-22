# MLIR Support for LDC

**Student:** Asadbek Sindarov

**Mentor:** Nicholas Wilson

## Milestone 1: MLIR Infrastructure and LDC_inline_mlir
- Add MLIR as a build dependency in LDC's CMAKE configuration, and link the required MLIR and LLVM dialect libraries. Ensure the build works across the platforms LDC currently supports.
- Register the target dialects (`func`, `arith`, `scf` and `llvm`) with `mlir::MLIRContext` owned by LDC's codegen module.
- Implement a lowering pipeline skeleton that takes an `mlir::ModuleOp` containing operations from the higher-level dialects and rewrites it down to the `llvm` dialect using MLIR's built-in conversion pass, followed by translation into an `llvm::Module`.
- Add a new pragma, `LDC_inline_mlir` to LDC's parser layer akin to existing `LDC_inline_ir`. Implement parsing and verification of the `LDC_inline_mlir` string using MLIR's own `mlir::parseSourceString` and `mlir::verify`.
- Lower the parsed `LDC_inline_mlir` module into LLVM IR through the previously implemented lowering pipeline and merge the resulting instructions into the LLVM IR that LDC generates at the pragma's call side.
- Write codegen test cases to ensure the feature works and not causes failures.

## Milestone 2: AST Visitor to emit `func` and `arith` dialects in Better C subset of the language
- Implement a new MLIR targeting AST visitor that walks D's Better-C subset and emit corresponding MLIR operation instead of LLVM IR directly.
- Map D function declarations, parameters and return types to `func.func` operations.
- Map D arithmetic, comparison and cast expressions on integer/float onto corresponding `arith` dialect operations.
- Implement function call lowering via `func.call` operations.
- Extend lowering pipeline so a module built purely from `func`/`arith` operations lowers correctly to the `llvm` dialect and the to `llvm::Module`, and confirm the resulting IR works correctly.
- Leverage existing compiler flag `emit-mlir` and hook the compilation path onto the new MLIR visitor when this flag is set.
- Write codegen test cases to ensure functionality works and not causes failures.

## Milestone 3: Structured Control Flow via `scf`
- Extend the MLIR AST visitor to lower `if`/`else` conditionals into `scf.if` operations with appropriately typed mlir regions and yielded values for conditional expressions that produce a value.
- extend the visitor to lower `for`, `while` and `do-while` loops into `scf.for`, `scf.while`.
- Handle nested control flow (loops within conditionals and vice versa) by ensuring the visitor correctly emits MLIR regions and block arguments for values defined outside a nested region but used inside it.
- Extend the lowering pipeline with `scf`->`cf`->`llvm` conversion passes. `cf` is another MLIR's builtin dialect that has llvm ir basic block resembling control flow representation. Finally, lower to `llvm ir` and validate the resulting `llvm::Module`.
- Add a debug/inspection flag to dump the MLIR module to aid debugging of the multi-stage lowering and to support later documentation of the pipeline's behaviour.
- Write codegen test cases to ensure functionality works and not causes failures.

## Milestone 4: Full Compilation Pipeline Integration, Testing and Documentation
- Finalize the end-to-end lowering pipeline so any module compiled through the MLIR path reliably reaches a valid `llvm::Module` and merge that module with any remaining LDC-compiled LLVM IR for the same translation unit, considering that the module compiled within the BetterC subset of the language functionality.
- Implement more regression test suite covering the full feature set from the previous Milestones.
- Write user-facing documentation, how to enable the MLIR backend, `inlineMLIR` and with examples, the current scope and its limitations.
- Write developer-facing documentation describing the codegen architecture.
- Clean up the code for readability and consistency with LDC's existing code style, in preparation for upstream review (I will try to split the patches into multiple managable PRs).
- Stretch goal: Try out the MLIR backend path to lower DCompute kernels into optimized IR using ML Framework support.
