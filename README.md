# VulnFaro Agent Skill
**Open-source design draft · not a working integration (yet).**

Know your exposure. Act earlier. VulnFaro is a planned vulnerability and public incident intelligence service. This repository describes an agent skill for querying a future API and producing evidence-based remediation guidance. No paid service, API endpoint, credentials, scanner or MCP server is live here.

- [SKILL.md](SKILL.md) — portable draft workflow and privacy rules for local AI agents.
- [INTERFACE.md](INTERFACE.md) — proposed public REST/MCP contract, examples.
- [VulnFaro early access](https://jeugregg.github.io/portfolio-site/cyber-intelligence.html)

The skill is intended to be open source. The backend remains private. An agent can use the user's existing AI subscription; the planned API requires its own subscription. In a privacy-sensitive setup, inventory and comparison run entirely on the user's machine, retrieving generic feeds rather than uploading an inventory. **A Markdown skill alone does not enforce privacy**; a local tool and explicit permissions must enforce the boundary.

FR : projet de skill ouvert pour interroger une API de veille, comparer les versions et proposer des corrections justifiées. Aucun code ni service fonctionnel à ce stade. Pas de connexion des dépôts GitHub ou de données personnelles au SaaS.
