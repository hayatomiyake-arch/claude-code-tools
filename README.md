# claude-code-tools

Claude Code のカスタムコマンド・プラグイン集

## /setup コマンド

プロジェクトフォルダを対話的にセットアップし、CLAUDE.md・エージェント・スキル・セキュリティ設定を自動生成します。

### 特徴

- あらゆる種類のプロジェクトに対応（プロダクト開発、ビジネス業務、データ分析、ドキュメント、学習等）
- セキュリティ監査の自動適用（.env ファイル保護、危険コマンド禁止）
- サブエージェント・カスタムスキル・エージェントチームの構成に対応
- CLAUDE.md のベストプラクティスに基づく設計

### インストール

#### Claude Code（CLI版）

```bash
cp setup.md ~/.claude/commands/setup.md
```

チャットで `/setup` を実行。

#### Cowork（プラグイン版）

[Releases](../../releases) から `project-setup-plugin.zip` をダウンロードし展開:

```bash
mkdir -p ~/.claude/plugins/project-setup
unzip project-setup-plugin.zip -d ~/.claude/plugins/project-setup/
```

チャットで `/project-setup:setup` を実行。

## ファイル構成

```
├── setup.md                    # セットアップコマンド本体
├── comparison-report.md        # 改良前後の比較レポート
├── claude-setup-command.zip    # Claude Code 用 zip
└── project-setup-plugin.zip    # Cowork プラグイン用 zip
```
