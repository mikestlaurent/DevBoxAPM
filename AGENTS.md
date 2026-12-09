# AGENTS.md — DevBoxAPM

Machine-readable reference for AI agents and automation tooling consuming this repository.
Human engineers: see [README.md](README.md).

---

## Package

```yaml
name: devbox-apm
manifest: apm.yml                  # authoritative dependency manifest
lockfile: apm.lock.yaml
package_manager: apm  # npm install -g @microsoft/apm
install_command: "apm install mstlaure/DevBoxAPM#v0.9.0"
```

---

## Dependencies

```yaml
dependencies:
  apm:
    - obra/superpowers
    - anthropics/claude-plugins-official/plugins/code-review
    - anthropics/claude-plugins-official/plugins/security-guidance
    - anthropics/claude-plugins-official/plugins/frontend-design
    - anthropics/claude-plugins-official/plugins/feature-dev
    - anthropics/claude-plugins-official/plugins/commit-commands
    - anthropics/claude-plugins-official/plugins/pr-review-toolkit
    - git: https://github.com/likec4/likec4.git
      path: skills/likec4-dsl
      ref: v1.61.1
    - temporalio/skill-temporal-developer#v0.7.0

  mcp:
    - io.github.github/github-mcp-server
    - name: likec4
      registry: false
      transport: stdio
      command: likec4
      args: ["mcp"]
```

---

## Commands

| Intent | Command |
|--------|---------|
| Install DevBoxAPM | `apm install mstlaure/DevBoxAPM#v0.9.0` |
| Verify install state | `apm install && apm pack --dry-run` |
| Add a dependency | Edit `dependencies` in `apm.yml`, then `apm install` |
| Release a new version | `git tag vX.Y.Z -m "<reason>" && git push origin vX.Y.Z` |
| Validate lockfile is in sync | `apm install && git diff --exit-code apm.lock.yaml` |
