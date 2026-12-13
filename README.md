# Taihang PSO

Taihang PSO is a C++20 library of private set operations built on Taihang Core
and Taihang Primitives. It currently implements **two-party** protocols only.
Multiparty protocols are planned; they are not implemented yet.

## Implemented two-party modules

| Module | Capability |
| --- | --- |
| `cwprf_mqrpmt` | cwPRF-based multi-query reverse private membership testing |
| `cwprf_psi` | cwPRF-based private set intersection |
| `mqrpmt_pso` | Intersection, union, intersection cardinality, and cardinality-sum |
| `mqrpmt_private_id` | Private-ID using VOLE-based OPRF and mqRPMT-based PSU |

OT, OPRF, VOLE, and OKVS remain in Taihang Primitives. Algebra, symmetric
cryptography, networking, and data structures remain in Taihang Core.

## Layout and naming

```text
taihang-pso/
├── include/taihang/pso/two_party/
├── source/two_party/
├── tests/two_party/
├── benchmarks/two_party/
└── experimental/two_party/
```

Public namespaces follow `taihang::pso::two_party::<construction>`.
Future multiparty implementations will use `multi_party/` and
`taihang::pso::multi_party`. No empty multiparty API is provided now.
The library target is `taihang::pso`; executable names end in `_two_party`,
and CTest names start with `two_party.`.

## Build and test

Requirements: CMake 3.21+, C++20, and the dependencies required by Taihang Core
(OpenSSL, OpenMP, and xxHash). GoogleTest is needed only when tests are enabled.
Use the companion primitives checkout after the PSO extraction, which exports
`taihang::primitives`.

The default source layout is:

```text
parent-directory/
├── taihang-core/
├── taihang-primitives/
└── taihang-pso/
```

From this repository:

```sh
cmake -S . -B build
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

Tests and benchmarks default to ON for a standalone build and OFF when embedded.
Dependency test and benchmark suites default to OFF. The default Debug build
keeps assertion-based contract tests enabled. For performance measurements:

```sh
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release -DTAIHANG_PSO_BUILD_TESTS=OFF
cmake --build build-release --parallel
./build-release/bench_cwprf_mqrpmt_two_party
```

Options: `TAIHANG_PSO_BUILD_TESTS`, `TAIHANG_PSO_BUILD_BENCHMARKS`, and
`TAIHANG_PSO_BUILD_EXPERIMENTS` (default OFF). Override source locations with
`TAIHANG_PRIMITIVES_DIR` and `TAIHANG_CORE_DIR`. These are source-tree builds;
this repository does not yet provide an installed CMake package.

## Use from CMake and C++

```cmake
add_subdirectory(path/to/taihang-pso)
target_link_libraries(my_target PRIVATE taihang::pso)
```

```cpp
#include <taihang/pso/two_party/cwprf_psi.hpp>
namespace psi = taihang::pso::two_party::cwprf_psi;
```

The old `<taihang/mpc/pso/...>` includes and `taihang::mpc::<PSO construction>`
namespaces have moved to this repository and the explicit `two_party` namespace.
Update consumers accordingly; primitives no longer contains these modules.

## Protocol assumptions

This is research software. Each protocol's assumptions, output recipients,
parameters, and probabilistic modes are specified by its public header.
Extraction and naming do not change those assumptions or imply a security audit.

## Origin and license

PSO history was extracted from Taihang Primitives, including earlier PSI and
mqRPMT paths. See [the extraction record](docs/extraction.md). Original authorship
and the MIT license are retained. Cite the relevant construction papers and the
software revision used in experiments.
