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
git checkout -b 新規ブランチ名
```

## ローカルブランチ確認

```ps
git branch
```

## リモートブランチ確認

```ps
git branch -r
```

## 全ブランチ確認

```ps
git branch -a
```

※アスタリスク(`*`)がついているブランチが現在選択中のブランチ

## ブランチ削除

```ps
git branch -d 既存ブランチ名
```

## ブランチ削除（強制）

```ps
git branch -D 既存ブランチ名
```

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

## ファイルの変更をステージングへ追加

```ps
git add ファイル名
```

## 全ての変更をステージングへ追加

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

## 特定のファイルの変更履歴を確認

```ps
git log -p ファイル名
```

## 特定のフォルダの変更履歴を確認

```ps
git log -p フォルダ名
```

## 変更差異確認

```ps
git diff
```

## 異なるブランチの同じファイルを比較

```ps
git diff ブランチ名A ブランチ名B ファイル名
```

## 異なるブランチの異なるファイルを比較

```ps
git diff ブランチ名A:ファイル名A ブランチ名B:ファイル名B
```

## コミット履歴

```ps
git log --oneline --decorate --graph --branches --tags --remotes
```

--oneline: 1commit 1行のみログ表示  
--decorate: branch名、tag名などの別名を表示  
--graph: revision graphを表示  
--branches: 他のbranchのlogも表示  
--tags: tagを表示  
--remotes: remote branchなどを表示

> vscode拡張：Git historyを入れるとよい？

## 特定の行がいつ変更されたか

```ps
git blame ファイル名
```

vscode拡張：GitLensを入れたほうが良い？

## リモートリポジトリの確認

```ps
git remote -v
```

## リモートリポジトリの追加

```ps
git remote add 名前 リモートURL
```

## リモートリポジトリの削除

```ps
git remote remove 名前
```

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

### git svn

```sh
svnserve -X --root C:\Work\Source\SVN\rep
svnserve -X --root \\192.168.117.220\svn
```

`-X` は接続を一度だけ受け入れるオプション  
`-d` は接続を何度も受け入れるオプション  
`--root` にはSVNリポジトリのルートを指定する

```sh
git svn clone -s --prefix=svn/ svn://localhost hoge.git
git svn clone -s --prefix=svn/ svn://localhost/LBrosSrc
```

リモートリポジトリの作成

```sh
cd all_remote.git
git init --bare --shared
```

--bare

最小限のリポジトリを作成する。もしGIT_DIR環境が設定されていなければ、現在のワーキング・ディレクトリが設定される。

--shared

Gitリポジトリが複数のユーザで共有されることを指定する。このオプションは、同じグループに属するユーザがそのリポジトリにpushすることを許可する。

ブランチの移行

```sh
cd ../all.git
git checkout -b release01 svn/release01
git checkout -b release02 svn/release02
git checkout -b release03 svn/release03
git checkout master
```

```sh
git remote add origin C:/Work/Source/Git/all_remote.git/
git push -u origin --all
```

タグの移行

```sh
git tag release03/web svn/tags/web
git tag release03/win svn/tags/win
git tag release03/bat svn/tags/bat
```

```sh
git push origin --tags
```

クローン

```sh
git clone C:/Work/Source/Git/all_remote.git/
```

フィルターブランチ

```sh
git filter-branch --subdirectory-filter web/ HEAD
```

タグもフィルターして、新規作成したリモートリポジトリにプッシュすれば分離完成？

## SubVersionダイエット企画

### svnadmin dump

ローカル環境に存在するSVNリポジトリをバックアップするためのコマンド

```sh
svnadmin dump リポジトリのパス > ダンプファイル名.dat
```

### svnrdump dump

リモート環境に存在するSVNリポジトリをバックアップするためのコマンド

```sh
svnrdump dump リポジトリのパス > ダンプファイル名.dat
```

### svndumpfilter

SubVersionリポジトリをダンプする際、特定のパスを抽出／除外するためのツール

特定のフォルダを除外

```sh
svnadmin dump リポジトリのパス | svndumpfilter exclude 除外したいパス > ダンプファイル名.dat
```

特定のフォルダのみ抽出

```sh
svnadmin dump リポジトリのパス | svndumpfilter include 抽出したいパス > ダンプファイル名.dat
```

複数のパスをまとめて処理する場合

```sh
svnadmin dump リポジトリのパス | svndumpfilter exclude 除外パス1 除外パス2 除外パス3 > ダンプファイル名.dat
```

既にダンプ済みのファイルを処理する場合

```sh
type ダンプファイル名.dat | svnfilter ~
```

オプション

```sh
--drop-empty-revs   : フィルタをかけたために空になったリビジョンを取り除きます。
--renumber-revs     : フィルタをかけた後に残ったリビジョンに番号をふりなおします。
--preserve-revprops : リビジョン属性にはフィルタをかけません。
--quiet             : フィルタリングを行うときに統計を表示しません。
```

※指定したパスはprefixとして扱われるため、指定した文字列で始まるパスが処理対象となる。（`/hoge`と指定した場合は、`/hoge2`や`/hoge3`も処理対象となる。）

### サーバーのSVNリポジトリから特定のフォルダのみダンプ

ダンプ取得とフィルターを同時に行う

```sh
svnrdump dump file://192.168.117.220/svn/LBrosSrc/ | svndumpfilter include /trunk/Btc_New > trunk_btcnew.dat
```

ダンプ取得とフィルターを別々に行う  
※powershellに入力用のリダイレクトが用意されていないので、Get-Contentでファイルの内容を取得してパイプで渡す

```sh
svnrdump dump file://192.168.117.220/svn/LBrosSrc/ > fulldump.dat

Get-Content fulldump.dat | svndumpfilter include /trunk/Btc_New > trunk_btcnew.dat

' into a numberE200004: Could not convert ' 2
```

ローカルリポジトリのバックアップを取得する

```sh
svnadmin dump C:/Work/Source/SVN/rep/ > hoge.dump
```