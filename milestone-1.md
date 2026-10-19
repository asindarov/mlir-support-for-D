# SAOC 2026, Milestone 1 Report: MLIR Infrastructure and `LDC_inline_mlir`

- **Period:** September 15 to October 14, 2026
- **Project:** MLIR support for the LDC compiler
- **Mentor:** Nicholas Wilson

## Summary

As part of Milestone 1 I wanted to make MLIR a build dependency of LDC that works on all supported platforms, and add an `LDC_inline_mlir` pragma that parses, verifies and lowers inline MLIR into the LLVM IR LDC generates. Both parts are implemented and tested. The build part is in PR [#5300](https://github.com/ldc-developers/ldc/pull/5300). The pragma part is in PR [#5307](https://github.com/ldc-developers/ldc/pull/5307) which I opened after #5300 was merged and which is now under review.

## Planned tasks and status

These are the Milestone 1 tasks from my [milestones plan](https://github.com/asindarov/mlir-support-for-D/blob/main/saoc-mislestones.md) and where each one stands:

| Task | Status |
|---|---|
| MLIR as a CMake build dependency, working across LDC's platforms | Done, PR #5300 merged |
| Register `func`, `arith`, `scf`, `cf`, `llvm` dialects with an `MLIRContext` owned by codegen | Partly done, dialects are registered; the context is created per inlineMLIR call for now. Moving it into codegen is deferred to Milestone 2, where the AST visitor needs it anyway. |
| Lowering pipeline skeleton: higher-level dialects to `llvm` dialect, then to `llvm::Module` | Done, uses `ArithToLLVM`, `FuncToLLVM` and `translateModuleToLLVMIR` |
| `LDC_inline_mlir` pragma in the parser, akin to `LDC_inline_ir` | Done |
| Parse and verify the pragma string with `parseSourceString` and `verify` | Done |
| Lower the parsed module and merge it at the call site | Done |
| Codegen tests | Done, `tests/codegen/inline_mlir.d` and `tests/codegen/inline_mlir_attributes.d` |

## What I did

I spent the first two weeks learning the [MLIR source code](https://github.com/llvm/llvm-project/tree/main/mlir) and implementing the feature: the `LDC_inline_mlir` pragma, modeled on `LDC_inline_ir`, a `__mlir!` helper in `ldc.llvmasm`, the MLIR context and lowering pipeline, and tests.  I opened draft PR [#5295](https://github.com/ldc-developers/ldc/pull/5295) with this work.

The remaining weeks went to the CMake side, which turned out to be the hard part. LDC's build is more involved than I expected, and the change that worked on my machine broke CI multiple times. On Nicholas's advice I split the work: PR [#5300](https://github.com/ldc-developers/ldc/pull/5300) contains only the build integration plus the minimal MLIR stubs it needs, so reviewers can look at the CMake logic on its own. The inlineMLIR feature follow as a second PR [#5307](https://github.com/ldc-developers/ldc/pull/5307).

## Problems and how I solved them

- **Linking failed with `LDC_LINK_MANUALLY=OFF`**, where the D compiler links `ldc2` and cannot resolve CMake's transitive dependencies. I reproduced CI's configuration locally, compared the link commands of both modes, and switched to passing the full MLIR library list as plain `-l` flags.
- **FreeBSD lit tests failed** with an undefined `llvm::cl::Option` vtable. The cause was that MLIR's CMake config overwrote the `LLVM_CONFIG` variable because I used `find_package` which had unintended side-effects that I did not foresee, so a later step queried the wrong LLVM. Restoring the variable fixed it.
- **Side effects of `MLIRConfig.cmake`.** Martin Kinkelin was worried about other side effects of loading `MLIRConfig.cmake`, which pulls in `LLVMConfig.cmake` and clashed with LDC's own zstd lookup on FreeBSD. I checked how other MLIR users (flang, CIRCT, MLIR's standalone example) integrate it: they all use LLVM's CMake config, which LDC deliberately doesn't. So I rewrote `FindMLIR.cmake` to locate MLIR by path next to the LLVM installation that `llvm-config` reports, which removed the config file and all its side effects.
- **MLIR was only tested by accident in CI** (FreeBSD and two macOS jobs that happen to ship it). I added the `libmlir-NN-dev` package to the Ubuntu jobs and made `LDC_WITH_MLIR=ON` explicit in all four "Vanilla LLVM" jobs, so a missing MLIR now fails the job instead of silently building without it.

## Not completed as planned

The inlineMLIR PR is not yet merged but it is under review now. I hope to have it merged soon. The `MLIRContext` is not yet owned by codegen. This does not block Milestone 2, it will be done as part of it.

## Adjustments for Milestone 2

The first days of Milestone 2 will overlap with landing the inlineMLIR PR, after which I start on the AST visitor emitting `func` and `arith` for the BetterC subset.

## What I learnt

These resources helped me during this milestone:

- **[MLIR: A Compiler Infrastructure for the End of Moore's Law](https://arxiv.org/abs/2002.11054)** (paper).
  This paper explained the core idea of why MLIR exists as a compiler
  infrastructure, and I really enjoyed the new approaches it presents for
  modern compilers. I especially liked the parts about progressive lowering
  and about representing programs at a high level.

- **[How Slow is MLIR](https://www.youtube.com/watch?v=7qvVMUSxqz4)** (talk).
  This talk taught me how MLIR works internally. I watched it with the MLIR
  source code open: I paused the video, found the data structure being
  discussed in the code, and tried to reason about it myself. This was very
  helpful. I also learned the trade-offs of a higher-level compiler
  infrastructure compared to LLVM.

- **[CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)** (official guide).
  I used it to learn CMake properly, which helped me understand and fix the
  failing CI jobs.

I also used the [D wiki page on `LDC_inline_ir`](https://wiki.dlang.org/LDC_inline_IR)
to understand the existing helpers, and the
[forum discussion](https://forum.dlang.org/thread/dxqcrgvcurgjemvyxrdb@forum.dlang.org)
about an earlier attempt to add MLIR support to LDC. Both helped me move
faster in local development.


## Links

- Milestones document: https://github.com/asindarov/mlir-support-for-D/blob/main/saoc-mislestones.md
- PR #5300, build integration (merged): https://github.com/ldc-developers/ldc/pull/5300
- PR #5295, first draft of the inlineMLIR feature (closed, split into #5300 and #5307): https://github.com/ldc-developers/ldc/pull/5295
- PR #5307, inlineMLIR feature (under review): https://github.com/ldc-developers/ldc/pull/5307
- Weekly forum updates:
  1. Week 1 (September 22): https://forum.dlang.org/post/yvvdzhkqapjfjwnpnkom@forum.dlang.org
  2. Week 2 (September 29): https://forum.dlang.org/post/qypgwokbwxtqxdsvzqcp@forum.dlang.org
  3. Week 3 (October 7): https://forum.dlang.org/post/kmszllznwsjrhywhjmli@forum.dlang.org
  4. Week 4 (October 15): https://forum.dlang.org/post/mxxqttxcjkcmfnrwgxsx@forum.dlang.org
