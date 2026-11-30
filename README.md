[![An orange moon over Bengaluru rooftops. A green terminal glows beside the tape reels in a rooftop archive.](assets/relay-station.webp)](arcade/README.md)

# Abhigyan Shekhar

I study computer science at BMSCE in Bengaluru. I build open-source tools for the moment a coding agent opens a repo and asks, “Why did we build it this way?”

> **[▶ Play Last Good State](arcade/README.md)** · a two-minute mystery
>
> A ferry is coming in through fog. Three berth orders survived the blackout. You're on the radio. Which pier actually answered?

## Waggle

Suppose your team picked SQLite in March and moved to Postgres in June. Ask a coding agent in July, and you want it to find the June decision *and* tell you why March made sense at the time.

That’s what I built Waggle for. It keeps decisions, their sources, and the links between them in a local memory graph. Open a fresh session in another MCP client and you can pick up the same history. Open Graph Studio and you can inspect what the agent found.

**[Explore Waggle](https://github.com/Abhigyan-Shekhar/Waggle-mcp)** · [Install from PyPI](https://pypi.org/project/waggle-mcp/)

## Other things I’ve built

| Project | What you can do with it |
| --- | --- |
| [IncidentResponseEnv](https://github.com/Abhigyan-Shekhar/incident-response-env) | Put an agent on call for five simulated outages. Give it logs and a limited number of moves to get production back. |
| [Waggle SemCache](https://github.com/Abhigyan-Shekhar/waggle-semcache) | See why a cached model answer was reused, or why a similar-looking request still needed a fresh answer. |
| [BorderBridge](https://github.com/Abhigyan-Shekhar/public-static-void-main) | Follow a case from a displaced person’s first submission through evidence review. Our team built the prototype in a day and took first place at the BMSCE Mega Hackathon. |

## Upstream patches

- Fixed a Kubernetes API server crash by giving each CEL compiler its own copy of a shared map. [Read the fix →](https://github.com/kubernetes/kubernetes/pull/135759)
- Fixed two macOS bugs in minikube, one that broke Podman volume mounts and one that misidentified nested VMs. [Podman mounts](https://github.com/kubernetes/minikube/pull/22451) · [Nested VMs](https://github.com/kubernetes/minikube/pull/22277)

I also mentor the IEEE student group at BMSCE on retrieval and agent workflows. If you’re working on agent memory or have a good systems bug to trade, I’d love to hear from you. [Email me](mailto:abhishanu07@gmail.com) · [LinkedIn](https://www.linkedin.com/in/abhigyan-shekhar-4b3b8b344/)
