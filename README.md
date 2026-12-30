<!--
Developer: Hamdy Abou El Anein
Contact: info@daylightlinux.ch
SPDX-License-Identifier: GPL-3.0-only
-->

<div align="center">

# Hamdy Abou El Anein

### Senior Linux Systems Engineer · Open-Source Developer · Technical Educator

**Building reliable Linux systems, practical automation, and open-source tools.**

Based in Switzerland · 15+ years in Linux and systems engineering

[![Website](https://img.shields.io/badge/Daylight_Linux-Explore-177e65?style=for-the-badge)](https://daylightlinux.ch/)
[![Training](https://img.shields.io/badge/Software--Coders-Training-225c8c?style=for-the-badge)](https://software-coders.ch/)
[![Astronomy](https://img.shields.io/badge/Astrometry-Explore-6959a6?style=for-the-badge)](https://astrometry.ch/)
[![Email](https://img.shields.io/badge/Contact-Email-334155?style=for-the-badge)](mailto:info@daylightlinux.ch)

</div>

---

## Featured project: Linux Time Machine

**[Linux Time Machine — Try it live](https://linuxtimemachine.org/)**

An interactive journey through Linux history, running genuine historical Linux kernels in an **x86 emulator directly in the browser**, with no installation required.

- **1991:** Boot Linux 0.01, the first publicly released version of Linus Torvalds' kernel, and explore its original command-line environment.
- **1993:** Explore an early Linux distribution and its historical kernel.
- **1998:** Experience Red Hat Linux 5.2 and its era's Linux environment.
- **2004:** Explore a desktop recreation inspired by Linux in 2004.
- **Today:** Try the Daylight GNU/Linux web-live desktop.

The 1991, 1993 and 1998 experiences use historical kernels; the 2004 desktop is a **recreation on a modern kernel**, not a claim to run an original 2004 kernel. Built with browser-based x86 virtualization and static hosting on Cloudflare Pages.

**[Launch Linux Time Machine](https://linuxtimemachine.org/)**

---

## Engineering expertise for recruiters

I bring **15+ years of professional experience** operating and troubleshooting Linux systems in enterprise environments, alongside hands-on open-source development.

| Area | Relevant experience |
| --- | --- |
| **Linux & infrastructure** | Debian, Ubuntu, RHEL, SLES, enterprise operations, virtualization, system hardening and incident investigation |
| **Automation & DevOps** | Python, Bash, Ansible, Terraform, GitLab CI, GitHub Actions and reproducible operational workflows |
| **Containers & platforms** | Docker, Kubernetes, Helm, K3s and Linux service integration |
| **Observability & security** | Splunk, rsyslog, Prometheus, Grafana, TLS, networking and evidence-based diagnostics |
| **Software engineering** | Rust and Python CLI tools, testing, packaging, documentation and open-source maintenance |

### Selected engineering work

- **[WhyDown](https://github.com/hamdyaea/WhyDown)** — read-only Linux diagnostics with evidence from system state and journals; Rust CLI, terminal interface and Qt desktop GUI.
- **[ShellTrace](https://github.com/hamdyaea/ShellTrace)** — Rust-based command-behaviour investigation using filesystem comparisons and syscall tracing, with explicitly documented isolation limits.
- **[Daylight GNU/Linux](https://github.com/hamdyaea/Daylight-GNU-Linux)** — Linux distribution engineering for Raspberry Pi OS and Debian, including APT packaging, installation workflows and desktop integration.
- **[Syracuse](https://github.com/hamdyaea/Syracuse)** — Python and Rust numerical research tooling, focused on efficient computation and reproducible exploration.

**Professional focus:** Senior Linux Engineering · DevOps / Platform Engineering · Site Reliability · Linux Security / DevSecOps.

These repositories demonstrate personal open-source engineering work; enterprise experience is summarized separately above.

---

## About me

I'm a Switzerland-based **Senior Linux Systems Engineer** with over 15 years of experience in Linux administration, infrastructure operations, troubleshooting, and automation.

My work sits at the intersection of **Linux engineering, Python, Bash, Rust, open-source software, and cybersecurity**. I enjoy turning complex technical challenges into lean, maintainable systems, from Raspberry Pi distributions to monitoring and developer tooling.

In December 2026, I earned my second Swiss federal qualification, **Cyber Security Specialist, Federal Diploma of Higher Education**. I earned my first federal diploma in ICT systems and networks in 2016. I also hold LPIC-1 and LPIC-2, teach Linux and programming, mentor developers and write technical books.

As an independent security researcher, I report findings privately to project security teams and coordinate disclosure with maintainers. As of 19 December 2026, a CVE ID has been reserved for one of my reports. The details remain private.

## Contributions to open-source projects

Selected contributions, including the 19 December 2026 status update and the libEtPan merge on 29 December.

- **Bitcoin Core** merged [#37045](https://github.com/bitcoin/bitcoin/pull/37045), which fixes the documentation check when a repository path contains spaces.
- **libcdio** has merged [11 of my pull requests](https://github.com/libcdio/libcdio-C/pulls?q=is%3Apr+author%3Ahamdyaea+is%3Amerged). As a project collaborator, I added [Clang Static Analyzer to CI](https://github.com/libcdio/libcdio-C/pull/157), [kept test logs on failure](https://github.com/libcdio/libcdio-C/pull/156) and [preserved const correctness in cd-read](https://github.com/libcdio/libcdio-C/pull/159).
- **libcoap** merged [#2331](https://github.com/obgm/libcoap/pull/2331) to honor a zero server session limit as unlimited.
- **libEtPan** merged [#473](https://github.com/dinhvh/libetpan/pull/473) on 29 December 2026, fixing a memory buffer overflow in its plaintext-rendering test helper. AddressSanitizer validation passed all 44 existing fixtures after the fix. Prepared with Codex assistance; this is a test-code fix, not a claimed CVE.

**Open proposals as of 19 December 2026** include [Bitcoin Core #37046](https://github.com/bitcoin/bitcoin/pull/37046) for quoted arguments to external signers and [CPython #162425](https://github.com/python/cpython/pull/162425) for an Unpickler crash. I also submitted changes to [pycapnp](https://github.com/capnproto/pycapnp/pull/412), [libebml #368](https://github.com/Matroska-Org/libebml/pull/368) and [libebml #369](https://github.com/Matroska-Org/libebml/pull/369).

[View my public pull requests in other projects](https://github.com/search?q=is%3Apr+is%3Apublic+author%3Ahamdyaea+-user%3Ahamdyaea&type=pullrequests)

<!-- kernel-contributions:start -->
## Linux kernel contributions

Six of my Kbuild and Kconfig changes entered mainline on 21 December 2026 through the [Kbuild merge for Linux 7.5](https://github.com/torvalds/linux/commit/a3e4404bbb721136a8b0ba045562e1288db9ecf3). My `decode_stacktrace` change entered mainline on 22 December 2026 through [Andrew Morton’s non-MM merge for Linux 7.5](https://github.com/torvalds/linux/commit/453cf5ed1430f5943f319719d9e0136dddd0f75a). Linux 7.4 is the latest mainline release as of 23 December.

<details>
<summary>See the patches, review discussions and integration history</summary>


| Contribution | Purpose | Documented milestone |
| :--- | :--- | :--- |
| [check-uapi](https://kernel.googlesource.com/pub/scm/linux/kernel/git/kbuild/linux/+/b68bf22362325ca758b959e2464fcf321dcbc900) | Return a failure status even when the error count is a multiple of 256. | [Patch and review](https://lore.kernel.org/all/20261107191355.151276-1-info@daylightlinux.ch/) · [kbuild-next](https://kernel.googlesource.com/pub/scm/linux/kernel/git/kbuild/linux/+/b68bf22362325ca758b959e2464fcf321dcbc900) · [next-20261218](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?h=next-20261218&id=b68bf22362325ca758b959e2464fcf321dcbc900) · [Mainline commit](https://github.com/torvalds/linux/commit/b68bf22362325ca758b959e2464fcf321dcbc900) (merged on 21 December 2026) |
| [checkversion.pl](https://kernel.googlesource.com/pub/scm/linux/kernel/git/kbuild/linux/+/6807dd684b04fa197980cee9ec39c0d3f72d34d1) | Match full version macro names, including at the start of a line. | [Patch and review](https://lore.kernel.org/all/20261201221029.16263-1-info@daylightlinux.ch/) · [kbuild-next](https://kernel.googlesource.com/pub/scm/linux/kernel/git/kbuild/linux/+/6807dd684b04fa197980cee9ec39c0d3f72d34d1) · [Mainline commit](https://github.com/torvalds/linux/commit/6807dd684b04fa197980cee9ec39c0d3f72d34d1) (merged on 21 December 2026) |
| [kbuild: detect module name collisions between '-' and '_'](https://git.kernel.org/kbuild/c/bc348949) | Normalize module basenames before duplicate checks because Kbuild and the module loader treat hyphens and underscores as equivalent. | Applied by Nicolas Schier to [kbuild/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/masahiroy/linux-kbuild.git), branch `kbuild-next-unstable`, with a `Fixes:` tag added. The normalization is present in [modules-check.sh in the linux-next tag `next-20261111`](https://kernel.googlesource.com/pub/scm/linux/kernel/git/next/linux-next/+/aaa2f954c21b205a0bcd0961e5b2be4e82e58455/scripts/modules-check.sh#16). On 8 November 2026, [Sasha Levin reported ARM allmodconfig failures](https://lore.kernel.org/all/20261108225808.1809266-1-sashal@kernel.org/) exposing two pre-existing module-name collisions. On 9 November, [Nathan Chancellor announced two rename patches](https://lore.kernel.org/all/20261109064930.GA829325@ax162/). For the apm-power collision, Dmitry Torokhov proposed removing the obsolete input driver. On 10 November, [Nicolas Schier confirmed applying that change](https://lore.kernel.org/all/179431695096.1779189.14927773083935970456.b4-ty@b4/) to `kbuild-next-unstable` ([commit 7f705c0a](https://git.kernel.org/kbuild/c/7f705c0a)). For the second collision, the [ARM Makefile in `next-20261112`](https://kernel.googlesource.com/pub/scm/linux/kernel/git/next/linux-next/+/6d582d78fad9d828e575ca0cdcff8ea47a77220b/arch/arm/probes/kprobes/Makefile#6) uses Nathan Chancellor’s proposed name `test-kprobes-arm`, distinct from the generic `test_kprobes` module. [Commit `06fbe5b0bdd4`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?h=next-20261211&id=06fbe5b0bdd49ec6bd2fc1a1886a794ae3beccef), authored by Hamdy Abou El Anein, is present in `next-20261211`. The change is also present in [`kbuild-next`](https://git.kernel.org/pub/scm/linux/kernel/git/kbuild/linux.git/commit/?h=kbuild-next&id=7cf552417bdc3550240d0c46cc3a0d549238fb4e) and [`next-20261218`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?h=next-20261218&id=7cf552417bdc3550240d0c46cc3a0d549238fb4e). · [Mainline commit](https://github.com/torvalds/linux/commit/7cf552417bdc3550240d0c46cc3a0d549238fb4e) (merged on 21 December 2026) |
| [decode_stacktrace: preserve input while reading lines](https://lore.kernel.org/all/20261103164203.129660-1-info@daylightlinux.ch/) | Preserve whitespace, backslashes and a final line without a newline. | [Andrew Morton announced its addition to -mm / mm-nonmm-unstable](https://lore.kernel.org/mm-commits/20261103204853.F0FFB1F000C1@smtp.kernel.org/) on 3 November 2026, with Sasha Levin's Acked-by. The updated read loop is present in [decode_stacktrace.sh in the linux-next tag `next-20261111`](https://kernel.googlesource.com/pub/scm/linux/kernel/git/next/linux-next/+/aaa2f954c21b205a0bcd0961e5b2be4e82e58455/scripts/decode_stacktrace.sh#349). [Commit `80d27a5bbcfe`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?h=next-20261211&id=80d27a5bbcfe4bc36483d9801182c53084168174), authored by Hamdy Abou El Anein, is present in `next-20261211` and [next-20261218](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?h=next-20261218&id=80d27a5bbcfe4bc36483d9801182c53084168174). · [Mainline commit](https://github.com/torvalds/linux/commit/80d27a5bbcfe4bc36483d9801182c53084168174) (merged on 22 December 2026) |
| [checkkconfigsymbols: check the complete numeric token](https://lore.kernel.org/all/20261103164203.129644-1-info@daylightlinux.ch/) | Keep names such as 64BIT_MISSING visible to the undefined-symbol check. | Reviewed-by from Nathan Chancellor received on 6 November 2026. |
| [git-resolve: check the Git object type, v2](https://lore.kernel.org/all/20261104054332.10869-1-info@daylightlinux.ch/) | Verify that an abbreviated object ID identifies a commit before using it in a Fixes reference. | Version 2 submitted on 4 November 2026 following review. |
| [checkkconfigsymbols: detect references in `visible if` statements](https://lore.kernel.org/all/20261201220106.12362-1-info@daylightlinux.ch/) | Report undefined symbols referenced only in Kconfig menu visibility conditions. | First submitted on 1 December 2026. Version 2 was submitted on 2 December without the `Fixes:` tag. [Julian Braha supplied `Tested-by` and `Reviewed-by` for v2](https://lkml.indiana.edu/hypermail/linux/kernel/2612.0/12189.html) on 4 December. Support for `visible if` is present in [`next-20261208`](https://kernel.googlesource.com/pub/scm/linux/kernel/git/next/linux-next/+/9506959bd8b31926e29de94eb4edadf4ff2b1653/scripts/checkkconfigsymbols.py) ([commit `64296953a883`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?h=next-20261208&id=64296953a8833ddfedf421d0ee72c082ada6a395)). The change is also present in [`kbuild-next`](https://git.kernel.org/pub/scm/linux/kernel/git/kbuild/linux.git/commit/?h=kbuild-next&id=7f4d3b93c686d8e202a88994b273d7e486fd292e) and [`next-20261218`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?h=next-20261218&id=7f4d3b93c686d8e202a88994b273d7e486fd292e). · [Mainline commit](https://github.com/torvalds/linux/commit/7f4d3b93c686d8e202a88994b273d7e486fd292e) (merged on 21 December 2026) |
| [extract-vmlinux: return failure when extraction fails](https://git.kernel.org/kbuild/c/cbab1b30) | Return a nonzero exit status when the script cannot extract `vmlinux`. | [Nicolas Schier announced its application to `kbuild-next-unstable`](https://lkml.indiana.edu/hypermail/linux/kernel/2612.0/13040.html) on 4 December 2026. The failure exit status is present in [`next-20261208`](https://kernel.googlesource.com/pub/scm/linux/kernel/git/next/linux-next/+/9506959bd8b31926e29de94eb4edadf4ff2b1653/scripts/extract-vmlinux) ([commit `36d354083f00`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?h=next-20261208&id=36d354083f00305c4f8c48c2f2c4c781ab427fae)). The change is also present in [`kbuild-next`](https://git.kernel.org/pub/scm/linux/kernel/git/kbuild/linux.git/commit/?h=kbuild-next&id=7f503b5b8f04b10f0d02324f866843dfbb2efe02) and [`next-20261218`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?h=next-20261218&id=7f503b5b8f04b10f0d02324f866843dfbb2efe02). · [Mainline commit](https://github.com/torvalds/linux/commit/7f503b5b8f04b10f0d02324f866843dfbb2efe02) (merged on 21 December 2026) |
| [diffconfig: preserve a final line without a newline](https://lore-kernel.gnuweeb.org/lkml/f2e430c4-ecf9-4c84-91e3-a98f48598c1d@gmail.com/T/) | Read the final configuration entry without truncating it when there is no trailing newline. | Submitted on 1 December 2026. Julian Braha supplied `Tested-by` and `Reviewed-by` on 1 December UTC. [Commit `1fe824029e30`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?h=next-20261208&id=1fe824029e30e5192eeeee71c4259ad2d8d64b00) is in `next-20261208`. Nicolas Schier adjusted the change to strip all trailing whitespace. The change is also present in [`kbuild-next`](https://git.kernel.org/pub/scm/linux/kernel/git/kbuild/linux.git/commit/?h=kbuild-next&id=68746f16518dc3746af2c5d9fd0ca9a765d34cfc) and [`next-20261218`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?h=next-20261218&id=92296ae48adbd7035e520241450b92407b39df6f). · [Mainline commit](https://github.com/torvalds/linux/commit/68746f16518dc3746af2c5d9fd0ca9a765d34cfc) (merged on 21 December 2026) |

</details>

Updated 23 December 2026. I disclosed AI assistance in the patch submissions.

[Hamdy Abou El Anein's patches and review discussions on Lore](https://lore.kernel.org/all/?q=Hamdy%20Abou%20El%20Anein) · [Contribution details and status in French](https://software-coders.ch/hamdy-abou-el-anein/#contributions-linux)
<!-- kernel-contributions:end -->

## Selected projects: technical portfolio

| Project | Engineering evidence |
| :--- | :--- |
| **[Linux Time Machine](https://linuxtimemachine.org/)** | Browser-based x86 emulation of authentic Linux kernels from 1991, 1993 and 1998, alongside 2004 and modern desktop experiences. |
| **[Daylight GNU/Linux](https://github.com/hamdyaea/Daylight-GNU-Linux)** · [Website](https://daylightlinux.ch/) | Linux distribution integration, Debian/APT packaging, release workflows and Raspberry Pi desktop tooling. |
| **[WhyDown](https://github.com/hamdyaea/WhyDown)** | Rust-based, read-only Linux diagnostics with CLI, TUI and Qt6 GUI, evidence-driven findings and distribution packaging. |
| **[ShellTrace](https://github.com/hamdyaea/ShellTrace)** | Rust systems tooling using filesystem snapshots and `strace` to investigate command behaviour, with documented security limits. |
| **[Syracuse](https://github.com/hamdyaea/Syracuse)** | Parallel Rust computation, SQLite persistence, checkpointing, correctness tests and Python visualization. |
| **[Linux automation with Ansible](https://github.com/hamdyaea/Manjaro-Linux-ansible)** | Linux provisioning and automation workflows. |
| **[Coreutils in Rust](https://github.com/hamdyaea/coreutils-rust)** | Rust exploration of familiar Unix command-line utilities. |

Other interests include [astronomy software](https://github.com/hamdyaea/SolarSystemPercentage) and [technical education](https://software-coders.ch/).

## Engineering focus

| Systems & infrastructure | Development & automation | Security & operations |
| :--- | :--- | :--- |
| Linux · Debian · RHEL · Raspberry Pi | Python · Bash · Rust · Go | Hardening · Monitoring · Logging |
| Docker · Systemd · Networking | Git · Ansible · CLI tooling | Troubleshooting · Observability · SIEM |

I care about **performance, simplicity, reproducibility, security, and maintainability**. Good infrastructure should be understandable, observable, and efficient.

## Teaching & writing

I help learners and professionals build real-world technical skills through hands-on, individual training.

**Topics:** Linux administration, Python programming, shell scripting, Go, Rust, and cybersecurity.

- [Explore my training courses](https://software-coders.ch/)
- [Browse my published books](https://www.amazon.fr/stores/author/B0BM89T88X)

## Get in touch

I'm interested in meaningful conversations about **Linux engineering, infrastructure automation, open source, and technical collaboration**.

**Email:** [info@daylightlinux.ch](mailto:info@daylightlinux.ch)
**Projects:** [Linux Time Machine](https://linuxtimemachine.org/) · [Daylight Linux](https://daylightlinux.ch/) · [Astrometry](https://astrometry.ch/) · [Software-Coders](https://software-coders.ch/)

---

<div align="center">
  <sub>Open source, practical engineering, and a lifelong curiosity for how systems work.</sub>
</div>
