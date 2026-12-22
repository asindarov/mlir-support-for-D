# SAOC 2026, Milestone 3 Report: Structured Control Flow via `scf`

- **Period:** November 15 to December 14, 2026
- **Project:** MLIR support for the LDC compiler
- **Mentor:** Nicholas Wilson

## Summary

In Milestone 3, I wanted to lower D's structured control flow (`if`/`else`, `for`, `while`, `do`-`while`) to the `scf` dialect and extend the lowering pipeline so that such modules reach an `llvm::Module`. Statement-level `if`/`else` and all three loop forms are implemented and lowered inside LDC, so a BetterC program with loops can be compiled through the MLIR backend and run. Two planned tasks are not finished: conditional expressions that produce a value (`?:`, `&&`, `||`), and the codegen tests.

On top of the plan, I implemented the `scf.parallel`/`scf.reduce` experiment that Nicholas and I agreed on in Milestone 2 as the small rationale for the backend. A sum loop over a `pure` function is now emitted as `scf.parallel`, and with the new `--mlir-openmp` flag it runs on threads: 2.06 s to 0.33 s on a prime counting example, with no change to the D source.

I had exams in the first half of December, so about two weeks of this milestone had less progress than usual. The code is on the branch [`mlir-func-and-arith-dialect-support`](https://github.com/asindarov/ldc/tree/mlir-func-and-arith-dialect-support).

## Planned tasks and status

These are the Milestone 3 tasks from my [milestones plan](https://github.com/asindarov/mlir-support-for-D/blob/main/saoc-mislestones.md) and where each one stands:

| Task | Status |
|---|---|
| `if`/`else` to `scf.if` | Done for statements, `gen/mlir/statements.cpp` |
| `scf.if` with yielded values for conditional expressions | Not done. `?:`, `&&` and `\|\|` are reported as unsupported |
| `for`, `while` and `do`-`while` to `scf.for` and `scf.while` | Done. Counting loops become `scf.for`, every other loop becomes `scf.while` |
| Nested control flow | Done. Values defined outside a region live in `memref` stack slots, so nested regions need no block arguments |
| `scf` to `cf` to `llvm` conversion passes, validated `llvm::Module` | Done, `gen/mlir/lowering.cpp` (already started in Milestone 2) |
| Flag to dump the MLIR module | Done, `--output-mlir` |
| Codegen tests | Not done. Tests for arithmetic, calls and unsupported constructs exist locally but are not committed |

Not in the plan but done:

| Extra | Status |
|---|---|
| Restructure `gen/mlir` to mirror the LLVM backend (declarations, functions, statements, expressions in separate files) | Done |
| Counting-loop analysis on the D AST | Done, `gen/mlir/loopanalysis.cpp` |
| Sum-reduction analysis and `scf.parallel` + `scf.reduce` | Done |
| `--mlir-openmp`: lower `scf.parallel` through the OpenMP dialect | Done |

## What I did

**Local variables and the lowering pipeline** ([0de8dd6](https://github.com/asindarov/ldc/commit/0de8dd6bf22d93dfeffa106a4222cd281b668dd5)). I finished the Milestone 2 leftovers first: locals as `memref.alloca` slots, statement-level `scf.if`, and the lowering pipeline inside LDC, so that `ldc2 -betterC --output-mlir --output-o` produces a runnable program.

**Counting loops as `scf.for`** ([c52bf2b](https://github.com/asindarov/ldc/commit/c52bf2b27d6ae85b7771d94a53cca1e353716bf4)). `scf.for` needs a lower bound, an upper bound and a positive step, but the frontend only gives the backend a generic `ForStatement`. So I wrote a small analysis that accepts a loop when its condition is `var < bound`, the increment is `var++` or `var += c` with a constant `c > 0`, and the body neither writes `var` or `bound` nor contains `break`, `continue` or `return`. The body check is a visitor that rejects everything it does not explicitly know, so the analysis can only be wrong by rejecting a loop. This covers `foreach (i; 0 .. n)`, which the frontend rewrites to such a `for` loop.

**All other loops as `scf.while`** ([e279537](https://github.com/asindarov/ldc/commit/e279537fe91dbdfedbdb696b99a57e127fd482cf)). Loops the analysis rejects, including every `while` (rewritten to `for (; c;)` by the frontend), take the `scf.while` path. For `do`-`while` I put the body into the first region of `scf.while`, in front of the condition. That region always runs before the condition is checked, so the body does not have to be duplicated.

**`scf.parallel` and OpenMP** ([0adcc8d](https://github.com/asindarov/ldc/commit/0adcc8d351bfb6da44db9f0a7d981c08cf56d9b1)). A second analysis recognizes counting loops of the form `acc += term`, where `acc` is an integer local and `term` has no side effects and does not read `acc`. Calls are only allowed to `pure` functions that cannot modify their arguments, so D's purity gives the compiler the independence of the iterations directly. Such a loop is emitted as `scf.parallel` with the addition as `scf.reduce`. The existing pipeline lowers it to a sequential loop, so nothing changes by default. With `--mlir-openmp`, one extra pass converts it to the OpenMP dialect first. Counting the primes below 3,000,000 on an Apple M4 Pro (12 cores):

| | time |
|---|---|
| `ldc2 -O2`, regular LLVM pipeline | 2.06 s |
| MLIR backend | 2.06 s |
| MLIR backend with `--mlir-openmp` | 0.33 s |

## Problems and how I solved them

  - **The frontend desugars loops before codegen.** `foreach`, `while` and `for` all arrive as one `ForStatement`, so the loop structure that `scf.for` and `scf.parallel` need has to be recovered. I solved this with the two conservative AST analyses described above. Writing analyses to lower a construct was not what I expected from progressive lowering, and I raised the alternative (MLIR's `scf.while` to `scf.for` uplifting) as an open question on the forum.
- **`scf` has no early exits.** `break`, `continue` and `return` inside a loop cannot be expressed in `scf.for` or `scf.while`. For now they are reported as unsupported instead of being lowered wrongly. They can be lowered with the `cf` dialect later, at the cost of losing the loop structure.
- **Shared stack slots in a parallel loop.** Every local variable got its alloca at the function entry, so all iterations of a parallel loop would share the alloca of the loop counter and overwrite each other's values. I had resolved it by moving the allocas for the counter and the body-local variables into the `scf.parallel`'s loop body region.
- **Stack overflow without `-O`.** As I moved allocas for the loop counter and the body-local variables, the sequential lowering allocated new stack in every iteration and never released it, so 3 million iterations crashed. `-O2` hid the bug because LLVM removes the allocas. I used an LLM as an assistant together with the `lldb` debugger to find the root cause, and fixed it by wrapping the body in `memref.alloca_scope`, which releases the allocas at the end of every iteration.
- **Parallel is not always faster.** My first test, a sum of squares up to 5000, was slower with OpenMP because the loop takes less time than starting the threads. That is why the transformation is behind a flag. Making it a default would need a cost model.
- **MLIR's `mem2reg` does not look inside `scf` regions.** The loop state stays in `memref` slots until LLVM's own `mem2reg` promotes it after the lowering. The generated code is fine, but the loops are less analyzable at the MLIR level than they could be.

## Not completed as planned

- **Value-producing `scf.if` (`?:`, `&&`, `||`).** I prioritized the `scf.parallel` experiment over it, because that experiment answers the question from the review of PR #5307, what MLIR gives LDC. These expressions are reported as unsupported and will be done at the start of Milestone 4.
- **Codegen tests.** No tests for the MLIR backend are committed yet. This is the largest gap of the milestone, and I will close it first in Milestone 4.
- **Early exits** from loops and `if`, as described above.

## Adjustments for Milestone 4

Milestone 4 is about integration, tests and documentation, so the unfinished tasks fit into it. On top of them, Nicholas and I agreed to add array and slice lowerings:

- Commit lit tests for everything implemented so far (arithmetic, calls, locals, `if`, the three loop kinds, reductions, unsupported constructs) before adding features.
- Implement `?:`, `&&` and `||` as `scf.if` with results.
- Write the user and developer documentation, including the list of limitations found in this milestone.
- Split the branch into reviewable PRs, with the `scf.parallel` result as the rationale.
- Add lowerings for arrays and slices, so that I can work on making linear algebra code more performant in D through the MLIR backend.
- Discuss with Nicholas about the stretch goal (DCompute kernels) and its applicability to the D community.

## What I learnt

These resources helped me during this milestone:

- The [`scf`](https://mlir.llvm.org/docs/Dialects/SCFDialect/) dialect documentation, in particular [`scf.while`](https://mlir.llvm.org/docs/Dialects/SCFDialect/#scfwhile-scfwhileop), [`scf.parallel`](https://mlir.llvm.org/docs/Dialects/SCFDialect/#scfparallel-scfparallelop) and [`scf.reduce`](https://mlir.llvm.org/docs/Dialects/SCFDialect/#scfreduce-scfreduceop). I learnt that `scf.parallel` is a statement by the frontend that the iterations are independent.
- The [`memref`](https://mlir.llvm.org/docs/Dialects/MemRef/#memrefalloca_scope-memrefallocascopeop) and [OpenMP](https://mlir.llvm.org/docs/Dialects/OpenMPDialect/) dialect documentation. The same `scf.parallel` op has two lowerings, sequential and OpenMP, and choosing between them is one pass in the pipeline. This is the first time I saw the benefit of keeping high-level structure in the IR in my own code.
- MLIR's [`scf.while` to `scf.for` uplifting](https://github.com/llvm/llvm-project/blob/main/mlir/lib/Dialect/SCF/Transforms/UpliftWhileToFor.cpp), which I read as the alternative to detecting counting loops on the AST but decided not to use it because I think it is against the will of progressive lowering.
- [Efficient Data-Flow Analysis on Region-Based Control Flow in MLIR](https://www.youtube.com/watch?v=vvVR3FyU9TE) (EuroLLVM 2024 talk). I learnt more about the benefits of structured control flow and how data-flow analysis can use it.
- [Mojo: One Systems Language for Heterogeneous Hardware](https://www.youtube.com/watch?v=v3qNOfPaFJ0) (talk by Chris Lattner, which I attended online). In Mojo even `Bool` is an ordinary library struct that wraps the MLIR type `i1`, and its operators are methods that emit MLIR operations directly, so the wrapper compiles away with no runtime cost. This inspired me to think about extending `inlineMLIR` in the same direction, so that D libraries could define types on top of MLIR types and operations. Today `inlineMLIR` cannot name an MLIR type from D and is lowered to LLVM IR at each call site, so this would first need a connection to the MLIR backend.

## Links

- Milestones document: https://github.com/asindarov/mlir-support-for-D/blob/main/saoc-mislestones.md
- Branch: https://github.com/asindarov/ldc/tree/mlir-func-and-arith-dialect-support
- Commits:
  1. Local variables and the lowering pipeline: https://github.com/asindarov/ldc/commit/0de8dd6bf22d93dfeffa106a4222cd281b668dd5
  2. `gen/mlir` restructuring and `scf.for`: https://github.com/asindarov/ldc/commit/c52bf2b27d6ae85b7771d94a53cca1e353716bf4
  3. `scf.while` and `do`-`while`: https://github.com/asindarov/ldc/commit/e279537fe91dbdfedbdb696b99a57e127fd482cf
  4. `scf.parallel`, `scf.reduce` and `--mlir-openmp`: https://github.com/asindarov/ldc/commit/0adcc8d351bfb6da44db9f0a7d981c08cf56d9b1
- PR #5307, inlineMLIR feature (under review): https://github.com/ldc-developers/ldc/pull/5307
- Weekly forum updates:
  1. Update #9: https://forum.dlang.org/post/cyucbreplelnwolllkvf@forum.dlang.org
  2. Update #10: https://forum.dlang.org/post/gochudfgbkdfrrnwgber@forum.dlang.org
  3. Update #11: https://forum.dlang.org/post/woepvjqqgftdqqnafbef@forum.dlang.org
  4. Update #12: https://forum.dlang.org/post/fhlnxpislhfsqljneafb@forum.dlang.org
