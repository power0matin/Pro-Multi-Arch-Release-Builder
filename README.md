<h1 align="center">🏗️ Pro Multi-Arch Release Builder (Go)</h1>

<!-- repo-badges:start -->
<p align="center">
  <a href="https://hits.sh/github.com/power0matin/Pro-Multi-Arch-Release-Builder/"><img src="https://hits.sh/github.com/power0matin/Pro-Multi-Arch-Release-Builder.svg?style=flat-square&amp;label=Views&amp;labelColor=18181B&amp;color=0EA5E9&amp;logo=github" alt="Repository Views"/></a>
  <a href="https://github.com/power0matin/Pro-Multi-Arch-Release-Builder/stargazers"><img src="https://img.shields.io/github/stars/power0matin/Pro-Multi-Arch-Release-Builder?style=flat-square&amp;label=Stars&amp;labelColor=18181B&amp;color=F59E0B&amp;logo=github&amp;logoColor=white" alt="GitHub Stars"/></a>
  <a href="https://github.com/power0matin/Pro-Multi-Arch-Release-Builder/forks"><img src="https://img.shields.io/github/forks/power0matin/Pro-Multi-Arch-Release-Builder?style=flat-square&amp;label=Forks&amp;labelColor=18181B&amp;color=6366F1&amp;logo=github&amp;logoColor=white" alt="GitHub Forks"/></a>
  <a href="https://github.com/power0matin/Pro-Multi-Arch-Release-Builder/issues"><img src="https://img.shields.io/github/issues/power0matin/Pro-Multi-Arch-Release-Builder?style=flat-square&amp;label=Issues&amp;labelColor=18181B&amp;color=22C55E&amp;logo=github&amp;logoColor=white" alt="GitHub Issues"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/power0matin/Pro-Multi-Arch-Release-Builder?style=flat-square&amp;label=License&amp;labelColor=18181B&amp;color=EF4444&amp;logo=github&amp;logoColor=white" alt="GitHub License"/></a>
</p>
<!-- repo-badges:end -->

**Build professional, reproducible, multi-platform releases from a single ZIP.**

<p align="center">
  <a href="https://github.com/your-org/your-repo/actions"><img src="https://img.shields.io/github/actions/workflow/status/your-org/your-repo/release.yml?label=CI%2FCD&logo=github-actions" alt="Build"></a>
  <a href="https://github.com/your-org/your-repo/releases"><img src="https://img.shields.io/github/v/release/your-org/your-repo?logo=github" alt="Latest Release"></a>
  <a href="https://go.dev/"><img src="https://img.shields.io/badge/Go-%E2%89%A51.20-00ADD8?logo=go" alt="Go"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-informational.svg" alt="License: MIT"></a>
  <a href="https://www.conventionalcommits.org/en/v1.0.0/"><img src="https://img.shields.io/badge/Conventional%20Commits-1.0.0-orange.svg" alt="Conventional Commits"></a>
  <a href="./CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
</p>

> Drop `input/<name>.zip` in the repo, run one command, and get a **full GitHub-Release-ready bundle**:
> ✅ Cross-compiled archives
> 🧾 SHA256 checksums
> 📝 `RELEASE.md` (human-readable)
> 🧰 `release.manifest.json` (machine-readable)

 
<p align="center">
  <a href="https://matinshahabadi.ir/projects/pro-multi-arch-release-builder/"><img src="https://img.shields.io/badge/Portfolio-View%20project-0EA5E9?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="View project on Matin Shahabadi's portfolio"></a>
</p>

## 📚 Table of Contents

* [Features](#-features)
* [Requirements](#-requirements)
* [Quick Start](#-quick-start)
* [Naming (Your Request)](#-naming-your-request)
* [How It Works](#-how-it-works)
* [Outputs](#-outputs)
* [Configuration & Environment Variables](#-configuration--environment-variables)
* [Docker (Reproducible / Isolated)](#-docker-reproducible--isolated)
* [CI/CD on GitHub Actions](#-cicd-on-github-actions)
* [Versioning & Releases](#-versioning--releases)
* [Extending the Platform Matrix](#-extending-the-platform-matrix)
* [Troubleshooting](#-troubleshooting)
* [Security Policy](#-security-policy)
* [Contributing & Code Style](#-contributing--code-style)
* [FAQ](#-faq)
* [Repository Layout](#-repository-layout)
* [License](#-license)

 
## 🚀 Features

* ✅ **Dynamic naming**: all asset filenames are **prefixed by your input ZIP name**.
  Example: `input/myapp.zip` → `myapp-linux-amd64.tar.gz`, `myapp-windows-amd64.zip`, etc.
* 🧱 **Reproducible outputs** with fixed mtime, numeric owners, sorted entries, and stable SHA256 hashes.
* ⚡ **Parallel compilation** with job throttling (`NUM_JOBS`).
* 🔎 **Auto-detects the main package** (prefers `./cmd/*`; errors clearly if multiple mains are found).
* 🗂️ **Complete release surfaces**: human list (`RELEASE.md`) + JSON manifest (`release.manifest.json`).
* 🐳 **Dockerfile** for deterministic, isolated builds.
* 🤖 **GitHub Actions** workflow for CI/CD.
* 🧪 **Makefile** for local developer ergonomics.
* 🧰 **Highly configurable**: binary name, artifact prefix, build path, CGO, linker flags, and more.

 
## 🧾 Requirements

* **OS**: Linux/macOS with a POSIX shell (Bash)
* **Tools**: `bash`, `unzip`, `zip`, `tar`, `sha256sum`, `python3`, `go` (Go ≥ 1.20)
* **Optional**: Docker (recommended for consistent toolchains)

> 💡 If your project requires CGO or native libraries, prefer running the build in a container or CI runner with proper cross-toolchains.

 
## ⚡ Quick Start

```bash
# 1. Make build script executable
chmod +x build.sh

# 2. Run build with your source ZIP
./build.sh input/myapp.zip
```

✅ Outputs will appear in `./myapp/`:

* `myapp-source.zip`, `myapp-source.tar.gz`
* `Assets/*`
* `RELEASE.md`
* `release.manifest.json`

 
## 🧩 Naming (Your Request)

* Asset filenames use the **input ZIP name** as prefix:
  `input/<NAME>.zip` → `<NAME>-linux-*.tar.gz`, `<NAME>-windows-amd64.zip`, …
* Checksum sidecars are named **without** the archive suffix:
  `myapp-linux-amd64.sha256` ✅ (not `myapp-linux-amd64.tar.gz.sha256`)

Override options:

```bash
# Different binary name inside the archive
export OUTPUT_NAME=mybinary

# Different artifact filename prefix
export ARTIFACT_PREFIX=myrelease
```

 
## 🧠 How It Works

```mermaid
flowchart LR
  A[input/<name>.zip] --> B[build.sh]
  B --> C[Extract to ./<name>/src]
  C --> D[Auto-detect BUILD_PATH]
  D --> E[Parallel cross-compile (Go)]
  E --> F[Package archives + SHA256]
  F --> G[RELEASE.md + release.manifest.json]
  G --> H[./<name>/Assets + source archives]
```

**Default Target Matrix**

* 🐧 Linux: `386`, `amd64`, `arm64`, `armv5`, `armv6`, `armv7`, `s390x` → `.tar.gz`
* 🪟 Windows: `amd64` → `.zip`

 
## 📦 Outputs

Example `RELEASE.md`:

```markdown
# Release Assets

| File                     | Size   | SHA256 |
| ------------------------ | ------ | ------ |
| myapp-linux-amd64.tar.gz | 7.2 MB | 1b2f…  |
| myapp-linux-arm64.tar.gz | 7.1 MB | 8a91…  |
| myapp-windows-amd64.zip  | 8.0 MB | 3c44…  |

> Total assets: 8
```

Example `release.manifest.json`:

```json
{
  "generated_at": "2025-09-15T09:30:00Z",
  "assets": [
    { "name": "myapp-linux-amd64.tar.gz", "size": 7543210, "sha256": "1b2f..." },
    { "name": "myapp-windows-amd64.zip", "size": 8123456, "sha256": "3c44..." }
  ]
}
```

 
## ⚙️ Configuration & Environment Variables

| Variable            | Default                     | Description                                 |
| ------------------- | --------------------------- | ------------------------------------------- |
| `BUILD_PATH`        | auto-detected               | Path to the directory containing `main.go`. |
| `OUTPUT_NAME`       | `<name>`                    | Binary name inside archives.                |
| `ARTIFACT_PREFIX`   | `<name>`                    | Filename prefix for assets.                 |
| `NUM_JOBS`          | CPU cores                   | Parallel build slots.                       |
| `CGO_ENABLED`       | `0`                         | Set to `1` if your app needs CGO.           |
| `LDFLAGS`           | `-s -w`                     | Linker flags.                               |
| `GOFLAGS`           | `-buildvcs=false -trimpath` | Reproducible outputs.                       |
| `SOURCE_DATE_EPOCH` | `1577836800`                | Base mtime for deterministic archives.      |

 
## 🐳 Docker (Reproducible / Isolated)

```bash
# Build the image
docker build -t pro-release .

# Run the build
docker run --rm -v "$PWD:/work" pro-release bash -lc './build.sh input/myapp.zip'
```

> 🧊 Ensures pinned toolchain versions and host-independent outputs.

 
## 🤖 CI/CD on GitHub Actions

* **Workflow**: `.github/workflows/release.yml`
* **Triggers**:

  * `workflow_dispatch` with `input_zip`
  * `v*` tag push → GitHub Release with assets

**Permissions**
Uses `GITHUB_TOKEN` (`contents: write`) to publish assets.

**Artifacts**

* Non-tag builds: `actions/upload-artifact`
* Tag builds: `softprops/action-gh-release`

 
## 🧭 Versioning & Releases

* Semantic Versioning: `MAJOR.MINOR.PATCH`
* Follows [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

Typical release flow:

```bash
git tag v1.2.3
git push origin v1.2.3
```

CI builds and publishes assets automatically.

 
## 🧱 Extending the Platform Matrix

1. Edit target arrays in `build.sh` (`linux_targets` / `windows_targets`).
2. Update `build_one()` for new packaging types if needed.
3. Reflect changes in the README.

> 🧰 For musl or CGO builds, use a compatible container or runner.

 
## 🧰 Troubleshooting

| Issue                                | Cause / Fix                                                |
| ------------------------------------ | ---------------------------------------------------------- |
| **“Could not uniquely detect main”** | Multiple mains found → set `BUILD_PATH`.                   |
| **`go: no Go files`**                | Wrong `BUILD_PATH`.                                        |
| **CGO link errors**                  | Enable CGO and ensure toolchains are installed.            |
| **Non-GNU tar warning**              | Prefer Docker or install GNU tar for full reproducibility. |
| **Checksum mismatch**                | Any change requires re-running `build.sh`.                 |

 
## 🔐 Security Policy

If you discover a security issue, use responsible disclosure.
Open a private advisory in GitHub or contact maintainers via email.

 
## 🤝 Contributing & Code Style

* Pull Requests welcome — open an Issue first for major changes.
* Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
* Lint shell scripts with `shellcheck`.
* Include `RELEASE.md` excerpts in PRs when relevant.

 
## ❓ FAQ

**Why are checksums stored without the archive extension?**
→ Easier to reference in release notes.

**Multiple Go modules?**
→ Set `BUILD_PATH` per module.

**Binary name vs prefix?**
→ `OUTPUT_NAME` controls binary name, `ARTIFACT_PREFIX` controls asset filenames.

**Verify an asset:**

```bash
sha256sum -c myapp-linux-amd64.sha256 < myapp-linux-amd64.tar.gz
```

 
## 🗂️ Repository Layout

```
.
├─ build.sh
├─ tools/
│  └─ release_list.py
├─ .github/
│  └─ workflows/
│     └─ release.yml
├─ Dockerfile
├─ Makefile
└─ README.md
```

 
## 📄 License

Released under the **MIT License**.
See [`LICENSE`](./LICENSE) for details.

## 📬 Contact

**Matin Shahabadi (متین شاه‌آبادی / متین شاه آبادی)**

* Website: [matinshahabadi.ir](https://matinshahabadi.ir)
* Email: [me@matinshahabadi.ir](mailto:me@matinshahabadi.ir)
* GitHub: [power0matin](https://github.com/power0matin)
* LinkedIn: [matin-shahabadi](https://www.linkedin.com/in/matin-shahabadi)

<p align="center">
  <b>If this helped you, consider giving it a star!</b><br>
  <sub>Your support keeps the project alive and helps others find it.</sub>
</p>

<!-- Copy-paste in your Readme.md file -->
<p align="center">
  <a href="https://next.ossinsight.io/widgets/official/analyze-repo-stars-history?repo_id=1056831441" target="_blank" style="display: block" align="center">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://next.ossinsight.io/widgets/official/analyze-repo-stars-history/thumbnail.png?repo_id=1056831441&amp;image_size=auto&amp;color_scheme=dark" width="721" height="auto">
      <img alt="Star History of power0matin/Pro-Multi-Arch-Release-Builder" src="https://next.ossinsight.io/widgets/official/analyze-repo-stars-history/thumbnail.png?repo_id=1056831441&amp;image_size=auto&amp;color_scheme=light" width="721" height="auto">
    </picture>
  </a>
</p>

<!-- Made with [OSS Insight](https://ossinsight.io/) -->

<p align="center">
  Created by <a href="https://github.com/power0matin">power0matin</a>
</p>
