# Changelog

## [v0.1.1](https://github.com/usadamasa/go-template/compare/v0.1.0...v0.1.1) - 2026-12-31

### Dependencies
- chore(deps): Bump codecov/codecov-action from 7.1.1 to 7.2.0 by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/73
- chore(deps): Bump go-arch-metrics from `66c78d2` to `c4facb0` by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/72
- chore(deps): Bump nixpkgs from `23bf328` to `08188e7` by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/74

## [v0.1.0](https://github.com/usadamasa/go-template/compare/v0.0.7...v0.1.0) - 2026-12-28

### Features
- ci: 週次の vulncheck で goreleaser の配布バイナリを binary モードでも検査する by @usadamasa in https://github.com/usadamasa/go-template/pull/71
### Bug Fixes
- ci: setup-nix の修正を取り込み、cache がヒットしたときの CI の失敗を避ける by @usadamasa in https://github.com/usadamasa/go-template/pull/58
### Refactoring
- setup-nix を gh-manage の共有 action へ移行する by @usadamasa in https://github.com/usadamasa/go-template/pull/30
- ci: pull_request の types に edited を足す by @usadamasa in https://github.com/usadamasa/go-template/pull/32
- ci: pull_request の types から edited を外す by @usadamasa in https://github.com/usadamasa/go-template/pull/35
- ci: actions.lock の検証を gh-manage の共有 composite に置き換える by @usadamasa in https://github.com/usadamasa/go-template/pull/36
- go-arch-metrics を flake input で入れ Intel Mac を対象外にする by @usadamasa in https://github.com/usadamasa/go-template/pull/40
- build: devShell の go を go.dev の配布バイナリに差し替える by @usadamasa in https://github.com/usadamasa/go-template/pull/43
- CI の nix store のキャッシュを default branch で作る by @usadamasa in https://github.com/usadamasa/go-template/pull/45
- chore: devShell の Go を nixpkgs の go_1_27 だけから取り、配布バイナリの保守をなくす by @usadamasa in https://github.com/usadamasa/go-template/pull/59
- ci: 低リスクの Dependabot PR に auto-merge を予約する by @usadamasa in https://github.com/usadamasa/go-template/pull/68
- ci: govulncheck を週次でも回す by @usadamasa in https://github.com/usadamasa/go-template/pull/69
- ci: enhancement の PR で minor を上げ、リリースノートを種類で分ける by @usadamasa in https://github.com/usadamasa/go-template/pull/70
### Documentation
- docs: private リポジトリの flake.lock 更新を gh-manage の composite へ案内する by @usadamasa in https://github.com/usadamasa/go-template/pull/53
### Dependencies
- chore(deps): Bump actions/create-github-app-token from 3.2.0 to 3.3.0 by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/25
- chore(deps): Bump Songmu/tagpr from 1.20.3 to 1.21.3 by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/24
- chore(deps): Bump nixpkgs from `02c087f` to `3ec6363` by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/34
- chore(deps): Bump nixpkgs from `3ec6363` to `0bb2eed` by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/37
- chore(deps): Bump Songmu/tagpr from 1.21.3 to 1.21.4 by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/33
- Go を 1.27.4 に上げる (セキュリティリリース対応) by @usadamasa in https://github.com/usadamasa/go-template/pull/38
- go-arch-metrics を 2026.1111.0 に上げ analyze-modularity を --strict --quiet にする by @usadamasa in https://github.com/usadamasa/go-template/pull/39
- build: go-arch-metrics の flake input を 183e30f へ上げる by @usadamasa in https://github.com/usadamasa/go-template/pull/44
- build: go-arch-metrics の flake input を 2026.1111.1 へ上げる by @usadamasa in https://github.com/usadamasa/go-template/pull/47
- chore(deps): Bump go-arch-metrics from `2231dcd` to `75fe57a` by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/49
- chore(deps): Bump nixpkgs from `0bb2eed` to `d5cc683` by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/48
- chore(deps): Bump Songmu/tagpr from 1.21.4 to 1.22.0 by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/41
- chore(deps): Bump go-arch-metrics from `75fe57a` to `b4d0d2e` by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/55
- chore(deps): Bump nixpkgs from `d5cc683` to `e713fda` by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/54
- chore(deps): Bump actions/create-github-app-token from 3.3.0 to 3.4.0 by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/50
- chore(deps): Bump actions/create-github-app-token from 3.4.0 to 3.5.0 by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/65
- chore(deps): Bump Songmu/tagpr from 1.22.0 to 1.22.1 by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/64
- chore(deps): Bump nixpkgs from `e713fda` to `23bf328` by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/66
- chore(deps): Bump go-arch-metrics from `b4d0d2e` to `66c78d2` by @dependabot[bot] in https://github.com/usadamasa/go-template/pull/67

## [v0.0.7](https://github.com/usadamasa/go-template/compare/v0.0.6...v0.0.7) - 2026-10-21

- ci: Dependabot で gomod・github-actions・nix を週次で更新する by @usadamasa in https://github.com/usadamasa/go-template/pull/22
- devShell の Go を 1.27.3 に上げて GO-2026-6809 を解消する by @usadamasa in https://github.com/usadamasa/go-template/pull/27

## [v0.0.6](https://github.com/usadamasa/go-template/compare/v0.0.5...v0.0.6) - 2026-10-17

- chore: ツールチェーンを更新し go-arch-metrics と pinact を組み込む by @usadamasa in https://github.com/usadamasa/go-template/pull/13
- chore: GitHub Actions の固定を pinact から gh-actions-lock へ移行する by @usadamasa in https://github.com/usadamasa/go-template/pull/15
- chore: gh-actions-lock を v0.2.0 へ上げ ci-status-check を ubuntu-slim にする by @usadamasa in https://github.com/usadamasa/go-template/pull/16
- chore: 開発ツールの管理を aqua から Nix の devShell へ移す by @usadamasa in https://github.com/usadamasa/go-template/pull/17
- docs: devShell の読み込み手順から nix develop の補足を消す by @usadamasa in https://github.com/usadamasa/go-template/pull/18
- ci: リリースの Go と goreleaser を Nix の devShell から取る by @usadamasa in https://github.com/usadamasa/go-template/pull/19
- ci: tagpr の App トークン取得を client-id で指定する by @usadamasa in https://github.com/usadamasa/go-template/pull/20
- ci: tagpr の App トークンの権限を絞る by @usadamasa in https://github.com/usadamasa/go-template/pull/21

## [v0.0.5](https://github.com/usadamasa/go-template/compare/v0.0.4...v0.0.5) - 2026-09-06

- chore(tagpr): App ID をワークフローに直書きして repository variable を不要にする by @usadamasa in https://github.com/usadamasa/go-template/pull/11

## [v0.0.4](https://github.com/usadamasa/go-template/compare/v0.0.3...v0.0.4) - 2026-02-08
- バージョン表示フォーマットをorm-discovery-mcp-goに合わせる by @usadamasa in https://github.com/usadamasa/go-template/pull/9

## [v0.0.3](https://github.com/usadamasa/go-template/compare/v0.0.2...v0.0.3) - 2026-02-08
- バージョン表示でcommit/dateが不明な場合に括弧を省略 by @usadamasa in https://github.com/usadamasa/go-template/pull/7

## [v0.0.2](https://github.com/usadamasa/go-template/compare/v0.0.1...v0.0.2) - 2026-02-08
- go install時のバージョン情報をReadBuildInfoでフォールバック by @usadamasa in https://github.com/usadamasa/go-template/pull/4

## [v0.0.2](https://github.com/usadamasa/go-template/compare/v0.0.1...v0.0.2) - 2026-02-08
- go install時のバージョン情報をReadBuildInfoでフォールバック by @usadamasa in https://github.com/usadamasa/go-template/pull/4

## [v0.0.1](https://github.com/usadamasa/go-template/commits/v0.0.1) - 2026-02-08
- テンプレートplaceholderを実際の値に置換 by @usadamasa in https://github.com/usadamasa/go-template/pull/1
- tagprワークフローを1ジョブ構成にリファクタリング by @usadamasa in https://github.com/usadamasa/go-template/pull/2
