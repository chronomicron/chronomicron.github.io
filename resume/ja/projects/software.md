# ソフトウェア

## Gravity Gridlock
**状態：** ブラウザ版プレイテスト

フルーツタイルの共有ボードで対戦する、二人用ブラウザーパズルです。タイルをそろえて自分のバブルの道を開き、ボードを回転して重力を変え、両者のコーナーへ続くルートを作ります。

[Gravity Gridlock をプレイ](/gravity-gridlock/)

## Model Cleaver
**状態：** 開発中

VRAM が限られた GPU でどのモデルが実用になるかを測るローカルモデル研究環境です。モデルファイルを一覧化し、量子化や GPU 配置を比較しながら、メモリ使用量、プロンプト処理と生成の速度、タスク品質を記録します。

![GitHub](/resume/assets/icons/alpha/github-logo.png) [GitHub リポジトリ](https://github.com/chronomicron/ModelCleaver)

## ChronoVault
**状態：** 開発中

ChronoVault は、長年にわたって古いドライブ、USB、DVD、NAS、クラウドに散らばった写真や動画を整理するためのプロジェクトです。ばらばらのメディアを、日付順にたどれる一つのローカルアーカイブにまとめることを目指しています。

メディアを集約して日付順に整理し、確信の持てない日付を確認できるように設計しています。カメラのメタデータ、GPS、編集履歴、画像に印字された日付の OCR などを手がかりとして活用します。

段階的なワークフローで、元ドライブの索引を作り、一覧を準備し、選択したファイルだけをアーカイブへコピーし、データベースと照合して検証します。元のファイルはそのまま残します。

![GitHub](/resume/assets/icons/alpha/github-logo.png) [GitHub リポジトリ](https://github.com/chronomicron/ChronoVault)

## Gazoken
**状態：** 公開中

ブラウザーで使う画像解析ワークベンチです。ピクセルやバイト列、メタデータを調べ、JPEG 量子化テーブルやマップを確認し、画像処理の痕跡を比較できます。

[Gazoken を開く](/gazoken/)

## JobQuestR
**状態：** 開発中

モントリオールを中心にした求人検索ワークスペースです。企業や職種を地図に表示し、各求人に応募メモを残して、掲載情報と並べてフォローアップや検索活動を記録できます。

[JobQuestR を開く](/jobquestr/)

## Kill-9
**状態：** 開発中

プロセスのスナップショットを確認し、Shizuku を使ったユーザー操作によるアプリ管理を検討する Android ツールです。現在の試作版は実行中のプロセスを表示し、アプリを自動終了しません。

![GitHub](/resume/assets/icons/alpha/github-logo.png) [GitHub リポジトリ](https://github.com/chronomicron/kill-9)

## Radio Player
**状態：** Android プロトタイプ

決まった時間に再生する VLC プレーヤーから発展した、難聴の高齢者向け Android 聴取アプリです。大きな局タイルからラジオやテレビ音声をワンタップで再生でき、ヘッドホンで慣れた番組を日課に沿って聴けます。

Wi-Fi のサインインが切れた際の復旧方法として、記録したポータル画面を使う接続手順と、端末がオンラインか確認するリモートチェックインも試作しています。

![GitHub](/resume/assets/icons/alpha/github-logo.png) [GitHub リポジトリ](https://github.com/chronomicron/RadioPlayer)

## パーソナル AI とローカルサーバ
**状態：** 進行中

GPU 搭載の自宅サーバを組み立て、ローカルモデルを開発ツールと接続しています。自分のハードウェア上で、コーディング支援やエージェント、モデル学習、音声操作、セルフホスト Git を試す環境です。

- Ollama · ローカルモデル
- Hermes · エージェント実験
- OpenClaw · エージェント実験
- Cline · VS Code + Ollama
- Unsloth · モデルトレーニング
- 自宅サーバ · セルフホスト Git
- Alexa · 音声操作の実験
