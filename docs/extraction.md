# Extraction record

Source: `RWC-Lab/taihang-primitives` at `637dc10393ae21c9aec5523aa80fa8ab44da0e69`.

A fresh local clone was filtered with `git filter-repo --path ...` using the
paths below. The original repository's history was not rewritten. Filtering
preserves relevant authors, dates, and messages, but creates new commit IDs.
The current files were then moved to `two_party` directories and their public
namespaces updated. Shared cryptographic primitives remain in the source project.

Included historical paths:

```text
include/taihang/mpc/pso/
source/mpc/pso/
include/taihang/mpc/psi/cwprf_psi.hpp
source/mpc/psi/cwprf_psi.cpp
include/taihang/mpc/rpmt/cwprf_mqrpmt.hpp
source/mpc/rpmt/cwprf_mqrpmt.cpp
experimental/
.gitignore
.gitattributes
LICENSE
tests/test_cwprf_mqrpmt.cpp
tests/test_cwprf_psi.cpp
tests/test_mqrpmt_pso.cpp
tests/test_mqrpmt_private_id.cpp
benchmarks/bench_cwprf_mqrpmt.cpp
benchmarks/bench_cwprf_psi.cpp
benchmarks/bench_mqrpmt_pso.cpp
benchmarks/bench_mqrpmt_private_id.cpp
```

The experimental optimization harness was subsequently removed. Its historical
paths above describe the original extraction; the maintained benchmarks measure
only the library implementations.
