# Hey everyone 👋

I used to make apps and now I break them. I'm a security advocate and researcher at [Semgrep](https://semgrep.dev), I make [YouTube videos](https://www.youtube.com/@InsiderPhD) about bug bounty and API hacking, and I have a PhD in using natural language processing to understand insider threats. I used to be a lecturer/professor at a university, but now I work in industry. You can find my research papers [on Google Scholar](https://scholar.google.com/citations?user=zcY7D_kAAAAJ&hl=en).

Most of what's here is either meant to be hacked or is already hacked.

## E-paper things

- [KatiePoint](https://github.com/InsiderPhD/katiepoint): my customised [CrossPoint](https://github.com/crosspoint-reader/crosspoint-reader) firmware for Xteink e-readers, with new home screens, reading stats and BookFusion sync
- [dessen-bookfusion](https://github.com/InsiderPhD/dessen-bookfusion) and [Katie's dessen themes](https://github.com/InsiderPhD/katies-dessen-themes): parts of KatiePoint as apps for other CrossPoint readers
- [badger-dnd](https://github.com/InsiderPhD/badger-dnd): a D&D Beyond character sheet on a Pimoroni Badger 2350 e-ink badge

## CVEs/Vulns

Both are in [redash](https://github.com/getredash/redash) and fixed in 26.9.0. Here's [how we found them](https://semgrep.dev/blog/2026/semgrep-mandoline-llm-bug-hunting/).

- [CVE-2026-77371](https://github.com/getredash/redash/security/advisories/GHSA-cr68-3xxj-cg9f) (critical, 9.3): arbitrary file read and write through the DuckDB query runner
- [CVE-2026-42093](https://github.com/getredash/redash/security/advisories/GHSA-v43x-rgcc-wh77) (high, 8.7): SQL injection in the Query Results runner

## Katie @ Semgrep

**Blogs**

- [Slicing code for LLM bug hunting](https://semgrep.dev/blog/2026/semgrep-mandoline-llm-bug-hunting/)
- [Java4Shell: critical OpenJDK Base64 RCE](https://semgrep.dev/blog/2026/java4shell-openjdk-base64-vulnerability/), with Kurt Boberg and Cris Thomas (Space Rogue)
- [Is AI-generated code secure? Testing Claude Opus 5.5](https://semgrep.dev/blog/2026/claude-opus-5-5-susvibes-benchmark/)
- [Why do worms work?](https://semgrep.dev/blog/2026/why-do-worms-work/)
- [What hardware hacking teaches us about LLM capabilities](https://semgrep.dev/blog/2026/ai-can-do-more-than-build-web-apps-what-hardware-hacking-teaches-us-about-llm-capabilities/)

**Talks**

- [Who Taught You to Code? Backdooring Open-Weight Models](https://semgrep.dev/events/bsides-london-2026/), BSides London 2026
- [Poisoning AI for Under $100](https://www.spreaker.com/episode/poisoning-ai-for-under-100-dr-katie-paxton-fear-live-at-perthsec--77043771), live at PerthSEC (audio)
- [No Security, Just Vibes: Fixing Vibe Coded Apps Without Security Knowledge](https://semgrep.dev/events/rsa/), RSAC 2026

## Find me

[YouTube](https://www.youtube.com/@InsiderPhD) · [X](https://x.com/InsiderPhD) · [LinkedIn](https://www.linkedin.com/in/katiepf/)
