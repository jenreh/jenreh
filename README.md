## What I'm Working On

### Python based UIs using the [Reflex.dev](https://github.com/reflex-dev) Framework

- **[AppKit](https://github.com/jenreh/appkit)** – A modular framework for building full-stack Python apps with [Reflex](https://reflex.dev), with UI components based on [Mantine](https://mantine.dev). Each package can be installed and used on its own in any AppKit-based project.

    - [appkit-commons](https://github.com/jenreh/appkit/tree/main/components/appkit-commons) – Configuration management, database helpers, scheduler and dependency injection through a service registry
    - [appkit-user](https://github.com/jenreh/appkit/tree/main/components/appkit-user) – Enterprise user management with SSO, role-based access control (RBAC), login pages and an admin UI
    - [appkit-mantine](https://github.com/jenreh/appkit/tree/main/components/appkit-mantine) – Full [Mantine](https://mantine.dev) UI wrapper for Reflex
    - [appkit-copilotkit](https://github.com/jenreh/appkit/tree/main/components/appkit-copilotkit) – CopilotKit v2 React UI as Reflex components, with a Python AG-UI runtime
    - [appkit-vault](https://github.com/jenreh/appkit-vault) - Local, **Azure Key Vault** compatible secret store for development
  

- **[Alloq](https://github.com/jenreh/alloq)** - Resourceplanning and project forecasting for smal teams

### Graph Databases

- **[Runic](https://github.com/jenreh/runic)** - Graph schema migrations and ORM for Cypher-based graph databases. Currently supports Neo4j, FalkorDB, Memgraph, ArcadeDB and Apache AGE

### Homeautomation CLIs and MCP Servers

- [harmonyhub-py](https://github.com/jenreh/harmonyhub-py) - Logitech Harmony Hub
- [homekit-py](https://github.com/jenreh/homekit-py) - Apple Homekit
- [fritzhome-py](https://github.com/jenreh/fritzhome-py) - AVM Fritz Home (currently thermostates only).
- [huehub-py](https://github.com/jenreh/huehub-py) - Philips Hue
- [sonos-py](https://github.com/jenreh/sonos-py) - Sonos

All integrations support **CLI** and **MCP** and are easily integratable into e.g. Claude Code or other LLM Clients that support local MCP servers and skills.

### Tools & Templates

- [project-kit](https://github.com/jenreh/project-kit-template) - [Copier](https://copier.readthedocs.io/en/stable/) based python project template.
- [agent-skills](https://github.com/jenreh/agent-skills) - Skills repository linked as git subtree into the projects. Use with **project-kit** or solo
- [pypress](https://github.com/jenreh/pypress) - Read you markdown based documentation in a nice looking website
