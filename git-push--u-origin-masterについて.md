### このコマンドは、一つ一つのパラメータの意味をしっかり理解しておく必要がある。
```
$ git push -u origin master
```
まず、'''git push'''は、一言で言うとローカルリポジトリにcommitしたものをリモートリポジトリにアップロードするコマンド。ここでやっと自分のコードの修正がローカルからリモートにいくので、他の開発者から自分の変更が見えるようになる。
```
git push -u [リモートリポジトリ] [ローカルブランチ名]:[リモートブランチ名]
```  
*origin*はリモートリポジトリのURLそのものであるので、以下のように書き換えられる。
```
$ git push -u ssh://git@github.com/niwakk7/my_github_tutorial.git master:master
```
したがって、上記コマンドは、*ssh://git@github.com/niwakk7/my_github_tutorial.gitのmasterというリモートブランチに、masterというローカルブランチをpushする*ということである。

これを、originを使って書き換えると、以下のようになる。
```
$ git push -u origin master:master
```
ローカルブランチ名とリモートブランチ名が同じである場合は、省略して以下のように書くことができる。
```
$ git push -u origin master
```

