# SAOC 2026, Milestone 2 Report: AST Visitor Emitting `func` and `arith`

- **Period:** October 15 to November 14, 2026
- **Project:** MLIR support for the LDC compiler
- **Mentor:** Nicholas Wilson

## Summary

In Milestone 2, I wanted to implement a separate code generation path with a new AST visitor that lowers functions and arithmetic expressions into the `func` and `arith` dialects. The emitted MLIR module is then progressively lowered into an `llvm::Module`. Most of it is implemented and tested locally, but the changes still lack proper code generation test cases. The code is on the branch [`mlir-func-and-arith-dialect-support`](https://github.com/asindarov/ldc/tree/mlir-func-and-arith-dialect-support).

On top of the planned features, I implemented local variables. The review of my Milestone 1 PR asked for the rationale behind `inlineMLIR`, so Nicholas and I decided to experiment with what MLIR is good at, starting with `scf.parallel` and `scf.reduce`. That needs local variables and structured control flow first, therefore I added locals and have started emitting structured control flow.

## Planned tasks and status

These are the Milestone 2 tasks from my [milestones plan](https://github.com/asindarov/mlir-support-for-D/blob/main/saoc-mislestones.md) and where each one stands:

| Task | Status |
|---|---|
| New MLIR-targeting AST visitor for the BetterC subset | Done, `gen/mlir/irgen.{h,cpp}`, `gen/mlir/toir.cpp`, `gen/mlir/types.{h,cpp}` |
| Map function declarations, parameters and return types to `func.func` | Done, including forward references and external functions as private bodiless declarations |
| Map arithmetic, comparison and cast expressions on integers and floats to `arith` | Done, with signed/unsigned/float lowering driven by the D type |
| Function calls via `func.call` | Done for direct calls, indirect calls through function pointers report an error |
| Extend the lowering pipeline so a `func`/`arith` module reaches `llvm::Module`, confirm the IR works | Done, `gen/mlir/lowering.{h,cpp}`. The lowered module goes through LDC's normal `writeModule`, so `-O`, `--output-ll`, `--output-o` and linking all work on it. |
| Hook the compilation path onto the visitor when the MLIR flag is set | Done, `--output-mlir` (revived in #5300) now runs the visitor, writes the `.mlir` file and lowers the module; it requires `-betterC` |

Not in the plan but done because it was the natural next step:

| Extra | Status |
|---|---|
| Local variables and parameters as `memref.alloca` stack slots with `memref.load`/`memref.store` | Done |
| Assignment, all compound assignments (`+=`, `-=`, `*=` … `>>>=`), post-increment and decrement | Done |
| `if`/`else` via `scf.if` | Started, this is the first Milestone 3 task |

## What I did

My first week work overlapped with the review of PR #5307. Martin Kinkelin asked for a rationale for the feature and noticed that the FreeBSD artifact had grown from 19.3 MB to 25.5 MB. I identified that the growth came from registering every MLIR-to-LLVM-IR translation, registering only the tranlations we use brought it down to 22.5 MB. I also refactored the changes on this PR.

Then I started implementing the visitor. I modeled it on LDC's existing LLVM codegen: a declaration visitor over the module's symbols (`gen/mlir/irgen.cpp`), a statement visitor, and an expression visitor (`gen/mlir/toir.cpp`), with the small `MLIRGen` class holding the `MLIRContext`, the `OpBuilder` and the module. `gen/mlir/types.cpp` maps D's basic types to MLIR (`bool` to `i1`, integers to `iN` by size, `float`/`double` to `f32`/`f64`). I read the frontend's post-semantic AST with `-vcg-ast` at [run.dlang.io](https://run.dlang.io/) for every construct before writing its visitor, which saved a lot of guessing about what actually arrives at codegen.

Once arithmetic and functions worked I added stack slots for parameters and locals. Each one is allocated with `memref.alloca` in the entry block, reads go through `memref.load` and writes through `memref.store`. For that I introduced the same `lvalue`/`rvalue` split LDC's LLVM backend has: `genLValue` returns the storage an expression denotes and `genExpression` returns its value, and the caller decides which one it needs.

Before the MLIR to LLVM IR lowering pipeline was implemented, I verified the generated code by hand: compile a D file with `--output-mlir`, lower the result with `mlir-opt` and `mlir-translate`, compile the LLVM IR with clang, link it against a `main` compiled by LDC, and compare the output with the same program compiled through LDC's normal LLVM backend. I had to repeat that for every feature and it got very tedious, so I implemented the lowering pipeline inside LDC, modeled as in the `LDC_inline_mlir` pragma implementation.

`gen/mlir/lowering.cpp` runs a `PassManager` with the same conversions (`SCFToControlFlow`, `FinalizeMemRefToLLVM`, `ArithToLLVM`, `ControlFlowToLLVM`, `FuncToLLVM`, `ReconcileUnrealizedCasts`) and then calls `translateModuleToLLVMIR`. The resulting `llvm::Module` gets the target triple and data layout and is handed to `writeModule`, the same function the LLVM backend uses, so object files, `.ll` output and optimization levels come for free.

## Problems and how I solved them

- **MLIR integers are signless, D integers are not.** `arith` has separate operations for signed and unsigned division, remainder, shifts, comparisons, extensions and float conversions, and the choice depends on the D type, not the MLIR type. My first version made that choice in every visitor separately, I then moved it into one helper (`emitBinOp`) that picks the signed, unsigned or float operation from the D operand type.
- **The frontend rewrites the AST before codegen phase.** For example `byte c; c += 1;` arrives as `cast(int)c += 1`, so compound assignment has to look through the cast to find the variable, do the arithmetic in `int` and truncate back to `byte` when storing. I ran into a few more of these (`while` becomes `for`, `int x;` gets an explicit `= 0`), so I now check `-vcg-ast` before writing each visitor.
- **`func.return` must be the last operation of its block.** Statements after a `return` are legal D but produce an invalid block. The statement visitor stops emitting once the current block is terminated. Bodiless function declarations must also be private for the verifier to accept them, which `getOrDeclareFunction` handles when a call or forward reference is seen before the definition.

## Not completed as planned

- **PR #5307 (`LDC_inline_mlir`) is not merged.** All review comments are addressed.
- **The Milestone 2 work is not in a PR yet.** I want to split the branch into smaller PRs, but Martin Kinkelin's review of #5307 asked what MLIR buys LDC, so I would like to open the backend PRs with an answer. Nicholas suggested `scf.parallel` and `scf.reduce` as the first place where MLIR can give the D compiler something it does not have today. That needs local variables, loops and proper structured control flow first, which is why Milestone 2 went further than planned on locals and why `if`/`else` is already started. The `if`/`else` visitor is on the branch but not finished yet.

## Adjustments for Milestone 3

- I already started implementing `if`/`else` through `scf.if`, and because of the frontend's rewrites I only need to handle `ForStatement` and `DoStatement` for all three loop forms.
- Early exits (`return`, `break`, `continue` inside a loop or `if`) do not map to `scf` regions directly so I am thinking of falling back to the `cf` dialect, or reporting an error for now.
- Once structured control flow works, I will try lowering suitable loops to `scf.parallel` and `scf.reduce` and compare the generated code with the LLVM backend's output. That experiment might be the rationale for the PRs.
- I also want to refactor how binary operations are lowered, so that the signed/unsigned/float dispatch lives in one place instead of being repeated for binary operations, compound assignments and comparisons.
- `--output-mlir` currently does two jobs: it selects the MLIR backend and it dumps the `.mlir` file, so getting an object file needs `--output-mlir --output-o`. Now that the backend produces real object files, I think a dedicated backend selector flag with `--output-mlir` as a pure dump flag is cleaner. I will agree on the name with Nicholas since it is user-visible.
- I would also like to write more test cases for MLIR code generation.

## What I learnt

These resources helped me during this milestone:

- [MLIR Toy tutorial](https://mlir.llvm.org/docs/Tutorials/Toy/)(official tutorial).
  This tutorial showed how to build a new Toy dialect and use it as code generation path for Toy language compiler. It was very helpful to see the things in simple tutorial fashion.
- [`arith`](https://mlir.llvm.org/docs/Dialects/ArithOps/), [`func`](https://mlir.llvm.org/docs/Dialects/Func/), [`scf`](https://mlir.llvm.org/docs/Dialects/SCFDialect/) and [`memref`](https://mlir.llvm.org/docs/Dialects/MemRef/) dialect documentation.
  I had them open most of the time. The signless integer model of `arith` was one of the important things to understand for this milestone. Also I learnt that compilers should treat floating point numbers in a special way becuase of the way they are represented at the hardware.

- Reading how the LDC LLVM backend handles lvalues, assignment order and compound assignment was very useful while implementing the same concepts for the MLIR backend, and the frontend's `-vcg-ast` flag showed me what the AST really looks like after semantic analysis. LDC LLVM backend floating point lowering logic was also very helpful because comparisons had to be unordered (`une` rather than `ne`) so that `NaN` behaves as the D spec requires, and `float`/`double` need their own conversion and arithmetic operations rather than the integer ones.

- [Daniel Murphy's DConf 2015 talk on porting
  the DMD frontend from C++ to D.](https://www.youtube.com/watch?v=5daHGXSetXk) 
  This talk gave me more context on why the frontend code is structured the way it is.

- [Matthias Springer's talk on floating point in MLIR](https://www.youtube.com/watch?v=dG1OFwm57ko)
  and the [D language specification on floating point](https://dlang.org/spec/float.html).
  The talk explained how `arith` models floats, the ordered and unordered `cmpf` predicates, the separate `sitofp`/`uitofp`/`fptosi` conversions and the fast-math flags. The D spec gave me the other side, what a D program is allowed to assume about `NaN`, comparisons and the default initializer, so that I knew which of those operations the backend has to emit.

## Links

- Milestones document: https://github.com/asindarov/mlir-support-for-D/blob/main/saoc-mislestones.md
- Branch with the visitor: https://github.com/asindarov/ldc/tree/mlir-func-and-arith-dialect-support
- PR #5307, inlineMLIR feature (under review): https://github.com/ldc-developers/ldc/pull/5307
- Weekly forum updates:
  1. Week 5 (October 22): https://forum.dlang.org/post/pljdkhpxtiirsovvwygt@forum.dlang.org
  2. Week 6 (October 28): https://forum.dlang.org/post/jzffviqqbsvqceyolern@forum.dlang.org
  3. Week 7 (November 6): https://forum.dlang.org/post/cltbhqbqjheaknqtqlic@forum.dlang.org
  4. Week 8 (November 14): https://forum.dlang.org/post/tqtsybsosnvkkklqewxl@forum.dlang.org
