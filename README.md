# t2025-10-01vite

**静的サイト制作用テンプレート**（略称 **静的テンプレ**）。GitHub テンプレート名は `t2025-10-01vite`。Vite + EJS + Sass 構成。  
3 リポジトリ間の呼称の正本はナレッジベースの [wiki/operated-repositories.md](/Users/yoshiaki/working/2026-04-23kn/wiki/operated-repositories.md#表記ルール3-リポジトリと型録) を参照。

この README は「入口ドキュメント」です。  
セットアップ・日常作業・主要導線のみを扱い、詳細仕様は `ai-docs/architecture.md` に集約します。

## このREADMEの責務

- 静的テンプレ固有の使い方（導入、日常コマンド、基本作業）
- どの情報をどのドキュメントで読むかの導線
- ナレッジベースへの参照（汎用ルールの詳細は `wiki/`）

## 目次

- [クイックスタート](#クイックスタート)
  - [案件リポの作成順（テンプレから）](#案件リポの作成順テンプレから)
- [日常作業コマンド](#日常作業コマンド)
- [ESLint（静的解析）](#eslint静的解析)
- [よくある作業](#よくある作業)
- [納品用 zip（dist の差分）](#納品用-zipdist-の差分)
- [ドキュメントの役割分担](#ドキュメントの役割分担)
- [ナレッジベースへの導線](#ナレッジベースへの導線)
- [アクセシビリティ仮基準](#アクセシビリティ仮基準)
- [動画圧縮を AI に依頼するとき](#動画圧縮を-ai-に依頼するとき)
- [ライセンス](#ライセンス)

## クイックスタート

### 必要要件

- Node.js 18.x 以上（推奨: 20.x LTS）
- npm 9.x 以上

### セットアップ

```bash
npm install
npm run dev
```

### 導入時の注意事項（Git / husky）

この制作環境は **Git の利用を前提**としている。Git が無いと `npm install` が `prepare`（husky）で失敗し、**`node_modules` が不完全**になって `vite: command not found` のように見えることがある。**詳細・husky の目的・回避手順**はナレッジ [template-repository-docs.md](/Users/yoshiaki/working/2026-04-23kn/wiki/template-repository-docs.md)（Git・npm・husky）。

**概要（Git を使わない場合）**: [package.json](package.json) から `"prepare": "husky"` と `husky` の devDependency を削除してから `npm install` をやり直す。

### 案件リポの作成順（テンプレから）

テンプレートから **案件用リポジトリ**を用意し、FTP デプロイ（GitHub Actions）まで繋ぐときの **推奨順序**は次のとおりです。**宛先となる GitHub リポジトリが先にあってから** `.env.deploy` と `setup-secrets.sh` が意味を持ちます。サーバー側の命名やレイヤー分割の全体像はナレッジ [shin-rental-deployment-automation-plan.md](/Users/yoshiaki/working/2026-04-23kn/wiki/shin-rental-deployment-automation-plan.md) を参照。

1. **`gh repo create` でリモートを作成**（下記コマンド）。テンプレート反映を待つ **`sleep 5`** のあと **`gh repo clone`** でローカルに取る。
2. **クローンしたディレクトリに移動**する（以降、このリポジトリルートで作業）。
3. **`npm install`**（開発・ビルド・hooks 用。FTP の Secrets だけ先に載せたい場合でも、後からでもよい）。
4. **`env.deploy.example` を `.env.deploy` にコピー**し、`FTP_SERVER`・`FTP_USERNAME`・`FTP_PASSWORD` などを記入する（`.env.deploy` は git 管理外）。任意で `DISCORD_WEBHOOK`・`TEST_URL`。フォームをテスト環境で送信確認する場合は `FORM_MAIL_TO`・`FORM_MAIL_FROM`・`SITE_DOMAIN` も記入する（Actions がビルド後に `mail-config.local.php` を生成 — 詳細は [ai-docs/architecture.md](ai-docs/architecture.md) §3.25）。本番を使う案件は `PROD_FTP_*` も記入する（テスト `FTP_*` と同一アカウントは拒否）。
5. **`gh auth login` 済み**を確認し、**`./scripts/setup-secrets.sh`** を実行して GitHub Actions の secrets に反映する（テストはリポジトリ Secrets、本番は Environment `production`）。
6. **`git branch develop main` で `develop` を切り**、`develop` へ push してテスト FTP（[`deploy.yml`](.github/workflows/deploy.yml)）を確認する。本番は `main` → [`deploy-production.yml`](.github/workflows/deploy-production.yml)。テンプレ本体は `main` のみ（`develop` は置かない）。詳細は [ai-docs/git-branch-and-deploy.md](ai-docs/git-branch-and-deploy.md)。

### ブランチとデプロイ

テンプレ本体は `main` のみ。下表は**案件**向け。

| ブランチ | workflow | 行き先 |
|----------|----------|--------|
| `develop` | `deploy.yml` | テスト FTP（リポジトリ Secrets `FTP_*`） |
| `main` | `deploy-production.yml` | 本番 FTP（Environment `production` の `PROD_FTP_*`） |

本番はテスト用 `FTP_*` にフォールバックしません。`PROD_FTP_*` が無いテンプレ本体・本番自動デプロイ未設定の案件では、本番 workflow は失敗せずスキップして緑になる。本番線を使う案件では `PROD_FTP_SERVER` / `PROD_FTP_USERNAME` / `PROD_FTP_PASSWORD` / `PROD_FTP_SERVER_DIR` を Environment `production` に揃える（Deployment branches は `main` のみ）。値は案件側で登録し、リポ・チャットに書かない。`env.deploy.example` と `scripts/setup-secrets.sh` が項目の正本。

本番直書きガード: 転送前に `scripts/check-prod-deploy-drift.mjs` が前回成功時の `.prod-deploy-baseline.json` と本番実体を照合。初回は `workflow_dispatch` の `bootstrap_baseline`（サイトは上げず基準だけ置く）。ローカル検証は `npm run test:prod-deploy-drift`。

#### GitHub CLI で新規作成する場合

```bash
gh repo create 新規リポジトリ名 \
  --template rea1i2e/t2025-10-01vite \
  --private \
  --description "リポジトリの説明文" && \
sleep 5 && \
gh repo clone GitHubのユーザー名/新規リポジトリ名
```

### 案件着手時（デモコードの削除）

テンプレートから複製したリポジトリで、デモ用コードを一括削除する。

```bash
npm run init
```

## 日常作業コマンド

- 開発サーバー

```bash
npm run dev
```

- 本番ビルド（`dist/` 出力 + 後処理）

```bash
npm run build
```

- ビルド確認

```bash
npm run preview
# または
npm run build:preview
```

- クリーンアップ

```bash
npm run clean
npm run clean:all
npm run reinstall
```

- 静的解析（概要は下記 [ESLint](#eslint静的解析)）

```bash
npm run lint
npm run lint:fix
```

- 本番直書きガードのユニットテスト

```bash
npm run test:prod-deploy-drift
```

## ESLint（静的解析）

**方針:** **JavaScript（`.js` / `.mjs`）だけ**を対象にしている。**HTML／EJS テンプレ内の `<% %>` はチェックしない**（運用・依存を小さく試す段階）。理由と今後の広げ方はナレッジ **[eslint-phased-approach-static-template.md](/Users/yoshiaki/working/2026-04-23kn/wiki/eslint-phased-approach-static-template.md)** を参照。

### コマンド（リポジトリルートで実行）

| コマンド | 説明 |
|---------|------|
| `npm run lint` | 対象ファイルを検査。問題があれば exit code が非ゼロになる。 |
| `npm run lint:fix` | 自動修正できるルールのみ適用したうえで検査する。 |

### 対象になるファイルの例

- `src/assets/**/*.js`（ブラウザ向けバンドル）
- `scripts/`・`raw/` の `.js` / `.mjs`（Node スクリプト）
- `config/**/*.js`・`vite.config.js`・`eslint.config.js`

設定の正本はルートの **`eslint.config.js`**。処理の詳細は **`ai-docs/architecture.md`** の「3.23 ESLint」。

### エディタ（VS Code / Cursor）

ESLint 拡張を入れていれば、編集中の JS にリアルタイムで問題が表示される。保存時に自動修正したい場合は、ユーザー設定の `editor.codeActionsOnSave` に `source.fixAll.eslint` を追加する方法が一般的（プロジェクト固有の設定ファイルは置いていない）。

### Git フックとの関係

コミット前の **`validate:build`**（ビルド + HTML 検証）には **ESLint は含まれない**。必要ならコミット前に手で `npm run lint` を実行する。

## よくある作業

### ページ追加

1. `config/site.config.js` の `ページのキーと値を設置`
2. `src/` 配下に `xxx/index.html` を作成
3. HTML 内で `ty_getPage('xxx')` を使い、「1.」で設定した情報を取得し,head.ejsなどに渡す

### フォーム送信（PHP工房 mail.php）

デモの `src/demo/contact/` は `MailForm01_utf8/mail.php` に POST する。案件でフォームを使うとき:

1. `cp src/public/MailForm01_utf8/mail-config.local.php.example src/public/MailForm01_utf8/mail-config.local.php`
2. `site_domain` / `to` / `from` を設定（`mail-config.local.php` は Git 非追跡）。`to` は通知先、`from` は `to` と分けた設置先ドメインの実在アドレス（例: `form@example.com`）にする
3. `mail.php` の `$thanksPage`・`$require`・件名などをフォームに合わせる
4. `npm run build` → デプロイ → テスト環境で着信・Reply-To・迷惑メール振り分けを確認

複数フォームは `MailForm_contact/` 等に分け、各配下に `mail.php` と `mail-config.local.php` を置く（仕様: [ai-docs/architecture.md §3.25](ai-docs/architecture.md#325-フォーム送信php工房-mailphp)）。

### 構造化データ（LocalBusiness JSON-LD）— オプトイン

店舗・拠点情報の JSON-LD（`LocalBusiness`）を `<head>` に出力できる。**デフォルトでは何も出力されない**。`config/site.config.js` の `company.locations` を1件以上埋めたときだけ有効になる。

1. `company.locations` に拠点を追加（`name` / `postalCode` / `addressRegion` / `addressLocality` / `streetAddress`）。電話番号は `company.tel`、営業時間は `company.openingHours`（`{ opens, closes }`・全曜日共通）を埋めると自動で含まれる。
2. 各ページの `_head.ejs` include に `jsonLd` を渡す（トップは `src/index.html` に記入例あり）:
   ```ejs
   <%- include(ejsPath + 'common/_head.ejs', { page, jsonLd: config.ty_getLocalBusinessJsonLd('top') }) %>
   ```
3. `<pageKey>` は `pages` のキー（`url` に反映）。404 等は `'top'` を流用でよい。

`company.locations` が空なら `ty_getLocalBusinessJsonLd()` は `null` を返し、`_head.ejs` のガードで `<script>` 自体を出さない。呼び出しを各ページに書いても未設定案件では無害。

**どのページに出すか（配置指針）:** 事業主体を表す**代表1ページ（トップ、または会社概要／アクセスページ）に出すのが標準**。Google も全ページ必須とはしておらず、同一内容を全ページに複製しても評価は上がらない（HTML が太るだけ）。本関数は `url` に呼び出したページのパスを入れるため、**代表ページに絞るほうが `url` の意味も正確**。全ページ出力は基本不要。多店舗案件は `company.locations` に複数拠点を並べれば1つの JSON-LD の `department[]` に束ねて出せる。

### 納品用 zip（dist の差分）

`dist/` は `.gitignore` 対象のため、**Git の差分ではなく「ビルド結果同士」を比較**して zip する。

- **比較の片側:** `BASE_REF`（既定: `main`。未取り込みなら `git fetch` のうえ `BASE_REF=origin/main` など）
- **比較のもう片側:** いまの作業ツリーで `npm run build` した `dist/`（`vite build` に加え **`scripts/after-build.mjs` と `scripts/generate-seo-files.mjs` まで実行される**のが `npm run build`）
- **zip に入るもの（通常）:** `main..HEAD` の Git 差分が **`src/**/*.html` と `src/public/**` だけ**のときは、対応する **dist 上のパス**と、その HTML が参照する **`assets/` 配下のうち dist で実際に差分があるファイル**だけに絞る（`MailForm01_utf8/` は **`src/public/MailForm01_utf8/` が Git 差分に無い限り zip に含めない**。main に `mail.php` が無いときの誤検知防止）。**Sass / JS / 設定など他パスに差分がある**ときは **フルの dist 差分**（従来の挙動）。
- **作業ツリーはクリーン必須:** `git status` に**何も出ない**こと（未コミット・ステージ済み・未追跡のいずれも不可）。違反時は **警告のうえ exit 1 で中止**（続行したい特殊時のみ `DELIVERY_ALLOW_DIRTY=1`）。
- **Git にコミット差分が無い**（`main` と同一コミット）かつクリーンなときは **フル dist 差分**モード（ビルド結果が完全一致なら zip は作られないことが多い）。
- **常にフル dist 差分にしたい**とき: `FORCE_WIDE=1 npm run zip:delivery`
- **削除パス:** main 側にだけあるファイル＝作業で消したパスは zip に含めない（必要なら別途サーバーで削除運用する）

**出力先:** 省略時は **リポジトリの親ディレクトリ**（`basename` ひとつ上。例: リポが `~/working/t2025-10-01vite` なら `~/working`）。別の場所にしたいときだけ環境変数 **`OUT_DIR`** を付ける。baseline 用に一時的な **git worktree** を切り、そこで **別の `npm ci`（または `npm install`）** が走るため、**初回は時間とネットワーク**がかかる。

```bash
npm run zip:delivery
# 出力先を変える例
OUT_DIR="$HOME/Downloads" npm run zip:delivery
# 比較基準をリモートの main にしたい例
BASE_REF=origin/main npm run zip:delivery
```

スクリプト正本: [`scripts/zip-delivery-dist-diff.sh`](scripts/zip-delivery-dist-diff.sh)。zip を展開すると **アーカイブ名（拡張子 `.zip` を除く）と同じ1ディレクトリ**の下に `dist` 相当の木が入る（ルートにファイルが直置きにならない）。

### 設定変更（よく触る項目）

- `config/site.config.js`
  - `pages`（ページ情報）
  - `siteExternalLinks`（X・Instagram 等の絶対 URL。`npm run init` 後は空オブジェクト）
  - `shareIntentUrls`（X・Facebook・LINE の共有 URL）
  - `imageAltFormats`（`none` / `webp` / `avif` / `both`）
  - `useFileHash`（`true`: ビルド後ファイル名にハッシュを付与 / `false`: ハッシュなし）
  - `minify`（`true`: CSS を minify / `false`: CSS を minify しない（クライアント納品時など直接編集の可能性がある場合）。JS は常に minify）
  - `sitemapExcludePages` / `robotsDisallowPages`（サイトマップ・robots.txt の除外。詳細は [ai-docs/architecture.md §3.5.1](ai-docs/architecture.md#351-サイトマップrobotstxtgenerate-seo-files)）
- `vite.config.js`
  - ビルド出力先、画像最適化設定、`assetsInlineLimit` など

詳細仕様は [ai-docs/architecture.md](ai-docs/architecture.md) を参照してください。

## ドキュメントの役割分担

- `README.md`（このファイル）  
入口ガイド。導入・日常運用・参照導線を扱う。
- `ai-docs/INDEX.md`  
技術ドキュメントの索引。`architecture.md` と案件追記の入口。
- `ai-docs/architecture.md`  
テンプレート固有仕様の正本。機能仕様・構成・処理フローを扱う。
- `AGENTS.md`  
AI エージェント作業ルール。更新対象ファイルの指針。**「いつ doc を書くか」の汎用基準**はナレッジ [template-repository-docs.md](/Users/yoshiaki/working/2026-04-23kn/wiki/template-repository-docs.md)。

## ナレッジベースへの導線

汎用のコーディング規約・分野横断のメモは、**ナレッジベース** リポジトリー `2026-04-23kn` の `wiki/`（入口: `wiki/coding-conventions.md`。ローカル例: `/Users/yoshiaki/working/2026-04-23kn/wiki/coding-conventions.md`）に集約する。  
このリポジトリ（静的テンプレ）では詳細を重複記載せず、必要時に上記 `wiki` を参照する。旧 `2026-03-20kn` リポジトリは**廃止**とする。

## アクセシビリティ仮基準

- **正本（Must / Should・チェックリスト・改訂）**: ナレッジ [`wiki/a11y-baseline.md`](/Users/yoshiaki/working/2026-04-23kn/wiki/a11y-baseline.md)
- **本リポでの実装上の手がかり**（`ty_stripTags`・`_root.scss` のトークン・`<dialog>` 型録など）: [ai-docs/architecture.md の 3.22 節](ai-docs/architecture.md#322-アクセシビリティ仮基準)

## 動画圧縮を AI に依頼するとき

方針・コマンド・設定の正本は **`raw/videos/README-video-compress.md`**（`npm run inspect:video` → **`compress-config.sample.json` をコピーした** `compress-config.json` → `npm run compress:video`）。**`raw/videos/` の正本は本リポのみ**とし、WordPress 等では必要に応じて本フォルダを手動複製して使う（README の「WordPress・案件リポで使う場合」）。

- **Cursor Agent に任せる場合**の手順チェックリスト: ナレッジベースの **`/Users/yoshiaki/working/2026-04-23kn/.cursor/skills/video-compress-web/SKILL.md`**（ワークスペースにナレッジを含めるか、`~/.cursor/skills/` に同ファイルを置いてもよい）
- **チャットに文章で依頼する場合**は、上記 README を `@` で添付しつつ、対象動画のパス・用途（hero / loop 等）・表示サイズ・音声の要否を書けば足りる

索引: ナレッジ [`wiki/asset-compression-notes.md`](/Users/yoshiaki/working/2026-04-23kn/wiki/asset-compression-notes.md)

## ライセンス

プロジェクトに合わせて追記してください。
