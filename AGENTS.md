# AGENTS.md

## Cursor Cloud specific instructions

This repository is the classic GitHub **Hello-World** learning repo. It is intentionally
minimal and has **no application to build or run**:

- No source code, package manager, or dependencies (no `package.json`, `requirements.txt`,
  `go.mod`, `Cargo.toml`, etc.).
- No services, database, containers, or `docker-compose`.
- No automated tests, lint config, build system, or CI workflows.
- The only tracked content is `README.md`.

Because there is nothing to install, the startup **update script is intentionally a no-op**
(dependency refresh is not applicable). Do not add install/build/test steps to it unless real
project code with dependencies is introduced.

### What "running the product" means here

The repository's purpose is to practice the **Git/GitHub workflow**. The end-to-end
"application" is therefore the git flow itself. To exercise it:

```bash
git checkout -b <branch>
# edit files (e.g. README.md)
git add -A
git commit -m "<message>"
git push -u origin <branch>
```

Available tooling in the VM: `git`, plus `node` and `python3` are preinstalled if ever needed.

### If this repo grows into a real project

If application code and a dependency manifest are added later, update the startup update
script to install those dependencies (e.g. `npm install`, `pip install -r requirements.txt`,
`uv sync`) and document how to lint/test/build/run the new service(s) here.
