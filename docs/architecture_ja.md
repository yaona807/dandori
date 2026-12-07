[README](../README_ja.md) | [English](./architecture.md)

# DANDORIの仕組みと運用

GitHub Copilotハーネス専用のCustom Agentsによる、承認範囲内の自律作業と独立検証。VS Code上のCopilotセッションは対象ですが、旧Localハーネス（`target: vscode`）は非対応です。

**人間が目的・権限を一度承認し、Executorが必要十分な作業を完遂し、Orchestratorが必要または必須と判断した場合にReviewerが独立検証する。**

## Agent構成

| Agent | 担当 |
| --- | --- |
| Orchestrator | TFR/TFC承認、Contract、委譲、並列競合、監査、完了判定 |
| Executor | 調査、設計、コード変更、登録済みチェック、自己修正、承認済みUI/GitHub操作 |
| Reviewer | 独立した設計・コードレビュー、必要時だけ登録済みのソース非変更テスト。編集・リモート書込みはしない |

密接に関連する調査・修正・テストは1つのExecutorへまとめて委譲し、変更の性質に応じて作業量を調整します。Orchestratorは結果の証拠から独立レビューの必要性を判断します。低リスクで必要な確認が済んだ変更はReviewerを起動せず完了できますが、必須レビュー・検証は省略しません。独立した有益な作業は、Host容量・依存関係・承認範囲・共有上限・操作競合を考慮して原則並列に委譲します。競合する編集は直列化します。

## 開発原則

コードはチームの共有資産です。AI自身の作業速度ではなく、チーム全体が理解・レビュー・変更・運用するための総コストを最適化します。既存の合意と人間の作業を尊重し、変更を意味のある単位に保ち、通常の疑問は自律的に解決し、未解決の重要な判断のみ相談します。将来必要な判断背景は必要に応じて既存の正本に残し、個人の好みや完璧主義ではなく実質的な改善をレビューします。これらは権限拡張、必須検証の緩和、レビューや文書作成の追加義務を意味しません。

Executorは`engineering-workflow`を読み込み、証拠に基づく原因特定、データモデルの設計、必要十分な検証を行います。高度な要求をシンプルな構造で実現し、既存機構で対応できる軽微な問題に過剰な仕組みを追加しません。Reviewerも設計成果物と重大な過剰設計を評価します。これらの手法は承認済み権限・必須検証を変更しません。[PstackのMITライセンス・出典](../.copilot/skills/engineering-workflow/PSTACK-NOTICE.md)。

ExecutorとReviewerはDANDORI独自の[コード品質の10原則](../.copilot/skills/engineering-workflow/principles/README.md)を共有し、実装・レビュー時に索引と関連する詳細を参照します。

## ハーネス設計原則

- 恒久的な目的・価値観・制約と、モデルに依存する能力補完を区別する。
- 問題解決手順の指定より、意図・境界・検証可能な成果を重視する。
- 期待される利益が複雑性と運用コストに見合う場合のみ機構を追加する。
- 変更に応じた再現可能な根拠により、品質・安全性・費用・人間の負担を評価する。
- モデルの進化に伴い不要になった補助を再評価・削減する。必要な保護、人間の権限、必須検証は弱めない。

これはDANDORI開発者向けの原則であり、実行時の追加手順ではありません。[出典と評価設計](durable-engineering-principles.md)を参照してください。

## 承認と委譲

最初のTask Flow Review（TFR）で、Goal・完了条件・Capability・リソース境界・累積Effect・除外・検証を提示し、人間が明示承認します。承認トークンに添付ファイルがあっても、添付物はデータであって追加権限ではありません。

権限の拡張だけTask Flow Change（TFC）で差分承認します。認可の正本には、既存の追記型Authorization Patch/foldとContract Revisionを保持します。

Executorの委譲内容は目的・対象範囲・承認済みCapabilityの部分集合・成果物です。個別ファイルや操作IDを先に列挙せず、範囲内で新たな関連ファイルを見つけても司令塔へ戻りません。Workerの報告は権限を追加できません。

## 検証と安全境界

既存CommandRunner・Host承認・Hookはそのまま利用します。すべての編集ツールが契約を機械的に強制するサンドボックスとは主張しません。GitHubへの書き込みには、明示された外部権限と個別Host承認の両方が必要です。ブラウザは人間が共有したタブだけを操作します。

Reviewerは必要時にCommandRunnerで登録済みの読み取り系コマンドやソース非変更テストを実行できます。テスト用の有界な一時出力は承認範囲内で許可します。ソースを変更するテスト・フォーマッタはExecutorが担当します。

重複調査、同一状態での無益な再実行を避け、結果不明の外部副作用は実際の状態を確認してから判断します。

## Copilot Memoryによる振り返り

Orchestratorの`skills`に軽量な`task-reflection`を登録します。新しいTFRを作成する前に必要な関連メモリだけを参照し、作業中に再利用可能な教訓が検証できた場合、その時点で件数上限を設けず、重複しない有用な教訓を保存できます。最終監査や全履歴の読み取りを必須とはしません。ユーザーの継続的な許可により、DANDORIのHookは`store_memory`・`vote_memory`の完全一致ツールだけを都度承認なしで許可します（上位Host・組織ポリシーには従います）。メモリ操作は新しいTFR/TFCを必要とせず、他の外部書き込みや作業権限を拡大しません。新たなStop Hook、ワーカー、セッション間履歴DBは追加しません。Memoryはコード・テスト・恒久的なルールの正本ではありません。

ExecutorとReviewerも必要な場合に限り`read_memories`で過去の教訓を参照できます。保存・評価はできず、検証済みの学習候補（`memory_suggestions`）と根拠付きの訂正提案（`memory_feedback`）を通常の結果報告に任意で含めます。Orchestratorが品質と重複を確認して保存・評価します。Reviewerの指摘だけでは確定した教訓とみなしません。メモリ利用は任意で、Task Cardの必須項目や新しいエージェント・保存基盤は追加しません。Worker Hookは正確な`read_memories`だけを許可し、保存・評価ツールは拒否します。

Agentの正本は`.copilot/agents`で、配布先の`packages/copilot/agents`は**同一のCopilot形式をそのままコピー**します。旧Local形式からの変換は廃止しました。

## インストール・検証

1. [CommandRunner](../.copilot/skills/command-runner/references/README_ja.md)をユーザーレベルにインストールしAgent-scoped Hooksを有効化。
2. `packages/copilot/agents` と `packages/copilot/skills` の生成成果物をCopilotの探索場所へコピー。Skillはディレクトリ全体（`engineering-workflow/PSTACK-NOTICE.md` を含む）を配置する。
3. 旧Researcher.agent.md・Writer.agent.md・`target: vscode`のLocal専用定義を削除し、`target: github-copilot`の3 Agentだけを認識させる。
4. Orchestratorの直接Workerツール使用拒否、各GitHub書込みのHost承認、Reviewerのターミナル実行を実機確認する。

~~~sh
python scripts/build_agent_profiles.py --check
python scripts/validate_definitions.py
python scripts/run_tests.py
git archive --format=zip --output=dandori-release.zip HEAD
python scripts/validate_release_archive.py dandori-release.zip
~~~

[実機適合性テスト](../tests/conformance.md)。静的CIはCopilot上の動作保証ではありません。Copilotの委譲先ツールが不可視となる暫定不具合に対して、司令塔のWorkerツール列挙＋直接実行ガードを当面維持します。恒久的な認可サーバーやクロスセッションDBは追加しません。
