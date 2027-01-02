# Awesome Code Sandboxing

A curated list of open source isolation layers, runtimes and research for running untrusted and AI-generated code: microVMs, application kernels, Linux process sandboxes, OS sandboxes on macOS and Windows, WebAssembly runtimes, code-execution sandboxes for agents, and the escape research that tests them.

More and more code is run by people who did not write it and have not read it: a coding agent runs the script it just generated, an evaluation harness runs thousands of model answers, a plugin system loads a module from a stranger. Each of these needs a boundary between the code and everything else on the machine: its files, its network, its credentials and its kernel. Those boundaries come in layers with very different strengths and costs. A hardware-virtualised microVM gives the code its own kernel; an application kernel such as gVisor intercepts its system calls; namespaces, seccomp and Landlock restrict an ordinary Linux process; a WebAssembly runtime gives it no direct access to the host at all. This list is organised by those layers, so you can see what each one isolates, and it ends with the research that measures how well they hold, including recent work on AI agents that try to escape.

Only open source projects and freely readable documentation and papers are listed. Hosted sandbox services without open source code are out of scope.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" or "(maintained by the list authors' affiliates)" are disclosed; see [Disclosure](#disclosure).

## Contents

- [MicroVMs and lightweight virtual machines](#microvms-and-lightweight-virtual-machines)
- [Application kernels and hardened container runtimes](#application-kernels-and-hardened-container-runtimes)
- [Linux process sandboxing](#linux-process-sandboxing)
- [macOS, Windows and BSD sandboxes](#macos-windows-and-bsd-sandboxes)
- [WebAssembly and language-level sandboxes](#webassembly-and-language-level-sandboxes)
- [Code-execution sandboxes for AI agents](#code-execution-sandboxes-for-ai-agents)
- [Filesystem and network isolation](#filesystem-and-network-isolation)
- [Escape research and papers](#escape-research-and-papers)
- [Related lists](#related-lists)

## MicroVMs and lightweight virtual machines

- [Apple container](https://github.com/apple/container) - Tool for creating and running Linux containers on Apple silicon Macs, each inside its own lightweight virtual machine.
- [Cloud Hypervisor](https://github.com/cloud-hypervisor/cloud-hypervisor) - Virtual machine monitor written in Rust for modern cloud workloads, with a small device model and a focus on security.
- [crosvm](https://github.com/google/crosvm) - Virtual machine monitor from ChromeOS that runs each virtual device in its own sandboxed process.
- [Firecracker](https://github.com/firecracker-microvm/firecracker) - Virtual machine monitor from AWS that starts minimal microVMs in a fraction of a second, used to isolate serverless functions and untrusted code.
- [Hyperlight](https://github.com/hyperlight-dev/hyperlight) - Lightweight virtual machine manager meant to be embedded in an application, running untrusted functions in micro VMs that have no operating system kernel.
- [Kata Containers](https://github.com/kata-containers/kata-containers) - OCI container runtime that runs each container or pod inside a lightweight virtual machine with its own kernel.
- [libkrun](https://github.com/libkrun/libkrun) - Dynamic library that gives a program virtualization-based process isolation by running it in a minimal KVM or Hypervisor.framework microVM.

## Application kernels and hardened container runtimes

- [gVisor](https://github.com/gvisor/gvisor) - Application kernel written in Go that implements the Linux system call interface in user space, so container workloads do not talk to the host kernel directly.
- [LiteBox](https://github.com/microsoft/litebox) - Security-focused library operating system from Microsoft that narrows the interface between a workload and the host, for kernel-mode and user-mode execution.
- [Sysbox](https://github.com/nestybox/sysbox) - OCI runtime that strengthens container isolation with Linux user namespaces, so containers can run system software without privileged mode.
- [zviz](https://github.com/tokenshore/zviz) - OCI-compatible container runtime written in Zig that blocks dangerous system calls with seccomp, drops all capabilities and applies a Landlock ruleset by default (maintained by the list authors).

## Linux process sandboxing

- [bubblewrap](https://github.com/containers/bubblewrap) - Unprivileged sandboxing tool that builds a new mount namespace and runs a process inside it, used by Flatpak and several coding agents.
- [isolate](https://github.com/ioi/isolate) - Sandbox for running untrusted programs with limits on time, memory and files, built for the International Olympiad in Informatics and other programming contests.
- [landrun](https://github.com/Zouuup/landrun) - Command-line tool that runs any Linux process in an unprivileged sandbox with Landlock filesystem and network rules.
- [Landlock documentation](https://docs.kernel.org/userspace-api/landlock.html) - Linux kernel documentation for Landlock, the security module that lets an unprivileged process restrict its own filesystem and network access.
- [libseccomp](https://github.com/seccomp/libseccomp) - Library that provides a portable, high-level interface to the Linux kernel's seccomp system call filtering.
- [Minijail](https://github.com/google/minijail) - Sandboxing and containment tool from Google, used in ChromeOS and Android, that runs a program with namespaces, seccomp filters and dropped privileges.
- [nsjail](https://github.com/google/nsjail) - Process isolation tool from Google that combines Linux namespaces, cgroups, resource limits and seccomp-bpf filters.
- [rust-landlock](https://github.com/landlock-lsm/rust-landlock) - Rust library from the Landlock maintainers for sandboxing a program with Landlock rules.
- [Sandboxed API](https://github.com/google/sandboxed-api) - Google project that generates sandboxes for C and C++ libraries, so a library runs in a separate restricted process.
- [Seccomp BPF documentation](https://docs.kernel.org/userspace-api/seccomp_filter.html) - Linux kernel documentation for seccomp filters, which restrict the system calls a process may make.

## macOS, Windows and BSD sandboxes

- [AppContainer isolation](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainer-isolation) - Microsoft documentation for AppContainer, the Windows mechanism that runs a process with restricted access to files, the registry, the network and other processes.
- [Capsicum](https://man.freebsd.org/cgi/man.cgi?query=capsicum&sektion=4) - FreeBSD manual page for Capsicum, a capability mode in which a process can use only the file descriptors it already holds.
- [pledge](https://man.openbsd.org/pledge.2) - OpenBSD manual page for pledge, the system call with which a process limits itself to named groups of system calls.
- [Sandbox Runtime](https://github.com/anthropics/sandbox-runtime) - Tool from Anthropic that enforces filesystem and network restrictions on a command, using sandbox-exec (Seatbelt) on macOS and bubblewrap on Linux.
- [Sandboxie](https://github.com/sandboxie-plus/Sandboxie) - Sandbox for Windows that runs programs in an isolated environment and keeps their changes away from the rest of the system.
- [Windows Sandbox](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/) - Microsoft documentation for Windows Sandbox, a disposable desktop environment in a lightweight virtual machine for running untrusted software.

## WebAssembly and language-level sandboxes

- [kungfu](https://github.com/agentskillspro/kungfu) - Self-hosted tool for scanning and serving Agent Skills that runs WebAssembly skills under Wasmtime with a CPU budget (maintained by the list authors' affiliates).
- [Monty](https://github.com/pydantic/monty) - Python interpreter written in Rust from Pydantic for running code written by AI models without access to the host.
- [Pyodide](https://github.com/pyodide/pyodide) - Python distribution compiled to WebAssembly that runs in the browser and Node.js, often used to execute model-generated Python.
- [RLBox](https://github.com/PLSysSec/rlbox) - Framework used in Firefox for sandboxing third-party C libraries with WebAssembly and checking the data that crosses the boundary.
- [WAMR](https://github.com/wasm-micro-runtime/wasm-micro-runtime) - WebAssembly Micro Runtime, a small interpreter, ahead-of-time and JIT runtime for embedded and edge devices.
- [WasmEdge](https://github.com/WasmEdge/WasmEdge) - WebAssembly runtime from the CNCF for cloud-native, edge and serverless applications.
- [Wasmer](https://github.com/wasmerio/wasmer) - WebAssembly runtime that runs WASI and WASIX programs in sandboxes, with embeddings for many languages.
- [Wasmtime](https://github.com/bytecodealliance/wasmtime) - WebAssembly runtime from the Bytecode Alliance, built with a focus on security and standards compliance and used as a sandbox by many plugin systems.
- [workerd](https://github.com/cloudflare/workerd) - JavaScript and WebAssembly runtime behind Cloudflare Workers, which runs many tenants' code in V8 isolates.

## Code-execution sandboxes for AI agents

- [Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) - Kubernetes project that adds a Sandbox resource for isolated, stateful, single-instance workloads such as agent runtimes, with gVisor or Kata isolation.
- [Arrakis](https://github.com/abshkbh/arrakis) - Self-hosted sandbox for AI agent code execution and computer use, built on microVMs with snapshot and restore.
- [Cua](https://github.com/trycua/cua) - Open source infrastructure for computer-use agents, with sandboxed macOS, Linux and Windows virtual machines and benchmarks.
- [Daytona](https://github.com/daytonaio/daytona) - Infrastructure for running AI-generated code in isolated sandboxes (archived in 2026; listed for its historical importance).
- [deputyOS CE](https://github.com/deputyos/deputyos-ce) - Command-line tool that runs a personal AI agent as a sealed virtual machine on your own computer, with verified images (maintained by the list authors' affiliates).
- [E2B](https://github.com/e2b-dev/E2B) - SDKs and open source infrastructure for running AI agent code in Firecracker microVM sandboxes.
- [Judge0](https://github.com/judge0/judge0) - Sandboxed online code execution system that runs submissions in more than 90 languages.
- [LLM Sandbox](https://github.com/vndee/llm-sandbox) - Python library for running LLM-generated code in Docker, Podman or Kubernetes containers, with a code interpreter interface.
- [microsandbox](https://github.com/superradcompany/microsandbox) - Local-first runtime that runs untrusted code in microVMs on your own machine.
- [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) - Sandbox platform for AI agents with SDKs in several languages and Docker or Kubernetes back ends.
- [Piston](https://github.com/engineer-man/piston) - General-purpose code execution engine that runs untrusted code in many languages inside Isolate sandboxes behind an HTTP API.
- [SandboxFusion](https://github.com/bytedance/SandboxFusion) - Code execution sandbox from ByteDance for running and evaluating model-generated code in many programming languages.

## Filesystem and network isolation

- [agentvfs](https://github.com/tokenshore/agentvfs) - Workspace runtime for AI agents that gives each agent a forkable, checkpointed copy of a real directory with rollback (maintained by the list authors).
- [fuse-overlayfs](https://github.com/containers/fuse-overlayfs) - FUSE implementation of overlayfs, used to give rootless containers a copy-on-write filesystem.
- [OverlayFS documentation](https://docs.kernel.org/filesystems/overlayfs.html) - Linux kernel documentation for OverlayFS, the union filesystem that lets a sandbox write to a private layer over a read-only base.
- [passt and pasta](https://passt.top/passt/about/) - User-mode networking for virtual machines (passt) and network namespaces (pasta) that needs no privileges and no bridge on the host.
- [slirp4netns](https://github.com/rootless-containers/slirp4netns) - User-mode networking for unprivileged network namespaces, used by rootless containers.

## Escape research and papers

- [AI Code Sandboxes: A Comparative Security Study](https://arxiv.org/abs/2606.08433) - Paper comparing sandbox engines used for AI code, including gVisor, Firecracker, Cloud Hypervisor and libkrun, by attack surface, CVE history and patch cadence.
- [CDK](https://github.com/cdk-team/CDK) - Penetration testing toolkit for containers that checks for misconfigurations and known escape paths in Docker, containerd and Kubernetes.
- [Firecracker: Lightweight Virtualization for Serverless Applications](https://www.usenix.org/conference/nsdi20/presentation/agache) - NSDI 2020 paper describing Firecracker's design and its use in AWS Lambda.
- [gVisor security model](https://gvisor.dev/docs/architecture_guide/security/) - gVisor documentation on its threat model and the layers of defence between a workload and the host kernel.
- [kernelCTF](https://google.github.io/security-research/kernelctf/rules.html) - Google's vulnerability reward programme for Linux kernel exploits, which publishes its rules and the exploits it receives.
- [Leaky Vessels](https://labs.snyk.io/resources/leaky-vessels-docker-runc-container-breakout-vulnerabilities/) - Write-up of four container breakout vulnerabilities found in runc and BuildKit in 2024 (since fixed).
- [Quantifying Frontier LLM Capabilities for Container Sandbox Escape](https://arxiv.org/abs/2603.02277) - Paper introducing SandboxEscapeBench, which measures whether AI agents with shell access can escape Docker containers under realistic misconfigurations.
- [SandboxEval](https://arxiv.org/abs/2504.00018) - Paper presenting a test suite for checking the security of environments that execute untrusted, LLM-generated code.
- [Wasmtime security](https://docs.wasmtime.dev/security.html) - Wasmtime documentation on how the runtime isolates WebAssembly code, its defence in depth and its handling of vulnerabilities.

## Related lists

- [awesome-AI-sandbox](https://github.com/webcoyote/awesome-AI-sandbox) - Sandboxes and isolation tools for AI coding agents, grouped by platform.
- [awesome-sandbox](https://github.com/restyler/awesome-sandbox) - Guide to code sandboxing technologies and platforms, with a feature comparison.
- [awesome-self-hosted-agents](https://github.com/deputyos/awesome-self-hosted-agents) - Open source software for running a personal AI agent on your own hardware, including containment and sandboxing (maintained by the list authors' affiliates).

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by tokenshore, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by organisations that share maintainers with tokenshore. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
