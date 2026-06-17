# Business Automation Examples

業務の手作業を減らすための自動化パターン集です。

メール、Google フォーム、Google Spreadsheet、チャット通知、CSV などを組み合わせた小さな業務改善を、課題別に整理しています。実案件でよくある相談を想定し、何を自動化できるか、どのように進めるか、どんな構成で実装できるかを、具体例と出力イメージつきで説明するためのリポジトリです。

## 想定する相談

- メールやフォームの内容をスプレッドシートへ転記したい
- 重要な通知を Slack、Discord、Google Chat などへ流したい
- CSV や Excel の整形、集計、チェックを自動化したい
- 予約、問い合わせ、申込などの受付業務を一覧化したい
- 属人化している手作業を小さく整理したい

## このリポジトリの目的

- 業務自動化でよくあるパターンを見える形にする
- 相談時に確認すべき項目を整理する
- 実装前の要件整理、構成案、納品イメージを伝えやすくする
- 小さく始めて、必要に応じて拡張できる考え方を示す

## 事例パターン

| パターン | 内容 | 主な技術 |
| --- | --- | --- |
| メールをスプレッドシートへ記録 | 条件に合うメールを検知し、一覧化する | Python, IMAP, Google Sheets API |
| フォーム回答を管理表へ記録 | Google フォームの回答を自動で整理する | Google Apps Script, Google Forms, Google Sheets |
| 重要メールをチャット通知 | メールを検知してチームのチャットへ通知する | Python, IMAP, Webhook |
| CSV・表データの整形 | 入力ファイルをチェックし、集計しやすい形式に整える | Python, CSV, Spreadsheet |

## ディレクトリ構成

```text
examples/      課題別の自動化パターン
templates/     ヒアリング・提案・納品メモのテンプレート
docs/          設計方針や運用メモ
```

## 進め方の例

1. 現在の手作業を確認する
2. 入力元、出力先、頻度、例外ケースを整理する
3. 最小構成で自動化できる範囲を決める
4. テスト用データで動作確認する
5. 運用手順と修正方法を残す

## 関連リポジトリ

- [mail-to-spreadsheet](https://github.com/murai-dev/mail-to-spreadsheet)
- [google-form-to-sheet](https://github.com/murai-dev/google-form-to-sheet)
- [mail-to-chat-relay](https://github.com/murai-dev/mail-to-chat-relay)
- [reservation-list-formatter](https://github.com/murai-dev/reservation-list-formatter)

## ライセンス

MIT License
