<p align="center">
  <img src="https://raw.githubusercontent.com/skelf-labs/.github/main/profile/assets/skelf-banner.png" alt="Skelf Labs: open frontier research, built in Scotland" width="100%">
</p>

**Skelf Labs is an open-research AI lab in Scotland.** We work across the whole stack: the models, the GPU runtimes
that train and serve them, the silicon they run on, the RL environments and data that teach them, and the assurance
that lets others trust them. We release
code, environments and results so anyone can check the work, including the experiments that didn't pan out.

## Public releases

**[gpuemu](https://github.com/skelf-labs/gpuemu)** · GPU & runtime<br>
Correctness testing for CUDA and Triton kernels: operator-aware input fuzzing, CPU reference checks and replayable failures. Its evaluation corpus, [gpuemu-corpus](https://github.com/skelf-labs/gpuemu-corpus), is public: 26 operations, 10 seeded bugs and 16 correct controls.

**[numaperf](https://github.com/skelf-labs/numaperf)** · GPU & runtime<br>
A NUMA-first runtime for latency-critical Rust: explicit memory placement, thread pinning and work scheduling, so you can find out whether NUMA is behind your p99. [Site](https://numaperf.skelfresearch.com) · [docs](https://docs.skelfresearch.com/numaperf).

**[waremax](https://github.com/darg-labs/waremax)** · RL environments<br>
A deterministic warehouse world for reinforcement learning: versioned Gymnasium environments, baselines over 30 seeds with confidence intervals, and an experimental tool interface for LLM agents scored by the simulator, not a judge. Its v1 scenarios are selected for measured headroom, using simulator forks to bound how much better dispatching could be ([method](https://github.com/darg-labs/waremax/blob/main/docs/headroom.md)).

**[opsgym](https://github.com/skelf-labs/opsgym)** · RL environments<br>
Procedural operations-research tasks (scheduling, routing, packing, rostering, batching and perturb-and-repair) with exact verifiers scored against a solver-certified optimum. Gymnasium, reasoning-gym and verifiers interfaces.

## Research areas

- **Models.** Architectures that store what they know in addressable memory, model edits as typed and verifiable programs, and small specialised models that run on the CPUs people already own.
- **GPU & runtime.** Kernel correctness, serving runtimes, and the communication and low-precision layers of large-scale training.
- **Silicon.** Accelerators designed for inference first and for agents first.
- **RL environments & data.** Worlds that check their own answers: deterministic environments where success is measured rather than judged, for classical RL and for language-model agents using tools, with strong non-learned baselines and the data they produce.
- **Assurance.** Evidence that models and agents behave as claimed: catching weight theft and tampering, watching agents in production, and open risk-data standards, so smaller model builders can ship with confidence. This is where the lab's research meets industry.

## How we work

- **Runnable research.** A result ships with the code and benchmark behind it.
- **Measured claims.** We say what was compared with what, on which hardware.
- **Standard interfaces.** Environments plug into the tools people already train with.
- **Open licences.** Releases are MIT or Apache-2.0.

## Why Scotland

Scotland's universities have a long habit of giving their research tools away: Edinburgh's DEC-10 Prolog,
Festival speech synthesis and Moses machine translation, and Glasgow's Terrier search engine all travelled far
beyond the places that built them. We work in that tradition.

*Skelf* is Scots for a thin layer, a lamina or a splinter. We build the stack one layer at a time.

## Contribute

Every public release is open to contributions. Comment on an issue to claim it.

**Pick a track:**

- **GPU kernel correctness** (gpuemu, gpuemu-corpus; Rust and Python): [good first issues](https://github.com/search?q=repo:skelf-labs/gpuemu+repo:skelf-labs/gpuemu-corpus+is:issue+is:open+label:%22good+first+issue%22&type=issues)
- **Hardware-aware systems** (numaperf; Rust): [good first issues](https://github.com/search?q=repo:skelf-labs/numaperf+is:issue+is:open+label:%22good+first+issue%22&type=issues)
- **RL environments** (opsgym; Python): [good first issues](https://github.com/search?q=repo:skelf-labs/opsgym+is:issue+is:open+label:%22good+first+issue%22&type=issues)
- **No code: awesome lists** ([GPU kernel correctness](https://github.com/skelf-labs/awesome-gpu-kernel-correctness), [GPU simulators](https://github.com/skelf-labs/awesome-gpu-simulators)): [list entries](https://github.com/search?q=repo:skelf-labs/awesome-gpu-kernel-correctness+repo:skelf-labs/awesome-gpu-simulators+is:issue+is:open+label:%22good+first+issue%22&type=issues)
- **Integrations** (KernelBench, BackendBench, pytest, TRL, lm-evaluation-harness, Inspect AI): [integration issues](https://github.com/search?q=org:skelf-labs+is:issue+is:open+label:integration&type=issues)

Ready for something bigger? See [help wanted](https://github.com/search?q=org:skelf-labs+is:issue+is:open+label:%22help+wanted%22&type=issues).

**Finished one? Try a second project:**

- **gpuemu + gpuemu-corpus:** the corpus is gpuemu's companion dataset (seeded kernel bugs and correct controls) and its CI re-runs gpuemu's verdicts on every push, so a change in one is checked in the other.
- **gpuemu + awesome-gpu-kernel-correctness:** after working on one correctness tool, you know what belongs in the list of the others.
- **gpuemu + numaperf:** both are hardware-aware systems work in Rust, about how code really behaves on the machine it runs on (GPU kernels in one, NUMA memory placement and thread pinning in the other).
- **opsgym + [waremax](https://github.com/darg-labs/waremax):** both are verifier-scored Gymnasium environments; opsgym's README calls waremax its long-horizon counterpart.

Merged a pull request? Add yourself to **[Skelf Labs talent](https://github.com/skelf-labs/talent)**, where your page links your merged work ([how to join](https://github.com/skelf-labs/talent/blob/main/JOINING.md)). More in the [contributing guide](https://github.com/skelf-labs/.github/blob/main/CONTRIBUTING.md) and [standing out as a contributor](https://github.com/skelf-labs/.github/blob/main/STANDING-OUT.md).

## Contributors

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/ShashankS1011"><img src="https://github.com/ShashankS1011.png?size=96" width="48" height="48" alt="ShashankS1011" title="ShashankS1011"></a>
<a href="https://github.com/RishiGoswami-code"><img src="https://github.com/RishiGoswami-code.png?size=96" width="48" height="48" alt="RishiGoswami-code" title="RishiGoswami-code"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/search?q=org%3Askelf-labs+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues) or say hello in [Discussions](https://github.com/orgs/skelf-labs/discussions).

<!-- contributors:end -->
