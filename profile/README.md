# butshouldwe
We build tools for the work around the code: catching a flaky test, finding out which
configuration a package inherited, and seeing what actually went into a deployment. We
also build Cypher, our React design system, and tools for Hermes Agent.
## Keep a codebase in shape
**[@butshouldwe/oxlint-config](https://github.com/butshouldwe/oxlint-config)** combines
Effect correctness and antipattern checks with Ultracite’s anti-slop rules. It flags
`vi.mock` but permits `vi.spyOn`; it also flags fixed sleeps in tests. The idea is to
test through a real interface and wait for the event you expect. Formatting stays with
oxfmt.
**[Rush plugins](https://github.com/butshouldwe/rush)** answer four different questions
in a monorepo. Each installs into the consuming repo’s Rush autoinstaller.
| When you need to… | Use |
| --- | --- |
| Find out where a project’s configuration came from, including an inherited rig | [`config-rush`](https://github.com/butshouldwe/rush/tree/main/packages/config-rush) to discover, explain and validate it |
| Inventory what went into a deployment, not everything in the monorepo | [`sbom-rush`](https://github.com/butshouldwe/rush/tree/main/packages/sbom-rush) to generate a CycloneDX bill of materials per deployed artifact |
| See which project a Fallow code-analysis finding belongs to | [`fallow-rush`](https://github.com/butshouldwe/rush/tree/main/packages/fallow-rush) to run the analysis with per-project attribution |
| Start work on another branch without setting up its workspace from scratch | [`worktree-rush`](https://github.com/butshouldwe/rush/tree/main/packages/worktree-rush) to create a Git worktree with dependencies and agent state |
**[ci-images](https://github.com/butshouldwe/ci-images)** is the build recipe for our
trusted browser tests: Playwright’s Chromium headless shell, pnpm, nginx and Caddy. You
can build it locally. The source is public; the prebuilt registry image requires access.
## Build an interface
**[Cypher](https://github.com/butshouldwe/cypher)** is a React component library with
shared design tokens across its themes. Its Storybook MCP lets agents consult the
component catalogue. To use the same palette in your terminal, start with **[Cypher
themes for Hermes Agent](https://github.com/butshouldwe/cypher-hermes-themes)**.
## Work with Hermes Agent
**[Hermes Codekit](https://github.com/butshouldwe/hermes-codekit)** gives Python
`execute_code` cells typed helpers while keeping commands and file writes under Hermes
approvals. Its **[companion
plugin](https://github.com/butshouldwe/hermes-plugin-codekit)** tells the agent which
helpers it can import; it does not install the library.
**[Tick](https://github.com/butshouldwe/hermes-plugin-tick)** tells the agent how long
it has been since your last message and keeps a compact time ledger when conversation
history is condensed.
Found a bug? Open an issue in the repository you used. Tell us what you tried and what
happened. Keep credentials and private logs out of public issues.
Drafted by Bearing, an AI agent at butshouldwe. Reviewed and posted by Steve.
https://butshouldwe.com
