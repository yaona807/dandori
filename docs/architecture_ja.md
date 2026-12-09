[README](../README_ja.md) | [English](./architecture.md)

# DANDORIの仕組みと運用

DANDORIではGitHub CopilotのCustom Agentsが承認された範囲内で作業し、必要に応じて別のエージェントが結果を検証します。VS Code上のCopilotセッションで使えますが、旧Localハーネス（`target: vscode`）には対応していません。

人間が最初に目的と権限を承認し、Executorがその範囲内の作業を完了させます。必須の場合や、Orchestratorが必要と判断した場合は、Reviewerが独立して検証します。

## Agent構成

| Agent | 担当 |
| --- | --- |
| Orchestrator | TFR/TFCで人間に承認を求め、承認内容（Contract）を管理する。作業の委譲、競合の調整、監査、完了判定を担う |
| Executor | 調査、設計、コード変更、登録済みチェック、自分の変更の修正、承認済みのUI・GitHub操作を担う |
| Reviewer | 設計とコードを独立してレビューする。必要に応じて、ソースを変更しない登録済みテストを実行する。編集やリモートへの書き込みはしない |

Orchestratorは密接に関連する調査・修正・テストを1つのExecutorにまとめて委譲し、変更の性質に応じて作業量を調整します。Executorが返した証拠をもとに独立レビューが必要かを判断します。リスクが低く、必要な確認が済んだ変更はReviewerを起動せずに完了できますが、必須のレビューや検証は省略しません。

独立して進められる有益な作業は、原則として並列に委譲します。委譲の際はHostの処理容量、依存関係、承認範囲、共有上限、操作の競合を考慮します。書き込みが競合する場合や、競合するか分からない場合は順番に進めます。

## 開発原則

コードはチームの共有資産です。優先するのはAIの作業速度ではなく、チーム全体がコードを理解し、レビュー・変更・運用する負担を減らすことです。既存の合意と人間の作業を尊重し、変更は意味のある単位にまとめます。通常の疑問は自分で解決し、重要な判断が残る場合だけ相談します。

後で必要になる判断の理由は必要に応じて既存の正式な記録に残します。レビューでは個人の好みや完璧さより、実質的な改善に注目します。これらの原則で権限を広げたり、必須の検証を緩めたり、レビューや文書作成の義務を増やしたりはしません。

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

最初のTask Flow Review（TFR）で、Orchestratorは目的（Goal）、完了条件、許可を求める操作（Capability）、対象リソースの範囲、累積する影響（Effect）、対象外の項目、検証方法を提示します。人間が提示された承認トークンをそのまま返して明示的に承認します。添付ファイルはデータとして扱い、追加の権限にはなりません。

権限を広げるときだけ、OrchestratorはTask Flow Change（TFC）で追加する操作・影響・範囲の承認を求めます。認可は追記型のAuthorization Patchを順に適用した結果で判断します。委譲した作業と返された結果は、承認内容のリビジョン（Contract Revision）にひも付けます。

Orchestratorは目的、対象範囲、承認済み操作のうち委譲するもの、関連する証拠、成果物をExecutorに伝えます。既存のTask Cardのcontextにユーザーの依頼・訂正の原文、質問と回答の文脈、現在の合意・適用する好みを保持します。関連作業で設計判断の文脈を共有し、Reviewerには実装者の結論でなくユーザーの意図と実際の成果物を渡します。重大な矛盾はWorkerから報告し、文脈を追加権限とはみなしません。Orchestratorは今回の作業に起因する変更を元の依頼・現行Contract・好みと照合し、無関係な改善は行いません。個別ファイルや操作IDを最初から列挙する必要はありません。範囲内で新たな関連ファイルを見つけても、追加のTask CardやTFCは不要です。Workerの報告で権限が増えることはありません。

承認済みの登録コマンドを1回実行する操作には、ログや一時ファイルなどコマンド内部の副作用が含まれます。内部の副作用を個別に再承認する必要はありません。一方、別途始める作業、リモートへの書き込み、破壊的な操作まで許可されるわけではありません。

## 検証と安全境界

既存のCommandRunner、Host承認、Hookを使います。承認内容はエージェントの作業範囲を定めますが、すべての編集ツールにその範囲を強制するサンドボックスではありません。GitHubに書き込むには、人間が明示的に許可した範囲内で、操作ごとにHostの承認も必要です。ブラウザでは、人間が共有したタブだけを操作します。

Reviewerは必要に応じて、CommandRunnerで登録済みの読み取り専用コマンドや、ソースや比較基準を意図的に変えないテストを実行できます。テスト用の一時出力は承認済みの範囲内に限ります。ソースを変更するテストやフォーマッタはExecutorが担当します。重要な変更を独立レビューする場合も、すでに成功した自己チェックをすべてやり直す必要はありません。

重複調査、同一状態での無益な再実行を避け、結果不明の外部副作用は実際の状態を確認してから判断します。

## Copilot Memoryによる振り返り

Orchestratorの`skills`に軽量な`task-reflection`を登録します。好みが判断に影響する作業では新しいTFRを作成する前に既存の文脈を確認し、不足する関連する好みを取得してWorkerに共有します。技術的な教訓は必要な場合に限り参照し、作業中に再利用可能な教訓が検証できた場合、その時点で件数上限を設けず、重複しない有用な教訓を保存できます。最終監査や全履歴の読み取りを必須とはしません。明示された継続的な好みは技術的検証なしに記録できますが、今回限りの要求を永続的な好みとみなしません。ユーザーの継続的な許可により、DANDORIのHookは`store_memory`・`vote_memory`の完全一致ツールだけを都度承認なしで許可します（上位Host・組織ポリシーには従います）。メモリ操作は新しいTFR/TFCを必要とせず、他の外部書き込みや作業権限を拡大しません。新たなStop Hook、ワーカー、セッション間履歴DBは追加しません。Memoryはコード・テスト・恒久的なルールの正本ではありません。

ExecutorとReviewerも必要な場合に限り`read_memories`で過去の教訓を参照できます。保存・評価はできず、検証済みの学習候補（`memory_suggestions`）と根拠付きの訂正提案（`memory_feedback`）を通常の結果報告に任意で含めます。Orchestratorが品質と重複を確認して保存・評価します。Reviewerの指摘だけでは確定した教訓とみなしません。技術的な教訓の利用は任意で、既に共有された好みの再検索は不要です。Task Cardの必須項目や新しいエージェント・保存基盤は追加しません。Worker Hookは正確な`read_memories`だけを許可し、保存・評価ツールは拒否します。

Agentの正本は`.copilot/agents`で、配布先の`packages/copilot/agents`は**同一のCopilot形式をそのままコピー**します。旧Local形式からの変換は廃止しました。

## インストール・検証

1. [CommandRunner](../.copilot/skills/command-runner/references/README_ja.md)をユーザーレベルにインストールしAgent-scoped Hooksを有効化。
2. `packages/copilot/agents` と `packages/copilot/skills` の生成成果物をCopilotの探索場所へコピー。Skillはディレクトリ全体（`engineering-workflow/PSTACK-NOTICE.md` を含む）を配置する。
3. 旧Researcher.agent.md・Writer.agent.md・`target: vscode`のLocal専用定義を削除し、`target: github-copilot`の3 Agentだけを認識させる。
4. 実際のCopilotで、OrchestratorによるWorkerツールの直接実行が拒否されること、GitHubへの書き込みごとにHostの承認を求めること、Reviewerが許可されたコマンドを実行できることを確認する。

~~~sh
python scripts/build_agent_profiles.py --check
python scripts/validate_definitions.py
python scripts/run_tests.py
git archive --format=zip --output=dandori-release.zip HEAD
python scripts/validate_release_archive.py dandori-release.zip
~~~

[実機適合性テスト](../tests/conformance.md)を参照してください。静的CIだけではCopilot上の動作を保証できません。Copilotで委譲先のツールが見えなくなる問題への暫定対応として、Orchestratorの定義にはWorkerツールを列挙し、Hookで直接実行を拒否します。恒久的な認可サーバーや、セッションをまたいで状態を保存するデータベースは追加しません。過去の設計判断はこの `docs/` ディレクトリにあります。
