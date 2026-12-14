# github

- [github](#github)
  - [使い方](#使い方)
    - [アクセストークン発行](#アクセストークン発行)
    - [ブランチ設定](#ブランチ設定)
          - [デフォルトブランチ](#デフォルトブランチ)
          - [ブランチルール設定](#ブランチルール設定)
  - [GitHub Copilot](#github-copilot)
    - [チャット](#チャット)
      - [注意点](#注意点)
  - [PullRequest-Template](#pullrequest-template)
  - [CODEOWNERS](#codeowners)

## 使い方

### アクセストークン発行

- Personal access tokens

  - GitHub のリモートリポジトリに HTTP 接続する際に、ユーザ名と合わせて必要となる情報

- [トークンの作成手順](https://docs.github.com/ja/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic)
  1. github の setting
  2. Developer Settings(一番左下)
  3. Personal access tokens(classic)
  4. 既存のトークンから「Regenerate」で更新可能(だが新規で作った方がいい場合もある)
  5. 「repo」を選択
  6. その後、terraform init などで表示される password 欄に github ユーザー名を入力

```sh
# Personal access tokens発行後に下記のようにして使用する
$ git clone https://github.com/USERNAME/REPO.git
Username: YOUR_USERNAME
Password: YOUR_PERSONAL_ACCESS_TOKEN
```

- ブランチやコミット同士の比較
  - `https://github.com/リポジトリ/compare/stg...dev`のように`compare/ブランチ比較元...ブランチ比較先`のように打つ

### ブランチ設定

###### デフォルトブランチ

- Settings -> General -> Default branch を編集して設定

###### ブランチルール設定

- 新規作成
  - Settings -> Branches -> Add branch ruleset を押下して設定
- 更新
  - Settings -> Rules -> Rulesets を押下し、対象のルールセットを編集して設定

おすすめのルールセット

- Restrict deletions(対象ブランチ削除不可)
- Require a pull request before merging(PR 経由でしかマージできず、直接プッシュやコミット禁止)
- Block force pushes(フォースプッシュ禁止)

## GitHub Copilot

- [code suggestions](https://docs.github.com/en/copilot/using-github-copilot/getting-code-suggestions-in-your-ide-with-github-copilot#prerequisites-2)

### チャット

- [IDE で GitHub Copilot に質問する](https://docs.github.com/ja/copilot/using-github-copilot/asking-github-copilot-questions-in-your-ide)

- `Control`+`Command`+`i`
  - チャット ビューを開く
- `#editor`
  - 現在のファイルを参照する ※公式推奨の方法
- スラッシュ系
  - `/explain`
    - 対象を説明する
  - `/fix`
    - 選んだコードの問題の修正プログラムを提案します
  - `clear`
    - 会話を終了する
- `@workspace`
  - ワークスペース内のコードに関する内容。プロジェクトの構造、コードのさまざまな部分の相互作用、またはプロジェクト内の設計パターンを考慮する場合など
- `@vscode`
  - Visual Studio Code コマンドと機能に関する内容。 Visual Studio Code に関するヘルプが必要な場合など
- `@terminal`: %} Visual Studio Code ターミナル シェルとその内容に関する内容。ターミナルコマンドの作成またはデバッグに関するヘルプが必要な場合など

#### 注意点

- ファイルを開きすぎると、Copilot が正確なコードを提案するのに必要な情報を見失う可能性があるため、開いているファイルを最小限に抑えること

## PullRequest-Template

- `.github/`配下に以下のようなmd形式でファイル配置することでテンプレート作成可能

```pull_request_template.md
## 対象チケット
<!-- 例: URL内のXXXを実際のチケットキーに置き換えてください) -->
[対象チケット](XX)

## 概要
<!-- このPRで何を実現するか簡潔に記述 -->

- 

## 変更内容

<!-- 変更の詳細を箇条書きで記述 -->

- 

## 変更対象

<!-- 該当するものにチェック -->

- [ ] backend
- [ ] frontend
- [ ] infrastructure
- [ ] その他

## 動作確認

<!-- 確認した手順・結果を記述 -->

- [ ] ローカルで動作確認済み
- [ ] dev環境で動作確認済み

## レビュー観点

<!-- レビュアーに特に確認してほしい点があれば記述 -->

## 備考

<!-- 補足事項があれば記述 -->
```

### PRでの文字拡大

- h1,h2以外の見出し以外の方法で文字拡大する場合の記述方法

$\Large{\textsf{要対応}}$ 

```
$\Large{\textsf{要対応}}$
```

$\Large{\color{red}\textsf{要対応(カラー指定)}}$

```
$\Large{\color{red}\textsf{要対応(カラー指定)}}$
```

## [CODEOWNERS](https://docs.github.com/ja/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)

CODEOWNERSはGitHubの標準機能で使われるファイルでPRが作られたとき、変更されたファイルパスに応じて自動でレビュー依頼を飛ばす
指定された承認者のうち誰かがapproveしないとマージできない（rulesetと組み合わせて強制）

配置場所はCODEOWNERSというファイル名で`.github/`, ルートディレクトリ, `docs/`に置くとGitHubが自動認識する  
ファイルが複数の場所に存在する場合、GitHubはその順序でそれらを検索し、最初に見つけたファイルを使用する

## dependabot

依存関係の自動更新ツール。主に以下2つの機能がある。

1. Dependabot version updates: 依存関係を最新に保つためのpullrequestを自動的に生成
2. Dependabot security updates: 使われている依存関係のうち、既知のセキュリティ脆弱性があるものを更新するためのpullrequestを自動的に生成

上記1,2の内2は[dependabot.yml](https://docs.github.com/ja/code-security/concepts/supply-chain-security/about-the-dependabot-yml-file)がなくても設定をOnにするだけで実行可能だが、細かく制御したいときは1,2ともに下記のような`.github/dependabot.yml`を配置必要

```dependabot.yml
# ---- Dependabot version updates関連 ----
version: 2

updates:
  - package-ecosystem: npm # 対象のパッケージ管理システムを指定
    directory: /frontend   # package.jsonがあるディレクトリを指定
    schedule:              # 任意の実行間隔を指定する(daily,weekly,monthlyなど)
      interval: daily
      time: "07:00"
      timezone: Asia/Tokyo
    cooldown:                    # 公開から7日未満の版は取り込まない(PRオープン中に新しい版が混ざって作り直されるのを減らし、取り下げ・乗っ取り版も回避)
      default-days: 7
    open-pull-requests-limit: 6  # 最大PR作成数
    commit-message:
      prefix: Dependabot
      include: scope
    ignore:
      - dependency-name: "*"
        update-types:
          - "version-update:semver-major" # メジャー更新は提案させず、必要なときに手動で上げる
    groups:
      
      frontend-prod:                 # 本番/開発でまとめてPR数を抑える
        dependency-type: production
        exclude-patterns:            # 除外設定(この例はvue/vue-tsc)
          - "vue"
          - "vue-tsc"
      frontend-dev:
        dependency-type: development
        exclude-patterns:
          - "vue"
          - "vue-tsc"

# ---- ここから　Dependabot security updates関連 ----
      frontend-security:              # セキュリティ更新は既定だと脆弱な依存ごとの個別PRになるため、ディレクトリ単位の1PRにまとめる(バージョン更新のグループとは別)
        applies-to: security-updates
        patterns:
          - "*"
```

参考

- [Dependabot バージョン アップデート](https://docs.github.com/ja/code-security/concepts/supply-chain-security/dependabot-version-updates)
- [Dependabot セキュリティ アップデート](https://docs.github.com/ja/code-security/concepts/supply-chain-security/dependabot-security-updates)
- [Dependabot セキュリティの更新の構成](https://docs.github.com/ja/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/configure-security-updates)

