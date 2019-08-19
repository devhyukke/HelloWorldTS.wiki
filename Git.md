# Git

## Description

### Command
* `git branch` ブランチを確認
    * `git branch -r` リモートブランチを確認 `-r`
* `git checkout [local] [remote]` リーモートブランチをローカルにチェックアウト
    * `git checkout any_feature origin/any_feature ` 
    * `git checkout -b any_feature origin/any_feature` ブランチ作成＆チェックアウトを併せて実行 `-b`
* `git pull origin [remote]:[local]` 指定したリモートブランチをローカルにプル
    * `git pull origin master:master` ローカルブランチ現在地を切り替えずにプル可能
* `git rebase [branch]` ブランチ現在地を対象ブランチにリベースする
    * `git rebase develop`
    * `git rebase --onto [dest] [src] [target]` 対象を派生元から派生先へそのまま移動
        * `git rebase --onto release/1.3.0 develop feature/any_feature` GitFlow を跨いでリベースする場合は特に意識する
* `git cherry-pick [commit id]` 指定したコミットをブランチ現在地に取り込む
    * `git cherry-pick 1c748c18c6f9251dfab092d094fab6ea43b7deb4` ユニークなコミットIDを指定

### Branches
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