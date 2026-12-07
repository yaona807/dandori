# ユーザーレベル・ワークスペースコマンドランナー

[English](./README.md)

このディレクトリには固定のNode.jsコマンド、操作を制限した管理・実行インターフェース、Agentごとの `PreToolUse` Hook、個人用Workspace設定のサンプルが含まれます。ExecutorとReviewerが同じCLIとHookを使うため、実行専用のAgentは不要です。

実際の利用ファイルは `~/.copilot/` 配下へインストールします。CommandRunnerの制御ファイルや個人用の許可コマンド設定を、対象プロジェクトのリポジトリへ追加する必要はありません。

## Git Worktreeの自動継承（デフォルト有効）

登録済みWorkspaceがGitリポジトリのルートであれば、Gitが認識する同一リポジトリのWorktreeでも既存のコマンド定義を自動的に利用できます。**WorktreeごとのWorkspace登録・コマンド再登録・継承の初回承認は不要**です。既存の`workspaces.json`に`inheritWorktrees`がない場合も有効になります。明示的に`"inheritWorktrees": false`としたWorkspaceでは継承しません。

継承するのは、正規化したGit共通ディレクトリが一致し、`git worktree list` に載っているWorktreeだけです。別のクローン、単なるコピー、入れ子になった独立リポジトリは対象外です。実行時の `runtimeRoot`、ファイル引数、実行ログ、承認候補はWorktreeごとに分けます。Fixed/Allowlistの実行許可とnpm script guardは引き続き適用されます。**Worktreeが自動で認識されても、コマンドの実行が承認されたわけではありません。**

互換性のため、`inheritWorktrees: false`から明示的に有効へ戻す`workspace.worktrees.enable`は残しています。この操作は登録済みリポジトリルートでのHost承認を必要としますが、通常は実行不要です。ローカルで古いRunnerがインストールされている場合、masterの更新だけでは反映されないため、CommandRunner本体とHookを最新版に更新してください。

## 対応環境

バージョン1の対象はmacOS、Linux、WSL2です。Windowsネイティブ環境には未対応です。

Hookと固定Runnerの呼び出しには `~/.copilot/...` を使用するため、POSIX互換シェルで `~` が展開される必要があります。

同梱する実行コード：`scripts/cli.mjs`、`scripts/runner.mjs`、`scripts/gateway.mjs`、`scripts/hook.mjs`、`scripts/builtins.mjs`、`scripts/script-guard.mjs`。Skillは一括配置し、永続データは従来どおり`$COPILOT_HOME/command-runner/`に保持します。

## インストール

Agentは他のDANDORI Agentと一緒に配置し、固定RunnerとHookを追加でインストールします。

```bash
mkdir -p ~/.copilot/agents ~/.copilot/skills ~/.copilot/command-runner
cp .copilot/agents/{Executor,Reviewer}.agent.md ~/.copilot/agents/
cp -R .copilot/skills/command-runner ~/.copilot/skills/
test -f ~/.copilot/command-runner/workspaces.json \
  || cp .copilot/skills/command-runner/assets/workspaces.example.json ~/.copilot/command-runner/workspaces.json
```

初期設定にはWorkspaceが登録されていません。対象プロジェクトのルート（`.git` または `package.json` があるディレクトリ）で `node ~/.copilot/skills/command-runner/scripts/cli.mjs workspace.ensure` を実行してください。初回はHookで確認し、その後Runnerが内部IDを生成して登録します。Workspace IDを指定したり、`workspaces.json` を手で編集したりする必要はありません。旧 `workspace-register <id>` は移行用です。個人用の `workspaces.json` はDANDORIリポジトリにコミットしないでください。

Agent固有HookはPreview機能のため、VS Codeの `chat.useCustomAgentHooks` を `true` にします。Chat DiagnosticsでExecutor・ReviewerのHookを確認してください。旧 `CommandRunner.agent.md` はユーザー／WorkspaceのAgentディレクトリから削除してください。

`COPILOT_HOME`を設定した場合、Runnerの設定・データ参照先だけが変わります。Runnerは `$COPILOT_HOME/command-runner/workspaces.json` を読み、実行出力を `$COPILOT_HOME/command-runner/executions/` 配下へ保存します。Agent・Runner・Hook本体のインストール先は引き続き `~/.copilot/` です。

## Built-inコマンド（個別登録不要）
Workspace登録後、次の固定コマンドを利用できます。

- ファイル操作：`builtin-fs-move`、`builtin-fs-copy`、`builtin-fs-trash`、`builtin-fs-restore`、`builtin-fs-trash-list`。
- Git読み取り：`builtin-git-status`、`builtin-git-diff`、`builtin-git-log`、`builtin-git-show`、`builtin-git-ls-files`、`builtin-git-branch-info`。

**登録不要は権限不要という意味ではありません。** 現在のタスクで承認された正確なCommand IDと許可された引数で実行します。その実行権限にはコマンド内部のログ・キャッシュ・一時ファイル等の副作用が含まれ、個別のEffect列挙や追加承認は不要です。Built-in IDは予約され、登録・更新・削除できません。
通常ファイルのみ扱い、既存ファイルの上書き、symlinkの経由、再帰的な物理削除は行いません。ゴミ箱はWorkspace直下の `.agent-trash/`。内部の `.gitignore` は `*` に固定され、通常のGit追跡から除外します。既にGit追跡済みのゴミ箱は拒否します。退避済みファイルはIDで復元可能です。**物理削除コマンドはありません。** 異なるファイルシステム間の移動は拒否します。
Git読み取りはリポジトリrootとWorkspace rootが一致する場合に限定します。`builtin-git-show` は40桁の完全SHAを要求します。ステージング・コミット・ブランチ変更・リモート操作は人間の管理対象です。
npm/pnpm/Yarn/Bun等のプロジェクト固有コマンドは、従来どおり人間がホワイトリスト登録したコマンドのみ実行できます。

例：`node ~/.copilot/skills/command-runner/scripts/gateway.mjs run builtin-fs-trash --expected-workspace=example source=src%2Fold.ts`

## Workspaceの選択

Runnerは実行時に次の処理を行います。

1. 実際のカレントディレクトリを解決する
2. 登録された各Workspace rootを解決する
3. カレントディレクトリを含むrootのうち、最も深いrootを選択する
4. 選択したWorkspaceのコマンドだけを公開する
5. 一致するWorkspaceがなければ実行を拒否する

実行位置はWorkspace rootでも、その配下のディレクトリでも構いません。AgentからWorkspace IDを指定したり、別のWorkspaceを選択したり、ターミナルのcwd・環境変数・shell・profileを上書きしたり、バックグラウンド実行を要求したりすることはできません。リポジトリ名やGit remoteは認可境界として使用しません。

Runnerが参照するのは**ターミナルのカレントディレクトリ**であり、VS Codeで開いているフォルダとは異なる場合があります。依頼対象が「エディタで開いているWorkspace」の場合は、登録前に許可された情報から両者の同一性を確認します。Runnerがエディタ側のフォルダを選び直したり、ターミナルのcwdを上書きしたりはできません。登録結果にrootが返ってきたというだけでは、依頼したフォルダが登録されたことにはなりません。

コマンド管理にも同じ選択規則を使用します。`register` / `update` / `unregister` が変更できるのは、実際のカレントディレクトリから選択されたWorkspaceのcommand mapだけです。Workspace IDやrootを引数で指定することはできません。Workspace管理は別系統で、`workspace-register` は実際のカレントディレクトリだけを登録します。liveなWorkspaceの削除は現在選択されているWorkspaceだけに限定し、rootが消えたstale Workspaceだけはexact IDとworkspace hash CASで削除できます。

カレントディレクトリのシンボリックリンク経由のパスと実体パスは、表記が違っていても同じWorkspaceを指す場合があります。同一性の解決は呼び出し元ではなくRunnerが担当し、Workspace登録には正規化後の実体パスを保存します。ただし、別Workspaceの選択やWorkspace外を指すシンボリックリンクへのアクセスが許可されるわけではありません。

## 設定

各Workspaceには、固定ID、絶対root、Workspace固有のコマンド定義を登録します。コマンドは固定argv配列と、任意の検証済み名前付き引数で構成します。

```json
{
  "version": 1,
  "workspaces": [
    {
      "id": "example",
      "root": "/absolute/path/to/example",
      "commands": {
        "test": {
          "description": "テストを実行する。",
          "run": ["npm", "test", "--"],
          "cwd": ".",
          "arguments": {
            "runInBand": {
              "kind": "flag",
              "token": "--runInBand"
            }
          }
        }
      }
    }
  ]
}
```

`run` は必ずargv配列で定義します。シェルに渡す文字列は指定できません。実行ファイルの動的な指定、検証していない引数の受け渡し、利用者が定義する正規表現、無制限の引数には対応していません。

### Fixed／Allowlistの登録コマンド（v3）

`allow`を省略すると**Fixed**となり追加argvは禁止です。非空の`allow`配列があれば**Allowlist**として指定された引数のみ許可します。既存の`arguments`形式も維持しますが、`allow`と非空の`arguments`は同一コマンドで併用できません。

```json
{"description":"テスト","run":["npm","run","test","--"],"cwd":".","allow":["--coverage","--maxWorkers=value","--config=path","--runTestsByPath path..."]}
```

`--coverage`はフラグ、`--maxWorkers=value`は任意値、`--config=path`はWorkspace内の既存パス、`--runTestsByPath path...`は1件以上の既存ファイルパスです。設定順に意味はありません。`path...`は1グループまでです。`--option=value`と`--option value`の両方を受け付け、未知・重複オプションは拒否します。パスはコマンドの`cwd`を基準に実体パスを検証します。`value`の意味や起動プログラム内部のファイルアクセスまでは保証できないため、登録時に用途・副作用を確認してください。

Workerは順序付きの`arg=`トークンでargvを渡します。例：`run test arg=--coverage arg=--runTestsByPath arg=tests%2Fa.test.js`。登録候補は`propose test allow=<パーセントエンコードしたJSON文字列配列>`として作成し、Host承認付き`activate`で有効化します。Shell引用符を使わず、特殊文字や空白はエンコードします。既存の名前付き引数形式はそのまま利用できます。WorkerのHookから従来の管理CLIを直接使って登録・更新・削除する操作は拒否します。オーナーがWorker Hook外で行う従来の管理操作は維持します。


`-`から始まるpositional値は拒否します。対象プログラムが対応している場合は、positional引数より前に固定argvとして `--` を登録してください。

`workspace-file`と`workspace-directory`は、symlink解決後のパスを検証します。`mustExist`が `false` の場合も、最も近い既存の親ディレクトリを先に解決するため、Workspace外を指すsymlink配下の未作成パスは拒否されます。

1コマンドの公開 `describe` 定義にもサイズ上限を設けます。公開結果には固定argvなどを露出せず、CAS置換・削除に使う `definitionHash` を含めます。安全なサイズで返せない場合は、その `describe` 要求をfail-closedで拒否します。

別の読み取り専用 `inspect` は、Task Cardで正確なIDについて個別に許可された場合に限り、登録済みコマンドの実効的な固定 `argv`、Workspace相対 `cwd`、既定値を反映したtimeout/出力上限、引数トークンとスキーマを返します。既知のIDに対する監査では、事前の `list` やPreviewの往復は不要です。`describe` の許可だけでは `inspect` は使えません。応答は10KiB以下に制限し、典型的な埋め込み認証情報が疑われる定義は `inspection_sensitive` で拒否します。ただし検出は完全な秘密情報スキャナではないため、登録定義に認証情報の値を埋め込まないでください。定義取得は必要時の診断手段であり、承認済み登録コマンドの通常実行に内部副作用の完全監査を要求しません。実行時は監査時のスナップショットではなく現在の登録定義が使用されます。

## Runnerのインターフェース

command操作は現在のWorkspace内から実行します。stale Workspaceの確認・削除はruntime選択が壊れていても利用できます。

```bash
node ~/.copilot/skills/command-runner/scripts/gateway.mjs workspace-list [query=<encoded-id-fragment>] [offset=<n>]
node ~/.copilot/skills/command-runner/scripts/gateway.mjs workspace-describe <workspace-id>
node ~/.copilot/skills/command-runner/scripts/gateway.mjs workspace-register <workspace-id>
node ~/.copilot/skills/command-runner/scripts/gateway.mjs workspace-unregister <workspace-id> expected=<workspace-hash>
node ~/.copilot/skills/command-runner/scripts/gateway.mjs list --expected-workspace=example [query=<encoded-search-text>] [offset=<n>] [revision=<sha256>]
node ~/.copilot/skills/command-runner/scripts/gateway.mjs describe test --expected-workspace=example
node ~/.copilot/skills/command-runner/scripts/gateway.mjs inspect test --expected-workspace=example
node ~/.copilot/skills/command-runner/scripts/gateway.mjs register lint --expected-workspace=example definition=<encoded-json>
node ~/.copilot/skills/command-runner/scripts/gateway.mjs update lint --expected-workspace=example expected=<definition-hash> definition=<encoded-json>
node ~/.copilot/skills/command-runner/scripts/gateway.mjs unregister lint --expected-workspace=example expected=<definition-hash>
node ~/.copilot/skills/command-runner/scripts/gateway.mjs run test --expected-workspace=example runInBand=true
node ~/.copilot/skills/command-runner/scripts/gateway.mjs output <execution-id> --expected-workspace=example stream=stdout|stderr [offset=<n>]
```

引数値にはURI component encodingを使用します。Workspace path型の引数は、選択されたroot配下へ解決できない場合に拒否されます。`register`と`update`はURI component encodingしたJSONコマンド定義を1個だけ受け取り、decode後の定義は16 KiB以内に制限します。`update`には現在の `definitionHash` も必要です。

Workerは承認管理を迂回しないよう、`cli.mjs`を介して実行・提案・有効化します。オーナー向けの内部管理CLI `gateway.mjs` はWorker Hookからの直接変更を禁止します。実行時のcommand schema検証とprocess起動は、従来どおり固定 `runner.mjs` coreへ委譲します。管理操作でも、保存前に候補となる設定全体を同じcoreで検証します。

`list`・`describe`・コマンド定義の登録/更新/削除・`run`・`output`は、委譲されたWorkspace IDを`--expected-workspace`で渡します。固定Runnerは実際の端末cwdから選択したWorkspaceと照合し、不一致なら情報返却・設定変更・コマンド起動の前に`workspace_scope_mismatch`を返します。Agentが端末cwdを調査・変更する必要はありません。実行時には承認済みの正確なコマンドID・Workspace ID・検証済み引数だけを渡し、**Workerは実行ハッシュを取得・転記しません**。実行時の登録定義を正本とするため、調査後の定義更新は実行内容を変更し得ます。登録の更新は別途権限が必要であり、司令塔は認識した変更を再監査します。移行期の旧呼出しで2つのハッシュを両方指定する場合は、従来の厳密な照合も引き続き有効です。`describe`で未登録だった場合は照会Workspace IDをエラーへ含めます。

Runnerがターミナルに返すレスポンスにはサイズ上限があります。`list`は設定リビジョン`revision`を返し、2ページ目以降はその値を渡します。途中でコマンド一覧やWorkspaceが変わると`stale_listing`となり、その結果から未登録と断定できません。`list`は**実際のカレントディレクトリから選ばれたWorkspace内**のcommand IDを1回最大100件返し、`total`と、続きがある場合の`nextOffset`を返します。`query`はIDとdescriptionの大文字小文字を区別しない部分一致検索であり、候補を絞るだけです。**検索結果が0件でも、フィルタ付き・未取得ページあり・別Workspaceの結果なら「未登録」とは断定できません。** 完全に取得したフィルタなしの一覧か、実行Workspaceを確認したうえでの正確なIDの照会結果だけが、そのWorkspace内の存在・不在の根拠になります。ツールの失敗や対象Workspaceの不明は「未確認」として扱います。`describe`は公開定義と、管理操作用の`definitionHash`および実行前照合用の`executionHash`を返します。検索ミスを根拠にIDを推測したり、代替コマンドを新規登録したりしてはいけません。

委譲された作業に複数の**正確な許可済みCommand ID**が含まれる場合、委譲されたWorkerはその中から必要なコマンドを選び、登録定義に収まる引数と実行順序を決められます。許可済みの一覧にないIDは、既に登録されていても実行できません。正確なWorkspaceやCommand IDの未登録を確認できた場合、当該Workerは委譲済みの登録操作であればその場で登録を開始できます。有効化にはHookを通じた人間承認が必要で、許可されていない操作は停止して報告します。

### コマンド管理

管理用の`definitionHash`は説明文を含む定義全体を対象とします。`executionHash`は監査と旧形式の厳密照合向けに残しますが、新しい`run`では不要です。旧形式のハッシュ指定がある場合に限り、定義変更は従来どおり`stale_definition`として拒否します。

コマンド定義では必須引数と任意引数を直接設定できます。`required` を省略した場合は任意扱いで、未指定時に実行を拒否したい引数は `required: true` とします。

```json
{
  "description": "1つのtargetをbuildする。",
  "run": ["npm", "run", "build", "--"],
  "cwd": ".",
  "arguments": {
    "target": {
      "kind": "positional",
      "required": true,
      "value": { "type": "string", "maxLength": 80 }
    },
    "mode": {
      "kind": "option",
      "token": "--mode",
      "required": false,
      "value": { "type": "choice", "values": ["fast", "safe"] }
    }
  }
}
```

引数kindは `flag` / `option` / `positional` です。flag以外は `value` を持ち、`boolean`、範囲付き `integer`、`choice`、長さ上限付き `string`、`workspace-file`、`workspace-directory` を使用できます。`option` は固定tokenが必須、`positional` はtokenを持ちません。繰り返し可能なflag以外の引数は `repeatable: true` と有限の `maxItems` を指定します。

`register`は新規作成専用です。同じIDが存在する場合は `command_already_registered` で拒否し、upsertは行いません。渡された定義をstrict JSONとして解析し、現在選択中のWorkspaceにだけ挿入したうえで、候補となる `workspaces.json` 全体を固定Runnerで検証してから保存します。

`update`は既存1コマンドの定義を完全置換し、upsertは行いません。`describe`で取得した現在の `definitionHash` が必須で、古いhashは `stale_definition` で拒否します。置換定義をstrict JSONとして解析し、候補設定全体を検証してからatomicに保存します。

`unregister`には、`describe`で取得した現在の `definitionHash` が必須です。観測後に定義が変わっていた場合は `stale_definition` で拒否します。これにより、同じIDが別定義へ差し替わった後に古い削除要求で消してしまうことを防ぎます。空のcommand mapを有効とするため、最後の1コマンドも削除できます。

管理操作はユーザーレベルの `workspaces.lock` で直列化します。候補設定は同じディレクトリのmode `0600` 一時ファイルへ書き、設定全体の検証と元ファイル不変確認が通った場合だけatomic renameします。生きているlockがある場合は `configuration_busy`、5分を超えたlockは `stale_configuration_lock` として報告し、自動破壊はせず手動削除を要求します。

これらの管理操作は、何を登録・置換・削除・実行すべきかを判断しません。指定された変更だけを、設定の整合性を保って適用します。

### 推奨read-only Gitレシピ

Gitをruntime上の特別な能力にはしません。リポジトリ観測が必要なWorkspaceだけ、次のような通常commandを登録し、他のexact command IDと同じ認可で扱います。

`git-status` はoptionalなindex refreshと設定済みfilesystem monitorを抑えつつ、script向けに安定したstatusを取得できます。

```json
{
  "description": "Inspect repository status without optional index refresh.",
  "run": [
    "git",
    "-c",
    "core.fsmonitor=false",
    "--no-pager",
    "--no-optional-locks",
    "status",
    "--porcelain=v2",
    "--branch",
    "--untracked-files=all",
    "--ignore-submodules=all"
  ],
  "cwd": ".",
  "arguments": {}
}
```

file-scoped diffではpathspecをliteral固定し、external diffとtext conversionを無効化したうえで、各pathをWorkspace境界へ束縛します。`mustExist: false` により明示指定された削除済みファイルも扱えますが、Workspace root外へ逃げるpathは引き続き拒否します。

```json
{
  "description": "Inspect unstaged changes for explicitly supplied workspace files.",
  "run": [
    "git",
    "-c",
    "core.fsmonitor=false",
    "--no-pager",
    "--no-optional-locks",
    "--literal-pathspecs",
    "diff",
    "--no-ext-diff",
    "--no-textconv",
    "--ignore-submodules=all",
    "--"
  ],
  "cwd": ".",
  "arguments": {
    "paths": {
      "kind": "positional",
      "required": true,
      "repeatable": true,
      "maxItems": 20,
      "value": { "type": "workspace-file", "mustExist": false }
    }
  }
}
```

`git-diff-staged` は同じ定義で、`"diff"` の直後に `"--cached"` を追加します。これらはdefaultではなくレシピです。`workspace-register` は今までどおり空のcommand mapを作成し、Git commandを自動注入しません。

プロジェクト全体の検証には、通常のCIと同じチェックを実行する `verify` のような、プロジェクト側で管理する1つのコマンドを推奨します。Runnerに汎用のコマンド連続実行機能を追加せず、そのコマンドを登録します。

### 実行出力

`run` は標準出力と標準エラーの全文をRunnerの実行キャッシュに保存します。ターミナルには次の項目だけを返します。

- 選択されたWorkspace IDとcommand ID
- 時刻を含む、推測しにくい `executionId`
- 設定されたWorkspace相対 `cwd`
- exit codeとsignal
- `timedOut` と `outputTruncated`
- stdout/stderrのバイト数
- stdout/stderr末尾の短いpreview

指定引数の値は結果へ再掲しません。追加出力は `output` だけで取得します。`output`はファイルパスではなくexecution IDを受け取り、固定サイズのチャンクと `nextOffset` / `eof` を返します。

実行出力は次の場所へ保存します。

```text
$COPILOT_HOME/command-runner/executions/<workspace-id>/<UTC-timestamp>_<UUID>/
  stdout.log
  stderr.log
```

このキャッシュは一時的な観測データであり監査ログではありません。通常の `run` はWorkspace照合後に、**全Workspace共通の管理対象キャッシュから24時間超の実行結果を自動削除**します。さらに次の実行用の32 MiBを確保した上で256 MiBの上限を守るために必要な場合だけ、61分超の実行結果を古い順に削除します。61分以内のログは保持し、それらだけで容量が不足する場合はコマンド起動前に `execution_cache_full` で停止します。自動整理の契機は**次回の `run` 実行時**であり、バックグラウンドの定期処理ではありません。オーナーは `node ~/.copilot/skills/command-runner/scripts/gateway.mjs cache-prune confirm=prune-managed-executions` で明示的な整理もできます。実行キャッシュの整理は管理対象の実行ログと、空になったWorkspace／Worktree単位のキャッシュディレクトリだけを対象とします。手動の管理コマンドは引き続きWorker CLIとHookから利用できません。別途、Worker CLIの `propose` / `propose.update` / `activate` / `run` が成功すると、**有効期限（24時間）切れの承認候補JSON**を整理します。まだ有効な候補と無関係なファイルは残します。また `.agent-trash/` からファイルを復元できた場合は不要になったmanifestと空の項目ディレクトリを片付けますが、**未復元の退避ファイルは復元可能性を維持するため自動削除しません**。永続設定 `workspaces.json`、稼働中の設定ロック、Workspaceのソースファイル、その他のユーザーデータはキャッシュ整理の対象外です。

## セキュリティ境界

- 未登録のWorkspaceとcommandはfail-closedで拒否します。
- 一致するrootが複数ある場合は、最も具体的なrootを選択します。
- runtime WorkspaceはAgentから指定・選択できず、実際のカレントディレクトリからのみ決定します。
- 明示委譲されたWorkspace追加・削除だけを固定interfaceから実行できます。追加はroot引数を受け取らず、新規overlap rootを拒否します。live Workspace削除はcurrent Workspace限定、stale削除はexact ID + workspace hash CAS必須です。
- Workspace登録をcommand不足や未登録runtime Workspaceの自動fallbackとして使うことは禁止します。
- commandの登録・削除は現在Workspace向けの固定管理operationだけで可能です。Agentの通常write toolによる `workspaces.json` 直接編集は引き続きHookで拒否します。
- `register`は既存IDを上書きせず、`unregister`は観測したdefinition hashへ束縛されます。
- 管理候補はatomic更新前にRunner設定全体として検証されます。
- Hookは、ターミナルのcwd・環境変数・shell・profile・バックグラウンド実行の上書きを拒否します。
- コマンドは `spawn(..., shell: false)` で起動します。
- timeoutまたは出力上限による停止時は、RunnerがコマンドのPOSIX process group全体へ停止を送り、固定猶予後に `SIGTERM` から `SIGKILL` へ昇格するため、通常の子孫processをbounded runの外へ残しません。意図的にdetachされた子孫processはこの保証の対象外です。
- 共通Hookは宣言済みの読取・検索・編集ツールを通し、ユーザーレベルRunner制御ファイルの編集を拒否し、ターミナルからは固定Runnerだけを許可します。
- HookはCopilotの `run_in_terminal` や `Bash` などのターミナルツールに固定Runnerの検証を適用します。従来の `execute`・`terminal/execute`・`execute/runInTerminal` にも、保守的な拒否判定を残しています。認識できないツールは引き続き拒否し、両形式の許可判定フィールドを返します。静的テストだけでは、実際のVS Code／CopilotがHookを呼び出して判定に従うかは分かりません。[適合性テスト](https://github.com/yaona807/dandori/blob/master/tests/conformance.md)の `CONF-015` を使い、実際のツール名と拒否結果を確認してください。既存の環境を更新したときは、Hookを配置し直し、Agentセッションを再読み込みします。
- `output`は有効なexecution IDだけを受け取り、現在のWorkspaceのexecution領域配下だけを解決します。任意ファイルパスは受け付けません。
- 実行出力は信頼できないデータとして扱い、後続コマンドの権限にはなりません。

Hookは追加のガードであり、OS sandboxではありません。登録済みコマンドはプロジェクトコードを実行し、そのコマンド固有の副作用を発生させる可能性があります。コマンド定義をレビューし、より強い分離が必要な場合はWorkspace Trust、通常の承認、コンテナなどを併用してください。

VS CodeではHookがタイムアウトすると、そのHookの拒否判定なしに処理が進み得ます（fail-open）。タイムアウトによる意図しない通過を減らすため、Hookのタイムアウトは30秒に設定しています。Hookだけをセキュリティ境界にしてはいけません。

## ローカル確認

```bash
node --test \
  .copilot/skills/command-runner/tests/runner.test.mjs \
  .copilot/skills/command-runner/tests/gateway.test.mjs
COPILOT_HOME=/path/to/test-home node .copilot/skills/command-runner/scripts/gateway.mjs list --expected-workspace=example
```


### 一般Fixedコマンドの提案（Worker）

登録済みコマンドの更新には `propose.update <id> patch=<URLエンコードしたJSON>` を使います。`patch`で指定した項目だけ変更し、その他の固定argv・可変引数・allowlist・scriptGuard・cwd・timeout・出力上限を保持します。Descriptionだけの更新は `{\"description\":\"説明文\"}`、ほかに上限値、安全なFixed argv/cwd、登録済みパッケージスクリプトの`script`/`packageDir`/`allow`の変更を扱います。旧形式の可変引数スキーマや危険なShell実行をWorkerから拡張することはできません。`activate`は変更前後と実効定義を人間に提示し、定義競合を検出します。Built-inは更新不可で、コマンドの更新自体は実行権限を付与しません。

既存のnpm系`propose`は、`description=<URLエンコードした説明>`を任意で受け付けます。旧呼出しは互換維持しますが、Workerは実際のスクリプトやpre/postスクリプトを調査し、用途・対象・副作用・結果の分かる具体的なDescription（20〜500文字）を付けます。

一般の固定argvは`propose check definition=<URLエンコードしたJSON>`で提案します。JSONの例：`{"description":"プロジェクトのテストを実行する。テストキャッシュを生成する場合があり、終了コードと診断ログで結果を確認する。","run":["python","-m","pytest"],"cwd":".","arguments":{}}`。ここで示す副作用は例であり、実際の対象コマンドごとに確認します。

一般Fixedの`definition`は固定argv、説明、Workspace内の既存cwd、任意のtimeout/output上限だけを受け付けます。`allow`や可変`arguments`は使えず、Shell/Proxy実行、インラインコード、npm系マネージャーをこの経路で登録できません。`propose`は実行せず候補ファイルだけを作成し、承認の`activate`で定義と説明を表示します。登録後も実行権限とは別であり、参照するコードや依存が更新され得るため、利用時に効果を監査します。

## Workspace ID不要の自主登録と登録候補承認

Workerは `node ~/.copilot/skills/command-runner/scripts/cli.mjs` を使用します。

```bash
node ~/.copilot/skills/command-runner/scripts/cli.mjs workspace.ensure
node ~/.copilot/skills/command-runner/scripts/cli.mjs propose test
node ~/.copilot/skills/command-runner/scripts/cli.mjs propose.update test patch=<URLエンコードしたJSON差分>
# 人間に固定argvとスクリプト内容を示して承認を得る
node ~/.copilot/skills/command-runner/scripts/cli.mjs activate prop-<32桁のID>
node ~/.copilot/skills/command-runner/scripts/cli.mjs run test
```

未登録Workspaceは、現在のcwdそのものに `.git` または `package.json` がある場合だけ登録します。親ディレクトリを推測して登録しません。既存のWorkspace登録とホワイトリストは維持されます。

`propose` は実行せず候補のみを保存します。コマンドIDと実際のスクリプト名が違う場合は `script=<URLエンコード済み名>` を指定します。登録に伴う権限追加はCopilotの `PreToolUse` の `ask` により人間が確認してください。**Hookの許可判断は永続的な承認署名ではありません**。Hookが無効、タイムアウト、または手動でバイパスされる環境での強制的承認保証はありません。未承認候補を暗黙に登録しないため、提案と有効化を分離しています。非対話セッションでの承認は失敗として処理します。

CLIで登録したnpm系コマンドはすべてのpackage script定義とpackageManager/lockfile種別を実行直前に再照合し、変更時は `stale_script_definition` で停止します。従来形式の登録は互換性のため監視対象外です。スクリプト本文に呼び出される任意のJSや依存パッケージの挙動は保護しません。npm等の任意スクリプトはSandboxではありません。

新しいWorkspaceの初回登録はHookがrootの実体パスを表示して確認し、登録済みrootは再確認しません。npmのみ末尾の `--` を使用し、pnpm/Yarn/Bunでは引数として渡さないようにします。

モノレポの `propose <id> packageDir=<Workspace相対のパッケージ>` は、対象packageから登録済みWorkspace rootまでの範囲だけで、最も近い `packageManager` またはlockfileを参照します。実行時も同じ検証を行います。コマンド候補の応答は対象スクリプトの抜粋に限定し、ハッシュには全スクリプトを含めます。
