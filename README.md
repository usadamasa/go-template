# go-template

Short description of what this project does.

## Installation

```bash
go install github.com/usadamasa/go-template@latest
```

Or download from [Releases](https://github.com/usadamasa/go-template/releases).

## Usage

```bash
go-template --help
```

## Development

### Prerequisites

- [Nix](https://nixos.org/) with flakes enabled
- [direnv](https://direnv.net/) + [nix-direnv](https://github.com/nix-community/nix-direnv)

### Setup

```bash
# Load the devShell via nix-direnv
direnv allow
```

Go と開発ツール (go-task、goimports、golangci-lint、gosec、govulncheck、go-arch-lint、
analyze-modularity / analyze-arch-lint、goreleaser、yamllint) は `flake.nix` の devShell で揃える。
版は `flake.lock` が固定する nixpkgs で決まり、CI も同じ flake を使う。
nixpkgs に無い `analyze-*` は go-arch-metrics の flake を input にして入れる。

`go.mod` の `go` ディレクティブは devShell の Go と揃え、`GOTOOLCHAIN=local` でずれたら失敗させる。
ツールの版を上げるときは `nix flake update` で `flake.lock` を更新する。
`flake.lock`・`go.mod`・GitHub Actions の更新は Dependabot が週次で PR を出す (`.github/dependabot.yml`)。
`nix flake update` と Dependabot は go-arch-metrics を default branch の先頭へ動かす。plugin のリリースにそろえるときは
`nix flake lock --override-input go-arch-metrics github:usadamasa/go-arch-metrics/<tag>` で取る
(go-arch-metrics の setup skill の `references/tools.md`)。

### Commands

```bash
# Build
task build

# Run tests
task test

# Run linters (yamllint, golangci-lint)
task lint

# Security checks (govulncheck, gosec)
task lint:sec

# Reachable vulnerabilities only (part of lint:sec, also run weekly)
task vulncheck

# Architecture lint (go-arch-lint, analyze-arch-lint, analyze-modularity)
task arch-lint

# Format code
task format

# Full CI check
task ci

# Clean build artifacts
task clean
```

### Architecture Metrics

lint 構成は Claude Code plugin [go-arch-metrics](https://github.com/usadamasa/go-arch-metrics) の
`setup` skill に沿っている｡

| ファイル | 役割 |
|---|---|
| `.golangci.yml` | 認知的複雑度・循環複雑度・関数長・ネスト深さ・保守性指数のしきい値 |
| `.go-arch-lint.yml` | パッケージ依存方向 (役割単位の component: `cli` → `shared_internal`) |
| `flake.nix` | nixpkgs に無い `analyze-modularity` / `analyze-arch-lint` を go-arch-metrics の flake input から入れる |

ベースライン測定は `go-arch-metrics:measure`､数値の解釈は `go-arch-metrics:evaluate` を使う｡

## CI/CD Setup

### GitHub Actions ワークフロー

| ワークフロー | トリガー | 内容 |
|---|---|---|
| CI (`ci.yaml`) | PR, merge group | テスト､リント (+ セキュリティ)､アーキテクチャリント､actions-lock 検証 |
| tagpr (`tagpr.yaml`) | main push | リリースPR作成､タグ付け､GoReleaser でリリース |
| pr-labels (`pr-labels.yaml`) | PR | PR が閉じる issue の種類のラベルを PR へ写す (バージョンの上がり方とリリースノートの分類に使う) |
| dependabot-auto-merge (`dependabot-auto-merge.yaml`) | Dependabot の PR | patch・minor と `flake.lock` の更新に auto-merge を予約 (major は手動) |
| vulncheck (`vulncheck.yaml`) | 週次, 手動 | `task vulncheck` で到達する脆弱性を検査 (合否)､`task vulncheck:module` と `task vulncheck:binary` (goreleaser でビルドしたバイナリの検査) の結果を job summary に表示 |
| Nix cache (`nix-cache.yaml`) | main push, 週次, 手動 | PR の CI が戻す nix store のキャッシュを default branch で保存 |

GitHub Actions は `uses:` にタグを書き、対応するコミット SHA を `.github/workflows/actions.lock` に記録している｡
バージョンを上げるときは `uses:` のタグを書き換えて `gh actions-lock` を実行し、workflow と lockfile を同じコミットに入れる｡

### 必要な GitHub リポジトリ設定

tagpr､GoReleaser､Dependabot の自動マージが動作するために以下の Secret の設定が必要:

| 種類 | 名前 | 説明 |
|---|---|---|
| Secret | `TAGPR_PRIVATE_KEY` | tagpr 用 GitHub App の Private Key |
| Dependabot secret | `DEPENDABOT_AUTOMERGE_TOKEN` | Dependabot の PR に auto-merge を予約する fine-grained PAT |

自動マージには､リポジトリの auto-merge の有効化と､main の ruleset で `ci-status-check` を必須チェックにすることも要る｡
必須チェックが無いと､CI の結果を待たずにマージされる｡

App ID は秘密情報ではないため `tagpr.yaml` に直接書いてあり､リポジトリごとの
Variable 設定は不要｡`GITHUB_TOKEN` は GitHub Actions が自動的に提供するため設定不要｡

### セットアップ手順

1. GitHub App `usadamasa-tagpr` をこのリポジトリにインストールする
   (<https://github.com/settings/installations/101558454>)
2. Private Key を Secret として設定する:

```bash
gh secret set TAGPR_PRIVATE_KEY -R <owner>/<repo> < /path/to/private-key.pem
```

App を新しく作り直す場合に必要な権限は Contents: Read & Write､
Pull Requests: Read & Write､Issues: Read の 3 つ｡

## Template Customization

When using this as a template, replace the following placeholders:

| Placeholder | Description |
|-------------|-------------|
| `OWNER` | GitHub owner/organization name |
| `REPO` | Repository name |
| `BINARY_NAME` | Binary/executable name |
| `PROJECT_NAME` | Display name for the project |
| `[YEAR]` | Copyright year in LICENSE |

Files to update:
- `go.mod` - module path
- `main.go` - import paths
- `cmd/root.go` - command name and descriptions
- `Taskfile.yaml` - BINARY_NAME variable
- `.goreleaser.yaml` - project_name and build id
- `.go-arch-lint.yml` - vendors (add third-party packages as you introduce them)
- `LICENSE` - year and owner
- `README.md` - this file

`.github/dependabot.yml` has no placeholders and works as is. Two things it relies on are set outside the file:
- Dependabot security updates are a repository setting (Settings > Advanced Security). Enable them on the new repository.
- The `nix` ecosystem updates `flake.lock` inputs only; it has no security updates.
- The `nix` ecosystem does not run on private repositories (as of 2026-10). For a private repository, remove the `nix` entry and update `flake.lock` with a workflow that calls the [gh-manage `actions/update-flake-lock`](https://github.com/usadamasa/gh-manage/tree/main/actions/update-flake-lock) composite action instead. Pass it a PAT (such as `GH_AUTOMATION_TOKEN`) as `token`, since CI does not run on PRs created with `GITHUB_TOKEN`.

## License

MIT License - see [LICENSE](LICENSE) for details.
