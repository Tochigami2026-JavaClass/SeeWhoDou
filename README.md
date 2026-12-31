# SeeWhoDou?

シフト管理Webアプリ

# 使用技術
- Java
- Spring Boot
- PostgresSQL
- Thymeleaf
- TypeScript(暫定)

## ドキュメント一覧
- [要件定義書](https://docs.google.com/spreadsheets/d/1xU3YKhHouLLvVBAafveNe682HWrTzcBwkcfNYEAlBIA/edit?usp=sharing)
- [基本設計書](./docs/basic_design.md)
- [詳細設計書](./docs/detail_design.md)
- [データベース設計](./docs/db_design.md)



## ドキュメント運用ルール

### 1. 各ファイルの役割と担当（どこに何を書くか）
重複管理を防ぐため、原本（正）を1つに決めています。

- | ファイル・場所 | 役割・書くこと | 主担当 |
- | :--- | :--- | :--- |
- | **Google スプレッドシート** | 要件定義書（背景・FR/NFR・UC・スケジュール） | PL / 全員 |
- | `docs/basic_design.md` | 基本設計書（画面一覧・遷移・計算ルール・排他・外部連携） | DL / PL |
- | `docs/detail_design.md` | 詳細設計書（URL/API一覧・クラス責務・処理フロー） | TL / DL |
- | `docs/db_design.md` | データベース設計（ER図・テーブル定義・CRUD図） | DBL |

### 2. Markdownの書き方ルール
- **表（テーブル）＋ Mermaid図 ＋ 短文** で書く（長文は避け、箇条書きで要点を残す）
- 外部サービスにて図や表などを扱う場合はリンクを繋げる（例 **figma ER図**：[ER図](ここにURLを貼る))
- 冒頭に必ず **ステータス（暫定 v0.1 ／ 確定 v1.0）** と **更新日** を記載する。
- 仕様を変更したら、各ファイル末尾の **改訂履歴（日付・変更内容・理由・PR番号）** を1行足す。
- 見た目の確認は GitHub の **Preview** タブを使う。

## 書き方の例

# 更新

更新日：2026-12-26 ／ 状態：プロトタイプ後に確定

# 画面一覧

テンプレート：
| 画面ID | 画面名 | URL | 対象 |

例１：| SCR-001 | ログイン | `/login` | 全員 |    
例２：| SCR-002 | シフト一覧 | `/shifts` | 店長・スタッフ |

# 画面遷移
flowchart LR
  SCR001[SCR-001 ログイン] -->|認証成功| SCR002[SCR-002 シフト一覧]


### 3. Git / PR の基本ルール
- **`main` `develop` ブランチへの直接プッシュは禁止。**
- 必ず作業用ブランチを切ってから編集する。
  - ドキュメント用：`docs/ファイル名や内容`（例：`docs/add-basic-design`）
  - 実装用：`feat/機能名`（例：`feat/login`）
  - 修正用：`fix/内容`（例：`fix/shift-split`）
- コミットメッセージは先頭に接頭辞をつける（例：`docs: ○○を追加`、`feat: ○○を実装`、`fix: ○○を修正`）。
- Pull Request（PR）を作るときは、対応するIssue番号（`Closes #番号`）を書く。

### 4. セキュリティ・機密情報の禁止
- パスワード、APIキー、トークン、個人情報、本番環境の設定値は**絶対にコミットしない**。
- ローカル設定は `.env` や `application-local.yml` に書き、`.gitignore` で除外する。
