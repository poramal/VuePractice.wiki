# git svn

## svnserve

```sh
svnserve -X --root C:\Work\Source\SVN\rep
svnserve -X --root \\192.168.117.220\svn
```

`-X` は接続を一度だけ受け入れるオプション  
`-d` は接続を何度も受け入れるオプション  
`--root` にはSVNリポジトリのルートを指定する

## clone

```sh
git svn clone -s --prefix=svn/ svn://localhost hoge.git
git svn clone -s --prefix=svn/ svn://localhost/LBrosSrc
```

内部では `init -> fetch` が実行されている。  
`clone`は常に1~HEADを取得しようとするので、エラーで止まった際に途中から再開できない。

## init -> fetch

```sh
git svn init -s --prefix=svn/ svn://localhost/LBrosSrc
git svn fetch

# エラーのリビジョンから再開
git svn fetch -r リビジョン番号:HEAD
```

## リモートリポジトリの作成

```sh
cd all_remote.git
git init --bare --shared
```

--bare  
最小限のリポジトリを作成する。もしGIT_DIR環境が設定されていなければ、現在のワーキング・ディレクトリが設定される。

--shared  
Gitリポジトリが複数のユーザで共有されることを指定する。このオプションは、同じグループに属するユーザがそのリポジトリにpushすることを許可する。

## ブランチの移行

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

## タグの移行

```sh
git tag release03/web svn/tags/web
git tag release03/win svn/tags/win
git tag release03/bat svn/tags/bat
```

```sh
git push origin --tags
```

## クローン

```sh
git clone C:/Work/Source/Git/all_remote.git/
```

## フィルターブランチ

```sh
git filter-branch --subdirectory-filter web/ HEAD
```

タグもフィルターして、新規作成したリモートリポジトリにプッシュすれば分離完成？
