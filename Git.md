# Git / GitHub

## Description

### Command
* `git branch` ブランチを確認
    * `git branch -r` リモートブランチを確認 `-r`
* `git checkout [local] [remote]` リーモートブランチをローカルにチェックアウト
    * `git checkout any_feature origin/any_feature ` 
    * `git checkout -b any_feature origin/any_feature` ブランチ作成＆チェックアウトを併せて実行 `-b`
* `git pull origin [remote]:[local]` リモートブランチをローカルにプル
    * `git pull origin master:master` ローカルブランチを切り替えずにプル可能
* `git rebase [branch]` 現在のブランチを対象にリベースする
    * `git rebase develop`
    * `git rebase --onto [dest] [src] [target]` 対象を派生元から派ka生先へそのまま移動

## Reference
* [git-flow chartsheet](http://danielkummer.github.io/git-flow-cheatsheet/index.ja_JP.html)
* [GitHub「完璧なプルリクの書き方を教えるぜ」](http://qiita.com/umanoda/items/93aec41213f8e3ce14c8)
* [GitHub 絵文字一覧](http://qiita.com/koukun/items/ae673f2bae8f1525b6af)
* [Git GUI クライアントについて](https://qiita.com/makua/items/99da59d3ef174787dc9a)
** [Sourcetree - ATLASSIAN](https://ja.atlassian.com/software/sourcetree)
** [Fork](https://git-fork.com)