# Experimental cwPRF mqRPMT optimizations

These files are intentionally outside the production build. They provide a
safe place to measure optimization ideas before changing
`source/two_party/cwprf_mqrpmt.cpp`.

The benchmark compares:

- `baseline`: existing hash-to-`EC25519Point` path, followed by X25519.
- `current-parallel`: current Taihang wrapper path with the configured OpenMP
  parallel loop; this is the production-code reference row.
- `fused-direct`: hashes directly into a fixed 32-byte buffer and calls the
  public `x25519_scalar_mulx` primitive without temporary point allocation.
- `persistent-openmp`: the fused kernel inside a persistent OpenMP region.
- `chunked-pipeline`: a bounded producer/consumer pipeline that hashes chunks
  while the consumer performs X25519 multiplication. This models computation
  and transport overlap; it does not open a socket.

The benchmark also uses fixed-size point buffers and a local allocation-free
BloomFilter implementation. It computes both protocol layers (four total
X25519 batches) and checks the expected half-set intersection.

Build the optional experiment from the repository root:

```sh
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release \
  -DTAIHANG_PSO_BUILD_TESTS=OFF -DTAIHANG_PSO_BUILD_EXPERIMENTS=ON
cmake --build build-release --target bench_cwprf_mqrpmt_optimized_two_party --parallel
```

Run with `set_log2_size` and `threads` arguments:

```sh
./build-release/bench_cwprf_mqrpmt_optimized_two_party 16 1
./build-release/bench_cwprf_mqrpmt_optimized_two_party 16 2
```

The experiment is disabled by default and does not replace the production protocol.
