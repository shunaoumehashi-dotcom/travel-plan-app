# 旅行プラン作成・共有ツール

旅行プランの作成・共有・検索、および目的地周辺の天気予報を確認できるWebアプリケーションです。

## 画面イメージ
▼会員登録画面
<img width="1535" height="853" alt="image" src="https://github.com/user-attachments/assets/05030d27-3aee-4ec4-979b-9e2bf2780361" />

▼ログイン画面
<img width="1535" height="854" alt="image" src="https://github.com/user-attachments/assets/23cff78b-2bb2-47f3-a381-a336abadf48c" />

▼新規プラン作成画面
<img width="1535" height="851" alt="image" src="https://github.com/user-attachments/assets/1da7a995-4287-4bc0-9168-b807f4ec4f9b" />

▼プラン詳細画面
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
##  技術スタック & 動作環境
* **言語 / 技術**: PHP, JavaScript, HTML5, CSS3, SQL
* **サーバー環境**: XAMPP（Apache, MySQL）
* **DB管理ツール**: phpMyAdmin
* **バージョン管理**: Git / GitHub
---
##  ローカル開発環境の構築手順
### 1. リポジトリのクローン
VSCodeのターミナルを開き、XAMPPの `htdocs` 直下にコードをダウンロードします。
```bash
cd C:\xampp\htdocs
git clone https://github.com/shunaoumehashi-dotcom/travel-plan-app.git
```
### 2. XAMPPの起動
XAMPP コントロールパネルを開き、**「Apache」** と **「MySQL」** の **Start** ボタンを押します（緑色になれば成功）。

### 3. データベースのセットアップ
1. ブラウザで `http://localhost/phpmyadmin/` にアクセスします。
2. 上部メニューの **「インポート」** をクリックします。
3. `C:\xampp\htdocs\travel-plan-app\sql\schema.sql` ファイルを選択し、画面下の **「実行」** を押します。
4. 左側に `travel_plan_db` が作成されていれば完了です。

### 4. 動作確認
ブラウザで以下のURLにアクセスし、「TRIPPY」の画面が表示されるか確認します。
```text
http://localhost/travel-plan-app/index.php
```
