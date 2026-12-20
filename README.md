# 旅行プラン作成・共有ツール

旅行プランの作成・共有・検索、および目的地周辺の天気予報を確認できるWebアプリケーションです。

## 画面イメージ
<img width="1535" height="853" alt="image" src="https://github.com/user-attachments/assets/05030d27-3aee-4ec4-979b-9e2bf2780361" />
<img width="1535" height="854" alt="image" src="https://github.com/user-attachments/assets/23cff78b-2bb2-47f3-a381-a336abadf48c" />
<img width="1535" height="851" alt="image" src="https://github.com/user-attachments/assets/1da7a995-4287-4bc0-9168-b807f4ec4f9b" />
<img width="1535" height="852" alt="image" src="https://github.com/user-attachments/assets/82103512-ac56-48bb-974e-e475031f07e0" />

## 開発体制
- チーム5人で開発
- GitHubでブランチを切り、プルリクエストでレビューしてからmainにマージした

## 自分の担当
- プラン一覧機能（plan_list.php）
- プラン作成機能（plan_create.php）

## 工夫した点
- **入力チェックの実装**：プラン作成画面で入力内容をチェックし、誤った内容が登録されないようにした
- **AIが出したコードの理解を徹底**：生成AIで出したコードはそのまま使わず、1行ずつ意味を理解し、自分で確かめてから採用した
- **こまめな確認**：初めてのGitを使ったチーム開発だったため、ブランチの作成からプルリクエスト、mainへのマージまで、作業ごとにAIやメンバーに確認しながら進めた

## 苦労した点
- **資料と実際のDB構成の食い違い**：作業を一つずつ順に確認しながら進めた結果、設計資料と実際のテーブルの列名・構成が違うことに気づいた（例：`name`→`username`、`is_admin`→`role`）。`schema.sql` を修正してDBを作り直し、修正内容をチームに共有した
- **未経験からのスタート**：プログラミング未経験、VSCodeにも不慣れな状態で参加し、チームで成果物を完成させるところまでやり遂げた
---
## 🛠️ 技術スタック & 動作環境
* **言語 / 技術**: PHP, JavaScript, HTML5, CSS3, SQL
* **サーバー環境**: XAMPP（Apache, MySQL）
* **DB管理ツール**: phpMyAdmin
* **バージョン管理**: Git / GitHub
---
## 🏁 ローカル開発環境の構築手順
### 1. リポジトリのクローン
VSCodeのターミナルを開き、XAMPPの `htdocs` 直下にコードをダウンロードします。
```bash
cd C:\xampp\htdocs
git clone https://github.com/mitsuki0084/TECH-BASE-A7.git
```
### 2. XAMPPの起動
XAMPP コントロールパネルを開き、**「Apache」** と **「MySQL」** の **Start** ボタンを押します（緑色になれば成功）。

### 3. データベースのセットアップ
1. ブラウザで `http://localhost/phpmyadmin/` にアクセスします。
2. 上部メニューの **「インポート」** をクリックします。
3. `C:\xampp\htdocs\TECH-BASE-A7\sql\schema.sql` ファイルを選択し、画面下の **「実行」** を押します。
4. 左側に `travel_plan_db` が作成されていれば完了です。

### 4. 動作確認
ブラウザで以下のURLにアクセスし、「TRIPPY」の画面が表示されるか確認します。
```text
http://localhost/TECH-BASE-A7/index.php

## 📐 開発時の共通ルール・統一変数
プログラム結合時のエラーを防ぐため、以下の命名規則を守って実装してください。
### セッション変数（ログイン状態の保持）

* `$_SESSION['user_id']` : ログインユーザーのID
* `$_SESSION['user_name']` : ログインユーザーの表示名
* `$_SESSION['is_admin']` : 管理者権限フラグ（`0`: 一般, `1`: 管理者）

### HTML要素ID（API連携用）
* `plan_detail.php` 内の目的地表示要素には **`id="destination-name"`** を付与する。
* 天気情報の表示エリアには **`id="weather-info"`** を付与する。
---
## 🔄 基本的なGitワークフロー

1. **作業前に最新の `main` を取り込む**
```bash
git checkout main
git pull origin main
```
2. **作業用ブランチの作成**
```bash
git checkout -b feature/担当機能-自分の名前
```
3. **作業内容の保存・送信**
```bash
git add .
git commit -m "ログイン画面のフォームバリデーション追加"
git push -u origin feature/担当機能-自分の名前
```
4. **GitHub上で Pull Request（PR）を作成**
* GitHub上でPRを作成し、リーダー（みつき）に報告してマージを依頼します。
* **※ `main` ブランチへの直接コミット・プッシュは厳禁です。**
---
## 🆘 トラブル対処（作業の巻き戻し）

作業中にコードが崩れ、最後にコミットした状態に戻したい場合：

```bash
git restore .

```
