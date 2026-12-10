<p align="center">
  <img src="./assets/dandori-logo.png" alt="DANDORI logo" width="160">
</p>

<h1 align="center">DANDORI（段取り）</h1>

<p align="center">
  人間が範囲を決め、GitHub Copilotのエージェントが作業を進める。
</p>

<p align="center">
  <a href="./README.md">English</a> · 日本語 · <a href="./LICENSE">MIT License</a>
</p>

DANDORIはGitHub Copilot Custom Agentsで調査から実装・テストまでを進めるための仕組みです。人間が作業の目的、設計方針、完了条件、許可する操作を承認し、エージェントが合意した設計と承認範囲内で実装方法を選びます。

[インストール](#インストール) · [使い方](#使い方) · [安全性と制約](#安全性と制約) · [詳しいドキュメント](#ドキュメント)

## 主な機能

- 設計の対話: 実装前に設計方針を提示し、人間が具体的な詳細を質問・訂正できます。
- 承認範囲内の自律作業: エージェントが調査結果に応じて作業方法を変更し、範囲内の問題を修正します。
- 並列実行: 独立した作業は原則として並行して進め、依存関係や操作の競合がある場合は順序を調整します。
- 独立レビュー: Orchestratorは変更のリスクと検証の必要性に応じてReviewerに依頼します。必須のレビューや検証は省略しません。
- コマンド実行の制御: CommandRunnerを通じて、登録済みのコマンドを承認された範囲内で実行します。
- 共通品質: ExecutorとReviewerはコード・テスト・設計の[共通のエンジニアリング原則](.copilot/skills/engineering-workflow/SKILL.md)を使い、厳格な委譲範囲内で具体的な手法を自律的に選びます。

## 仕組み

```mermaid
flowchart TD
    U[Human] -->|Goal and approval| O[Orchestrator]
    O -->|Delegate| E[Executor]
    E -->|Results and evidence| O
    O -->|When warranted or required| R[Reviewer]
    R -->|Findings| O
    O -->|Verified results| U
```

| エージェント | 役割 |
| --- | --- |
| Orchestrator | 人間への承認依頼、作業の委譲、結果の確認、完了判定 |
| Executor | 調査、設計、実装、テスト、修正 |
| Reviewer | 独立した設計・コードレビュー。ソースの編集やリモートへの書き込みは行わない |

## インストール

### 動作環境

- GitHub Copilot Custom AgentsとAgent-scoped Hooksを利用できる環境（VS Code上のCopilotセッションを含む）
- macOS、Linux、WSL2のいずれかと、CommandRunnerを動かすためのNode.js（ネイティブWindowsは非対応）

旧Localハーネス（`target: vscode`）は非対応です。

### セットアップ

```sh
git clone https://github.com/yaona807/dandori.git
cd dandori
mkdir -p ~/.copilot/agents ~/.copilot/skills
cp packages/copilot/agents/*.agent.md ~/.copilot/agents/
cp -R packages/copilot/skills/. ~/.copilot/skills/
```

既存のDANDORIから更新する場合は、由来を確認したうえでDANDORIが配置した旧`test-design`・`code-review` Skillディレクトリのみを取り除きます。旧`engineering-workflow`もDANDORI由来であれば新しい完全なディレクトリに置き換え、旧ファイルを残さないようにします。他のSkillや利用者が独自に変更したファイルは削除しないでください。

続けて[CommandRunnerのセットアップ手順](.copilot/skills/command-runner/references/README_ja.md)に従って初期設定を済ませてください。VS Codeでは `chat.useCustomAgentHooks` を有効にし、Chat DiagnosticsでHookが読み込まれたことを確認します。

既存のDANDORIを更新する場合は、旧Researcher、Writer、Local専用プロファイルなど、不要になった定義を取り除いてください。[移行と動作確認の詳細](docs/architecture_ja.md)も参照してください。

## 使い方

1. Copilotで `Orchestrator` を選択します。
2. 依頼を入力します。例: 「テストが失敗する原因を調べ、必要な修正をしてください。」
3. Orchestratorが提示するTask Flow Review（TFR）で、設計方針（判明している場合）、目的、作業範囲、完了条件、検証方法を確認し、必要に応じて質問・訂正します。
4. 内容に同意したら、提示された承認トークンをそのまま返信します。先に調査が必要な場合はTFRで調査を承認し、調査後に設計を確認・合意してから実装に進みます。同じ権限を二重に承認する必要はありません。
5. Orchestratorが合意した設計・承認範囲内で実装を委譲し、結果と検証内容を報告します。

承認範囲を広げる必要が生じた場合は、OrchestratorがTask Flow Change（TFC）で差分の承認を求めます。

## 安全性と制約

DANDORIの承認はエージェントに許可する作業の範囲を定めるもので、すべてのツールを機械的に制限するOSサンドボックスではありません。Copilot側の権限設定や承認は引き続き必要です。GitHubに書き込むには、明示的な権限と操作ごとのHost承認の両方が必要です。

DANDORIはセッション内の作業を対象とします。セッションをまたいで処理を永続化するワークフローエンジンではありません。

## 開発方針

人間が作業の目的・設計の方向性・権限を決め、AIが設計を提案し、合意した範囲内で実装方法を選びます。モデルの能力が向上したときは、不要になった仕組みを減らし、人間の権限と必要な検証は維持します。

コードを変更するときは、AIの作業速度だけでなく、チーム全体がコードを理解し、レビュー・変更・運用する負担を重視します。

## ドキュメント

| 内容 | リンク |
| --- | --- |
| 承認、委譲、レビュー、Memory、運用の詳細 | [仕組みと運用](docs/architecture_ja.md) |
| コマンドの登録・実行 | [CommandRunner](.copilot/skills/command-runner/references/README_ja.md) |
| 実装・レビューの原則 | [共通のエンジニアリング原則](.copilot/skills/engineering-workflow/SKILL.md) |
| ハーネスの設計方針と出典 | [設計原則](docs/durable-engineering-principles.md) |
| 実機での検証 | [適合性テスト](tests/conformance.md) |

## コントリビューション

不具合や改善提案は[Issues](https://github.com/yaona807/dandori/issues)へお寄せください。開発時の検証コマンドは[仕組みと運用](docs/architecture_ja.md)に記載しています。静的CIだけではCopilot上のエージェントの動作を保証できません。

## ライセンス

[MIT License](./LICENSE)。開発ワークフローの一部はPstackを参考にしています。[ライセンスと出典](.copilot/skills/engineering-workflow/PSTACK-NOTICE.md)を参照してください。

DANDORIは独立したOSSであり、GitHubやMicrosoftの公式プロジェクトではありません。
