# Git

## Description

### Command
使用したことのあるコマンド

#### a) Commits
* `git cherry-pick [commit id]` 指定したコミットをブランチ現在地に取り込む
    * `git cherry-pick 1c748c18c6f9251dfab092d094fab6ea43b7deb4` ユニークなコミットIDを指定
* `git revert [commit id]` 指定したコミットを差し戻しする
    * `git revert [commit id] --no-edit` エディタ Vim を開かずにコミットメッセージを編集しない

#### b) Branches
`git branch` ブランチを確認

* `git branch -r` リモートブランチを確認 `-r`

##### c) Checkout
`git checkout [local] [remote]` リモートブランチをローカルにチェックアウト

* `git checkout any_feature origin/any_feature ` 
* `git checkout -b any_feature origin/any_feature` ブランチ作成＆チェックアウトを併せて実行 `-b`

##### d) Pull
`git pull` リモートブランチからローカルブランチにプル

* `git pull origin [remote]:[local]` 指定したリモートブランチをローカルにプル
* `git pull origin master:master` ローカルブランチ現在地を切り替えずにプル可能
    * `origin` は、デフォルトのリポジトリの場所の別名

##### e) Push
`git push` リモートブランチにローカルブランチをプッシュ

* オプションなしの場合、カレントブランチと push.default 設定によって挙動が決まる
* `git push [remote repository] [local branch]:[remote branch]` リモートリポジトリのブランチにローカルブランチをプッシュ
* `git push [remote repository] [branch]` リモートとローカルの対象のブランチ名が同じ場合は省略可能
* `git push origin [branch]` 対象のブランチをプッシュする
    * `git push origin HEAD` ブランチ名を省略可能

##### f) Fetch
`git fetch` リモートリポジトリの最新履歴をローカルリポジトリに取得

* `git fetch origin` デフォルトのリポジトリにあるブランチすべてを取得
* `git fetch --prune` リモートに存在しなくなったブランチすべてローカルから削除
* `git fetch --prune-tags` リモートに存在しなくなったタグすべてローカルから削除

##### g) Rebase
`git rebase [branch]` ブランチ現在地を対象ブランチにリベースする

* `git rebase develop`
    * `git rebase --onto [dest] [src] [target]` 対象を派生元から派生先へそのまま移動
    * `git rebase --onto release/1.3.0 develop feature/any_feature` GitFlow を跨いでリベースする場合は特に意識する

#### Releases

##### a) Tags
`git tag` タグを一覧表示

* `git show [name]` タグの情報を表示
* `git tag [name]` タグを作成
    * 現在のブランチの最新に対してタグ付け
    * `git tag -a [name] -m 'any comments'` コメント付きでタグを作成
* `git tag -d [name]` タグを削除

### Local Rules
ブランチ作成の目安として命名規則

|prefix|意図|
|----|----|
|`add_`|ファイル追加や新規実装など|
|`bugfix_`|バグ対応|
|`change_`|仕様変更など|
|`refactor_`|リファクタリング|
|`remove_`|ファイル削除や実装削減など|
|`disable_`|コメントアウトなど無効

## Reference
* [git-flow chartsheet](http://danielkummer.github.io/git-flow-cheatsheet/index.ja_JP.html)
* [Git GUI クライアントについて](https://qiita.com/makua/items/99da59d3ef174787dc9a)
    * [Sourcetree - ATLASSIAN](https://ja.atlassian.com/software/sourcetree)
    * [Fork](https://git-fork.com)