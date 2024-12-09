## ブランチ運用ルール
### ブランチType
ブランチtype | 役割 | 派生元 | マージ先
-- | -- | -- | --
main | 公開するものを置くブランチ |   |  
develop | 開発中のものを置くブランチ | main | main
feature | 新機能開発中に使うブランチ | develop | develop
hotfix | 公開中のもののバグ修正用ブランチ | main | develop, main
bugfix | 開発中に見つけたバグを修正する | develop | develop

### ブランチ名
名字-ブランチType-内容で命名する。

### 運用方針
- Issueごとにブランチを作成する
- 基本的にdevelopブランチから派生させる(派生させる前に`git pull origin develop`を忘れないように注意)

## 実装ルール
- コメントを詳しく
- テストを書く
- そのIssueの目的となる実装・修正のみを行う

## レビュールール
誰かにレビューを依頼して承認されればmergeできる
