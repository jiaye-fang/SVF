# Merge of upstream SVF 4bcb60bc, December 2026

The branch `merge/upstream-4bcb60bc` brings this fork from upstream 12ad5994 (2026-10-06)
to 4bcb60bc (2026-12-14), 75 commits. `main` (3f8522ae) has not moved. The commits:

| Commit | What |
|---|---|
| bf0e3ee5 | the merge; parents are `main` and upstream 4bcb60bc |
| fb8bdf8f | drops our extra edge for `realloc`, which clashes with upstream's new model |
| the commit after it | this file |

The tag `toolchain-upgrade-2026-12` marks the end of the branch.

## Merging it into `main`

`main` is an ancestor, so this is a fast-forward. No merge commit has to be made by hand.

    git fetch origin
    git merge-base --is-ancestor origin/main origin/merge/upstream-4bcb60bc && echo ok
    git checkout main && git merge --ff-only origin/merge/upstream-4bcb60bc
    git push origin main

If the first check does not print `ok`, `main` has moved: merge it into the branch first
and repeat the tests below.

## What changes for code that uses SVF

- `SVFIR` is now `PAG`, `SVFIRBuilder` is `PAGBuilder`; headers are renamed too
  (`Graphs/PAG.h`, `SVF-LLVM/PAGBuilder.h`).
- The result of `realloc` is a new object. Upstream copies the contents of the old block
  into it. Before, this fork said that the result can also be the old object.
- An allocator with the annotation `REALLOC_HEAP_RET` now needs `ReallocPtr:ArgN` as well.
  `__rust_realloc` and `__rg_realloc` in `extapi.c` have it.

## How the conflicts were resolved

| Place | Resolution |
|---|---|
| `LLVMModule.{h,cpp}` | ours: models of C functions are imported with `llvm::Linker`, and the module set knows whether it owns its modules. Upstream had only reindented the code that ours replaces. |
| `PAGExtAPI`, `realloc` | upstream's. The merge commit still kept our edge from the old pointer to the result; fb8bdf8f removes it. With both, the result had two definitions, and `VFG.h:479` stopped every flow-sensitive analysis on programs that call `realloc`. |
| `AEDetector` | upstream's; it covers our patch for GEPs that yield the base object. The three smaller changes listed below stay. |
| `PointerAnalysisImpl` | our checks when results are read from a file stay |

## Local patches that remain

`git diff 4bcb60bc merge/upstream-4bcb60bc -- svf svf-llvm` shows them all.

| Patch | Where |
|---|---|
| Import of `extapi` functions through the linker; module ownership | `LLVMModule.{h,cpp}` |
| Entries for Rust's allocator (`__rust_*`, `__rg_*`) | `extapi.c` |
| A GEP on a pointer with a constant byte offset other than 0 may reach every field | `PAGBuilder.cpp`, `computeGepOffset` |
| Optional check for `noalias` arguments in alias queries | `NoAliasChecker.h`, `LLVMNoAliasChecker.*`, `PointerAnalysisImpl.*` |
| `isUnsafeInst` and `isNoAlias` | `LLVMUtil.*` |
| Node numbers start again when the PAG is released | `PAG.h` |
| `extapi.bc` is also searched next to rustc and in LLVM's `lib` | `ExtAPI.cpp` |
| Type inference skips a `memcpy` it cannot read instead of aborting | `ObjTypeInference.cpp` |
| `SAFE_BUFACCESS` with an unknown size or an unexpected overflow is a warning; `llvm.memset.p0.i64` is checked | `AEDetector.cpp` |

## Test-Suite

Built with LLVM 21.1.0 and GCC 11 on x86-64 Linux. Each entry is the number of failed tests.

| Version | Suite 1e1b249d (2,971 tests) | Suite a9e2e57e (2,575 tests) |
|---|---|---|
| `main`, 3f8522ae | 148 | 9 |
| the merge, bf0e3ee5 | 20 | 8 |
| **fb8bdf8f** | **5** | **5** |
| upstream 4bcb60bc | 0 | 0 |

The five are one program, `basic_c_tests/field-ptr-arith-constIdx.c`, in one WPA and four CFL
variants. It contains `EXPECTEDFAIL_MAYALIAS(*p,&b)`: upstream is known to miss this alias. Our
rule for GEPs with a constant byte offset finds it, and the test reports that as a failure. So
these five are expected, and they fail on `main` too. No test fails on the branch that passes on
`main`.

To run the suite:

- Use a clean checkout for every run (`git clean -fdxq` in `Test-Suite`). A run leaves
  `*.pre.bc` files behind, and CMake registers them as extra tests.
- The build directory must be called `Release-build`, or a link of that name must point to it;
  `cfl_tests` look for it.
- Run `diff_tests-wr-ander` alone and with one job. These tests write to shared files.
  `ctest -E diff_tests-wr-ander -j 24`, then `ctest -R diff_tests-wr-ander -j 1`.

## Not tested

The Test-Suite with LLVM 22 and 23, and Windows. With LLVM 23.1.8 the branch was only built, and
it needed two small compatibility headers for things that LLVM 23 removed
(`UnifyFunctionExitNodes.h` and `DITypeRefArray`).
