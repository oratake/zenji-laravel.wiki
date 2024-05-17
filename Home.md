# 開発ルール

## ブランチの切り方
- ブランチ名はIssueのIDと揃える
  - 例: #1 ユーザ登録 -> ブランチ名: `1-user_add`

## PHPはstrict_types=1で
- 編集するファイルがPHPの場合、なるべく厳格な型検査をする設定にする。
  - 例: `<?php declare(strict_types=1);`

## コミットメッセージには接頭辞を付ける
-　例：
　接頭辞 | 内容
　feat | 機能追加
　auto | 自動生成分
　docs | READMEやドキュメント関係
　rm | 削除