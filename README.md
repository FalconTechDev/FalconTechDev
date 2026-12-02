<img src="assets/hero.png" width="100%">

Most of this started because I wanted to know how something actually works, down to the layer nobody looks at.

Every repo says how it was measured and where it loses. I've been burned enough times by my own benchmarks to be careful about that.

### What I'm building

<img src="assets/mini-falcondb.png" height="20" align="top">&nbsp; **[falcondb](https://github.com/FalconTechDev/falcondb)** &nbsp;&middot;&nbsp; `Rust`<br>
A columnar analytical database, written from the storage format up. Faster than DuckDB and DataFusion on all 26 points I measured, and slower than everyone at loading Parquet.

<img src="https://raw.githubusercontent.com/FalconTechDev/basalt/main/docs/images/logo.png" height="20" align="top">&nbsp; **[basalt](https://github.com/FalconTechDev/basalt)** &nbsp;&middot;&nbsp; `Electron &middot; Rust &middot; WebAssembly`<br>
A desktop note-taking and investigation app. Markdown notes, an infinite collaborative board, a vault graph. Everything is plain files on disk; a Rust engine compiled to WebAssembly handles the canvas and search.

<img src="https://raw.githubusercontent.com/FalconTechDev/basalt/main/docs/images/logo.png" height="20" align="top">&nbsp; **[basalt-osint](https://github.com/FalconTechDev/basalt-osint)** &nbsp;&middot;&nbsp; `JavaScript`<br>
An OSINT extension for Basalt. Domain, IP, email, username, phone, crypto wallets, Telegram gifts &mdash; each check says which service it asks and what it sends. Results go straight to a board or a note.

**[netwatch](https://github.com/FalconTechDev/netwatch)** &nbsp;&middot;&nbsp; `Rust`<br>
Which program is using your connection, live. Reads the kernel's own accounting instead of polling, so a process that lives two seconds isn't missed.

**[falconnet](https://github.com/FalconTechDev/falconnet)** &nbsp;&middot;&nbsp; `Rust`<br>
SQL over packet captures. Wireshark shows you frames; this answers questions.

<img src="https://raw.githubusercontent.com/FalconTechDev/synchronize/main/docs/logo.png" height="20" align="top">&nbsp; **[synchronize](https://github.com/FalconTechDev/synchronize)** &nbsp;&middot;&nbsp; `Go`<br>
Keeps my git repos in step across machines. Written after losing an evening's work to the laptop I wasn't sitting at.

**[help-finder](https://github.com/FalconTechDev/help-finder)** &nbsp;&middot;&nbsp; `Python`<br>
Finds questions nobody has answered yet, across seven sites.

### Smaller, sharper

Each answers one question and stops.

- **[sql-traps](https://github.com/FalconTechDev/sql-traps)** &mdash; the same SQL on four databases, where the answers differ. More often than you'd like.
- **[workflow-doctor](https://github.com/FalconTechDev/workflow-doctor)** &mdash; where a GitHub Actions run loses its minutes.
- **[flakemap-contrib](https://github.com/FalconTechDev/flakemap-contrib)** &mdash; catches a flaky test in the PR that added it.
- **[jest-polluter-finder](https://github.com/FalconTechDev/jest-polluter-finder)** &mdash; which Jest file breaks the test you're staring at.
- **[dockerfile-diff-size](https://github.com/FalconTechDev/dockerfile-diff-size)** &mdash; which instruction made the image bigger.

### On the desktop

- **[vk-chain](https://github.com/FalconTechDev/vk-chain)** &mdash; how you know someone on VK, in hops.
- **[mini-player](https://github.com/FalconTechDev/mini-player)** &mdash; floating video windows that stay on top.
- **[desktop-focus](https://github.com/FalconTechDev/desktop-focus)** &mdash; hides every icon except the ones you want.

---

Some of the forks here are patches to projects I use, not abandoned copies &mdash; [sotto](https://github.com/getsotto/sotto) among them.<br>
If something doesn't build on your machine, open an issue. I'd rather know.
