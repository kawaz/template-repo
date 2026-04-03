# GitHub リポジトリセットアップ手順

## 1. Template Repository 設定

Settings → General → Template repository にチェック

## 2. Branch Protection

Settings → Branches → Add branch protection rule

- Branch name pattern: `main`
- 推奨設定:
  - [x] Require a pull request before merging
  - [x] Require status checks to pass before merging
    - Status checks: `check`
  - [x] Require branches to be up to date before merging

## 3. Secrets & Variables

Settings → Secrets and variables → Actions

### 言語別に必要な Secrets

| Secret | 用途 | 備考 |
|---|---|---|
| `NPM_TOKEN` | npm publish | Granular Access Token 推奨 |

## 4. GitHub Pages（docs を公開する場合）

Settings → Pages → Source: GitHub Actions

## 5. コード署名（Releases）

リリースバイナリの署名が必要な場合:

- macOS: Apple Developer ID + notarize
- 詳細はプロジェクト固有の設定に依存

## 6. Dependabot

`.github/dependabot.yml` を追加:

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```
