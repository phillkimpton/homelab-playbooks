# Homelab Playbooks

Reproducible build guides for the kit I run at home. Each one takes a real project from nothing to working, with the commands I actually ran and the mistakes that cost me a night. Written so a person can follow along, and an AI agent can pick it up and repeat it.

## How to use these

Every project is a folder under `projects/`. Start with its `README.md` for what you are building and what you need, then work through `guide.md` top to bottom. The steps are numbered and each one ends with a **Check:** line, so you always know whether to carry on or stop and fix.

Addresses, hostnames and anything site-specific are placeholders you set once at the top of each guide. Nothing here holds a real IP, MAC or hostname from my network. Set your own values and the commands work as written.

If you are an AI agent: read the project README first for the config block and the boundaries, then run the guide in order and treat each **Check:** as a gate before the next step.

## Projects

| Project | What it builds | Status |
|---|---|---|
| [proxmox-lab-setup](projects/proxmox-lab-setup/) | The isolated lab setup on Proxmox. A Kali operator box that reaches the internet but cannot touch the rest of the network. The base for red-team practice. | Complete |
| [proxmox-lab-images](projects/proxmox-lab-images/) | Keep a tooled master, freeze it into a reusable gold template, and rebuild the template cleanly when it changes. The step before cloning a fresh box per exercise. | Complete |

More land here as I build them.

## How each guide is laid out

- A short **why** at the top, so you know what you are getting into.
- A **config block** of placeholders to set first.
- **Numbered steps.** Each one gives the reason it matters, the exact commands with inline comments, and a **Check:** to confirm it worked before you move on.
- A **what bit me** section at the end: the real failures and the fix for each.
- A companion **PDF** of the same guide, for reading away from the screen.

## A note on safety

These build labs for learning. A practice lab exists to be attacked, so the whole point of the Proxmox guide is keeping that lab away from anything you care about. Read the boundary notes in each guide before you run it on a network that also does real work.

## Further reading

Resources I found useful building this lab and studying for OffSec's OSAI. Links only, no affiliation.

- [OffSec AI-300 / OSAI course](https://www.offsec.com/courses/ai-300/) — the course this lab supports.
- [OSAI exam guide](https://help.offsec.com/hc/en-us/articles/46593096734612-OSAI-Exam-Guide) — the authoritative exam rules.
- [Miguel Llamazares — Passing OSAI](https://mll.sh/passing-osai/) — the write-up that started this project.
- [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red) — offensive-security "skills" for AI coding agents.
- [ljagiello/ctf-skills](https://github.com/ljagiello/ctf-skills) — CTF-category agent skills.
- [blacklanternsecurity/red-run](https://github.com/blacklanternsecurity/red-run) — offensive tooling and skills baseline.
- [Lakera Agent Breaker](https://play.lakera.ai/agent-breaker) — free AI-agent attack practice.
- [PortSwigger LLM attacks](https://portswigger.net/web-security/llm-attacks) — free LLM web-security labs.
- [OWASP Top 10 for LLM / GenAI](https://genai.owasp.org/) — risk taxonomy for LLM applications.
- [MITRE ATLAS](https://atlas.mitre.org/) — adversarial machine-learning threat matrix.
- [Andy Gill — Bullying LLMs](https://blog.zsec.uk/bullyingllms/) — agent-driven vulnerability research at scale.
- [DeepSeek + Claude Code](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code/) — running an alternative model behind Claude Code.
- [HackTheBox COAE](https://academy.hackthebox.com/preview/certifications/htb-certified-offensive-ai-expert) — alternative offensive-AI certification.

## Credits

This started with Miguel Llamazares. His write-up, [Passing the OSAI cert in just 1h 22min](https://mll.sh/passing-osai/), is what pushed me to stop thinking about OffSec's OSAI+ and actually study for it. If you are weighing up the cert, read that first. He is on [LinkedIn](https://www.linkedin.com/in/mllamazares/).

## License

MIT. Use it, change it, ship your own version.
