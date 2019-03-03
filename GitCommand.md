# Gitコマンド

## バージョン確認

```ps
git --version
```

## ユーザー設定

```ps
git config --global user.name "ユーザー名"
git config --global user.email メールアドレス
```

## ユーザー設定確認

```ps
git config --global --list
```

## ブランチ作成

```ps
git branch 新規ブランチ名
```

## ブランチ移動

```ps
git checkout 既存ブランチ名
```

## ブランチ作成＆ブランチ移動

```ps
git checkout 新規ブランチ名
```

## ブランチ確認

```ps
git branch
```

> アスタリスク(`*`)がついているブランチが現在選択中のブランチ

## 現在のブランチ名を取得する

以下のコマンドで、現在のブランチ名を表示できる。

```ps
git branch --contains=HEAD
```

branch コマンドの contains オプションは、指定したコミットを含むブランチのみを表示する。

コミット指定を省略すると HEAD が指定されたとみなすので、以下でも上記コマンドと同じ意味になる。

```ps
git branch --contains
```

## ステージングへ追加

```ps
git add .
```

## コミット

```ps
git commit -m "コミットコメント"
```

## 変更確認

```ps
git status -s
```

## コミット履歴

```ps
git log -graph
```

vscode拡張：Git historyを入れるとよい？

## 特定の行がいつ変更されたか

```ps
git blame ファイル名
```

vscode拡張：GitLensを入れたほうが良い？

## Stash

---

参考 : <https://qiita.com/fukajun/items/41288806e4733cb9c342>

* 変更ファイルを退避（コミット済のファイルは退避されない）

    ```ps
    git stash save
    ```

    ※saveは省略可

* 退避中のファイルを確認  
    リスト表示

    ```ps
    git stash list
    ```

    ```ps
    <stash名>: WIP on <stashを行ったブランチ名>: <ハッシュ> <コミットコメント>
    ```

    変更内容も見たい場合

    ```ps
    git stash list -p
    ```

    さらに各変更について詳細に見たい場合

    ```ps
    git stash show "stash名"
    ```

* 変更内容を復活

    ```ps
    git stash apply "stash名"
    ```

* stashの削除

    ```ps
    git stash drop "stash名"
    ```

* 変更の復活とstashの削除を同時に行う

    ```ps
    git stash pop "stash名"
    ```