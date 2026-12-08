# Claude

- [Claude](#claude)
  - [claude code](#claude-code)
    - [CLAUDE.md](#claudemd)
    - [コマンド](#コマンド)
      - [スラッシュコマンド](#スラッシュコマンド)
      - [その他コマンド](#その他コマンド)
  - [MCPサーバー](#mcpサーバー)

## claude code

### [CLAUDE.md](https://code.claude.com/docs/ja/memory)

- claude code実行時に守って欲しいルールなどを記載
  - 例 ある言語のベストプラクティスを遵守など
- ディレクトリ毎に設置でき、親ディレクトリのCLAUDE.mdも読み込まれる
- 要件定義などをCLAUDE.mdに記載しておくのも1つの手段
- リポジトリルートディレクトリに置けば、リポジトリのルールになる
- `~/.claude/CLAUDE.md`に置くファイルは全プロジェクトに反映される。「半角かっこを使う」など個人の好みを反映させるのに向いている

**トークン節約のコツ**

- CLAUDE.mdは毎回セッションごとに読み込まれるため、大量に記述すべきではない
- 特定の領域などに関することで毎回ルール適用する必要がなければdocs配下などに置き、インポート構文`(@docs/README.md)`を利用して別ファイル化したドキュメントを読み込ませるようにする

### コマンド

```sh
claude -r(resume)               # 履歴を遡ることができる
claude --continue               # 前回途中から再開できる
claude --bg                     # バックグラウンドで実行
claude --mcp-config=.mcp.json   # mcpサーバーと連携する
```

#### [スラッシュコマンド](https://code.claude.com/docs/ja/slash-commands)

セッション中にClaudeの動作を制御するコマンド

- `/init` CLAUDE.mdを生成する
- `/memory` CLAUDE.mdファイルを編集するためのショートカット
- `/btw` 進行中の作業を中断せずにサッと横から質問できるサイドチャットを使用 ※by the wayの略  
  サイドチャットはディスクに保存されないため、Escで閉じたりアプリを再起動すると失われる(何度でも起動できるが見返せない)
- `/usage` 使用状況を確認する(利用量と制限など)
- `/rewind` セッション内でClaudeが変更したものを正確に表示し、選択的に元に戻す
- `/hooks` hooksを生成する
  - AIがツール(ファイルの編集など)を実行する前後や、一連の作業が完了したタイミングで、特定の処理を自動的に発火(実行)させる機能のこと
  - pre-tool-use: AIがツールを使用する直前に処理を実行
  - post-tool-use: AIがツールを使用した直後に処理を実行
- `/mcp` mcpへ接続する
- `/const` 現在のセッションのトークン使用量確認
- `/compact` 会話の要約をして、会話のコンテキストを圧縮する `/compact XXの件を要約して`と指示だしも可能
- `/context` Claudeが一度に「見える」テキストの最大量を確認
- `/model` モデル(opus,sonnetなど)を切り替える
- `/effort` 思考量を調整
- `/agents` 専用のAIを起動する(サブエージェント機能)
   - コードレビュー専用のエージェントを作って独立したコンテキストで実行される
   - セキュリティチェック専用のエージェントなども作成可能
- `commands` 自作コマンドを定義する
  - .claude/commands/ディレクトリにmdファイルを配置して定義可能
- `/loop` 繰り返し処理を依頼
- `/terminal-setup` Shift+Enterで改行可能にする
- `/output-style` 出力内容の応答スタイルを切り替える。 `/output-style Explanatory`で説明的応答になる。他、ConciseやProactiveなど選択肢あり

#### その他コマンド

- `Ctl + J` 改行 `\`でも可能。`/terminal-setup`実行時にはShift+Enterで可能

## MCPサーバー

slackやgithubなどAIと通して指示ができるサーバーのこと

- `.mcp.json`をプロジェクトルートディレクトリに配置することで、MCPサーバーとして認識される
  - mcpサーバーとして起動したい内容は各サービスで紹介されていることが多い
  - MCPify: MCPサービスを自作するサービス。なければ自作を検討
- `https://mcp.so/`で流行のMCPサーバーを検索可能

## Tips

- セッション内で会話の途中でも追加の質問、依頼は可能
  - 返答前に追加質問・依頼をした場合に返答はまとめて返ってくる場合もあれば分けて返ってくる場合もある(claude判断)

## 参考サイト

[AWSでのClaudeCode入門](https://catalog.workshops.aws/claudecode101/ja-JP)
