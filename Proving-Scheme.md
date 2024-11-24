# Jolt

## Case Study 1

Upgrading to new version is generating more trace length and prover time taken. Details below.

For the following compute.
```rust
fn add(a: u64, b: u64) -> u64 {
    a + b
}
```

### Previous

When using default dependency with previous version of Jolt.

```shell
[dependencies]
jolt = { package = "jolt-sdk", git = "https://github.com/a16z/jolt", features = ["host"] }
...

name = "jolt-core"
version = "0.1.0"
source = "git+https://github.com/a16z/jolt#2e9002d74753d02a8f4ef442184acbeafc220b0d"

name = "jolt-sdk"
version = "0.1.0"
source = "git+https://github.com/a16z/jolt#2e9002d74753d02a8f4ef442184acbeafc220b0d"
```

The benchmark result for add operation:

```shell
SRS Compute and Guest Program Compile Time 26.423080166s

Trace length: 141
Prover Time 726.201625ms
Proof Size 266277

Verify Time 40.219625ms

isProofValid: true
Total Time Elapsed: (build + prove + verify) 27.18973875s
```

### Latest
When using the updated commit hash and using latest toolchain using [this](https://github.com/a16z/jolt/pull/510).

```shell
[dependencies]
jolt = { package = "jolt-sdk", git = "https://github.com/a16z/jolt", rev="dd9e5c4bcf36ffeb75a576351807f8d86c33ec66", features = ["host"] }

...

name = "jolt-core"
version = "0.1.0"
source = "git+https://github.com/a16z/jolt?rev=dd9e5c4bcf36ffeb75a576351807f8d86c33ec66#dd9e5c4bcf36ffeb75a576351807f8d86c33ec66"

name = "jolt-sdk"
version = "0.1.0"
source = "git+https://github.com/a16z/jolt?rev=dd9e5c4bcf36ffeb75a576351807f8d86c33ec66#dd9e5c4bcf36ffeb75a576351807f8d86c33ec66"
```
The benchmark result for add operation:

```shell
SRS Compute and Guest Program Compile Time 34.407648917s

Trace length: 282
Prover Time 921.962916ms
Proof Size 115557

Verify Time 36.038667ms

isProofValid: true
Total Time Elapsed: (build + prove + verify) 35.36605075s
```

### Conclusion
Why the trace length increased and subsequently the prover time on latest version?