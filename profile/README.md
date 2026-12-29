<p align="center">
  <img src="https://raw.githubusercontent.com/skelf-labs/.github/main/profile/assets/skelf-banner.png" alt="Skelf Labs: open frontier research, built in Scotland" width="100%">
</p>

**Skelf Labs is an open-research AI lab in Scotland.** We work across the whole stack: the models, the GPU runtimes
that train and serve them, the silicon they run on, the RL environments and data that teach them, and the assurance
that lets others trust them. We release
code, environments and results so anyone can check the work, including the experiments that didn't pan out.

## Public releases

**[gpuemu](https://github.com/skelf-labs/gpuemu)** · GPU & runtime<br>
Correctness testing for CUDA and Triton kernels: operator-aware input fuzzing, CPU reference checks and replayable failures. Its evaluation corpus, [gpuemu-corpus](https://github.com/skelf-labs/gpuemu-corpus) ([docs](https://skelf-labs.github.io/gpuemu-corpus/)), is public: 26 operations, 10 seeded bugs and 16 correct controls. [Docs](https://skelf-labs.github.io/gpuemu/).

**[numaperf](https://github.com/skelf-labs/numaperf)** · GPU & runtime<br>
A NUMA-first runtime for latency-critical Rust: explicit memory placement, thread pinning and work scheduling, so you can find out whether NUMA is behind your p99. [Docs](https://skelf-labs.github.io/numaperf/).

**[smid](https://github.com/skelf-labs/smid)** · GPU & runtime<br>
Rust research libraries that compile one known LLM deployment into a sealed, checkable `.smid` bundle under an exact-quality contract. Best retained result so far: 0.356× tuned vLLM throughput on one NVIDIA L4 at matched quality, published as a negative result ([receipts](https://github.com/skelf-labs/smid/blob/main/CLAIMS.md)). [Docs](https://skelf-labs.github.io/smid/).

**[obuka](https://github.com/skelf-labs/obuka)** · GPU & runtime<br>
A Rust control plane and PyTorch SDK that plans collective topology, gradient overlap and FP8 together for multi-GPU training. Early: single runs per arm on shared hosts, and the README lists what the measured speedups do and don't show ([claims](https://github.com/skelf-labs/obuka/blob/main/CLAIMS.md)). [Docs](https://skelf-labs.github.io/obuka/).

**[gpuabi](https://github.com/skelf-labs/gpuabi)** · GPU & runtime<br>
A small, versioned interface between LLM serving front-ends and an inference loop that stays on the GPU, for NVIDIA and AMD. Pre-alpha: the CPU mock backend passes its 96 tests, and no real-weight inference has run yet. [Docs](https://skelf-labs.github.io/gpuabi/).

**[waremax](https://github.com/darg-labs/waremax)** · RL environments<br>
A deterministic warehouse world for reinforcement learning: versioned Gymnasium environments, baselines over 30 seeds with confidence intervals, and an experimental tool interface for LLM agents scored by the simulator, not a judge. Its v1 scenarios are selected for measured headroom, using simulator forks to bound how much better dispatching could be ([method](https://github.com/darg-labs/waremax/blob/main/docs/headroom.md)). [Docs](https://darg-labs.github.io/waremax/).

**[opsgym](https://github.com/skelf-labs/opsgym)** · RL environments<br>
Procedural operations-research tasks (scheduling, routing, packing, rostering, batching and perturb-and-repair) with exact verifiers scored against a solver-certified optimum. Gymnasium, reasoning-gym and verifiers interfaces. [Docs](https://skelf-labs.github.io/opsgym/).

## Curated lists

- **[Awesome GPU Kernel Correctness](https://github.com/skelf-labs/awesome-gpu-kernel-correctness)**: open tools, benchmarks and papers for checking that GPU kernels compute the right answer (fuzzers, oracles, race and floating-point checkers, verifiers).
- **[Awesome GPU Simulators](https://github.com/skelf-labs/awesome-gpu-simulators)**: open GPU simulators, emulators, CPU back ends, performance models and papers for running GPU code without the GPU.

Both lists include our own projects. Those entries are marked as ours and meet the same inclusion criteria as every other entry. Suggestions are welcome as pull requests.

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

### Contributor tracks

Each track is a discussion thread for a kind of engineer you might want to become, with a ladder of tickets from a first PR to stretch work:

- [GPU kernel engineer](https://github.com/orgs/skelf-labs/discussions/18): CUDA, Triton and PTX correctness (gpuemu, gpuemu-corpus)
- [LLM inference engineer](https://github.com/orgs/skelf-labs/discussions/19): serving runtimes, bundles and quantisation (gpuabi, smid)
- [Distributed training engineer](https://github.com/orgs/skelf-labs/discussions/20): collectives, overlap and FP8 (obuka)
- [Systems performance engineer](https://github.com/orgs/skelf-labs/discussions/21): NUMA, latency and Rust runtimes (numaperf)
- [RL environments engineer](https://github.com/orgs/skelf-labs/discussions/22): verifiable worlds and baselines (opsgym)
- [Research and evaluation engineer](https://github.com/orgs/skelf-labs/discussions/23): benchmarks, receipts and controls (every project)
- [Agent integration engineer](https://github.com/orgs/skelf-labs/discussions/24): MCP, plugins and coding agents (every project)
- [Curator and technical writer](https://github.com/orgs/skelf-labs/discussions/25): lists, docs and tutorials, little or no code (the awesome lists)

Start with [Pick a track](https://github.com/orgs/skelf-labs/discussions/26), browse the [roadmap board](https://github.com/orgs/skelf-labs/projects/1), or grab a small ticket from the [good-first-issue roundup](https://github.com/orgs/skelf-labs/discussions/27). Integrations with tools people already use (KernelBench, BackendBench, pytest, TRL, lm-evaluation-harness, Inspect AI) are labelled [`integration`](https://github.com/search?q=org:skelf-labs+is:issue+is:open+label:integration&type=issues).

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
<a href="https://github.com/atirupati7"><img src="https://github.com/atirupati7.png?size=96" width="48" height="48" alt="atirupati7" title="atirupati7"></a>
<a href="https://github.com/ShashankS1011"><img src="https://github.com/ShashankS1011.png?size=96" width="48" height="48" alt="ShashankS1011" title="ShashankS1011"></a>
<a href="https://github.com/k48561276-a11y"><img src="https://github.com/k48561276-a11y.png?size=96" width="48" height="48" alt="k48561276-a11y" title="k48561276-a11y"></a>
<a href="https://github.com/GodBoii"><img src="https://github.com/GodBoii.png?size=96" width="48" height="48" alt="GodBoii" title="GodBoii"></a>
<a href="https://github.com/vashisht-k"><img src="https://github.com/vashisht-k.png?size=96" width="48" height="48" alt="vashisht-k" title="vashisht-k"></a>
<a href="https://github.com/zakehowell"><img src="https://github.com/zakehowell.png?size=96" width="48" height="48" alt="zakehowell" title="zakehowell"></a>
<a href="https://github.com/sapeyasapeya-create"><img src="https://github.com/sapeyasapeya-create.png?size=96" width="48" height="48" alt="sapeyasapeya-create" title="sapeyasapeya-create"></a>
<a href="https://github.com/RishiGoswami-code"><img src="https://github.com/RishiGoswami-code.png?size=96" width="48" height="48" alt="RishiGoswami-code" title="RishiGoswami-code"></a>
<a href="https://github.com/Boulea7"><img src="https://github.com/Boulea7.png?size=96" width="48" height="48" alt="Boulea7" title="Boulea7"></a>
<a href="https://github.com/gravion-ux"><img src="https://github.com/gravion-ux.png?size=96" width="48" height="48" alt="gravion-ux" title="gravion-ux"></a>
<a href="https://github.com/jay23606"><img src="https://github.com/jay23606.png?size=96" width="48" height="48" alt="jay23606" title="jay23606"></a>
<a href="https://github.com/hudakjakub"><img src="https://github.com/hudakjakub.png?size=96" width="48" height="48" alt="hudakjakub" title="hudakjakub"></a>
<a href="https://github.com/zaiduuxd"><img src="https://github.com/zaiduuxd.png?size=96" width="48" height="48" alt="zaiduuxd" title="zaiduuxd"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/search?q=org%3Askelf-labs+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues), take an item from the [roadmap](https://github.com/orgs/skelf-labs/projects/1) or say hello in [Discussions](https://github.com/orgs/skelf-labs/discussions).

<!-- contributors:end -->
