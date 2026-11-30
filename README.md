# agentscore/.github

The AgentScore organization's public GitHub profile.

The profile rendered at [github.com/agentscore](https://github.com/agentscore) lives at [`profile/README.md`](./profile/README.md).

It also holds [`dependency-scan`](./dependency-scan/action.yml), the composite action every AgentScore repository runs as its `Dependency scan` check. It scans every lockfile and requirements file it finds, walking the repository recursively, with [OSV-Scanner](https://github.com/google/osv-scanner). This repository's own `Dependency scan` check runs the action against a known-vulnerable fixture, a clean one and an empty tree.

For everything else about AgentScore, including our agents and how to reach us, see [agentscore.com](https://www.agentscore.com).
