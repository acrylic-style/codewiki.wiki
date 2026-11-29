# CodeWiki

CodeWiki は、現行ソースとコミット履歴をもとに Codex SDK でドキュメントを作成・更新する GitHub Action です。

## 利用方法

Wiki に公開する場合は、対象リポジトリで Wikis を有効にし、GitHub の Wiki タブから最初のページを作成してください。対象リポジトリの Actions Secrets に `OPENAI_API_KEY` を登録してください。以下を `.github/workflows/codewiki.yml` に配置し、`OWNER/codewiki@REF` を CodeWiki のリポジトリと、`dist/index.js` を含むコミット SHA またはタグに置き換えます。このリポジトリ内からは `uses: ./` で実行できます。

```yaml
name: CodeWiki
on:
  push:
  workflow_dispatch:

permissions:
  contents: write

concurrency:
  group: codewiki-${{ github.ref }}
  cancel-in-progress: false

jobs:
  update-docs:
    if: github.ref == format('refs/heads/{0}', github.event.repository.default_branch) && github.event.deleted != true
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          persist-credentials: false
      - uses: OWNER/codewiki@REF
        with:
          api_key: ${{ secrets.OPENAI_API_KEY }}
          github_token: ${{ github.token }}
          publish_target: wiki
          model: ${{ vars.CODEWIKI_MODEL }}
          instructions: |
            Keep the documentation accurate and concise.
          # instructions_file: .github/codewiki-instructions.md
```

| 入力 | 用途 |
| --- | --- |
| `api_key` | Codex SDK に渡す OpenAI API キー。 |
| `github_token` | ドキュメントのコミットを push するトークン。 |
| `publish_target` | `wiki` は同じリポジトリの GitHub Wiki、`repository` はワークフローの実行ブランチ。省略時は `repository`。 |
| `output_dir` | `repository` 用の出力先。既定値は `docs`。`wiki` では Wiki リポジトリのルートに公開します。 |
| `instructions` | YAML に直接書く複数行の指示。 |
| `instructions_file` | 指示を書いた Markdown ファイルのリポジトリ相対パス。両方を指定するとインライン、ファイルの順で渡します。 |
| `model` | 使用する Codex モデルの ID。直接指定するか、上記例のようにリポジトリ変数から渡せます。省略または空欄の場合は Codex の既定のモデル選択に従います。 |

## 更新と公開

- `wiki` は同じリポジトリの Wiki を一時ディレクトリに取得して既存ページを更新します。ページは Wiki のルートに置き、トップページには `Home.md` を使います。変更がある場合だけ Wiki のデフォルトブランチにコミットを push します。
- `repository` は `output_dir` 内のドキュメントを更新し、変更がある場合だけワークフローを実行したブランチにコミットを push します。ブランチのルールでトークンによる直接 push が許可されている必要があります。
- 追跡済みドキュメントがなければ、現行ソースから初期ドキュメントを生成します。push 前のコミットを取得できる場合は差分と対象範囲のログを参照します。手動実行などで開始コミットを取得できない場合は、現行ソースと直近のログを参照します。
- Action は実行対象のコミットをチェックアウトしたクリーンな作業ツリーを必要とします。Wiki 内に通常ファイル以外の追跡項目がある場合や、生成後にソースの作業ツリーに変更がある場合は、Wiki への公開を中止します。

このリポジトリのワークフローは、デフォルトブランチへの push または同ブランチでの手動実行時に `publish_target: wiki` で公開します。
