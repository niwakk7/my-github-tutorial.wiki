#### まず、gitには3つのブランチが存在するので、意識しておく。
- ローカルブランチ(ローカルリポジトリ)
- リモート追跡ブランチ(ローカルリポジトリ)
- リモートブランチ(リモートリポジトリ)

#### よくあるmasterとorigin/masterで考えると、要点は以下。
- ローカルにはmasterとorigin/masterの2つのブランチが存在する。
- master はローカルの更新を見ている。
- origin/masterはリモート側の更新を見ている。**(リモート側を参照している)**
- git fetchを行った際に origin/masterは最新になるがmaster は更新されない。
- git merge origin/master を行うと master ← origin/masterへmerge される。

```
origin/masterは、リモートを*参照している*という考え方が重要。ちなみにgit fetchを行うと、参照が更新される。
```
#### 図にするとこんな感じ。
![top-page](https://github.com/niwakk7/my-github-tutorial/blob/master/images/origin_origin_master_1.png)

#### リモート追跡ブランチ (develop) を作成するには以下のコマンドを実行。
```
$ git checkout -b develop origin/develop
```
というか、考えてみると。これはよく使うコマンドであった。新しい作業環境で開発リポジトリのmasterリポジトリをcloneしたあとにその他のブランチも持ってきたい。というか、持ってこないと話にならない。
そのときにいつも使うコマンドではないか！ようは、このコマンドで勝手にリモート追跡ブランチになっているということになる。
あえてリモート追跡ブランチを設定しよう、と思わなくてもよい。もちろん、このコマンドは、既にdevelopブランチがリモートリポジトリにあるときに成立する。

#### 追跡ブランチを確認したいときは、以下のコマンドを実行。
```
$ git branch -vv
  aaa     c86c44b [origin/aaa] Add ORIGIN_ORIGIN_MASTER.md
  bbb     c86c44b [origin/bbb] Add ORIGIN_ORIGIN_MASTER.md
* ccc     c86c44b [origin/ccc] Add ORIGIN_ORIGIN_MASTER.md
  develop c86c44b [origin/develop] Add ORIGIN_ORIGIN_MASTER.md
  issue   c86c44b [origin/issue] Add ORIGIN_ORIGIN_MASTER.md
  master  c86c44b [origin/master] Add ORIGIN_ORIGIN_MASTER.md
```


#### Reference
http://snowlong.hatenablog.com/entry/2015/03/12/212455  
http://qiita.com/uasi/items/69368c17c79e99aaddbf  
http://qiita.com/YusukeSuzuki@github/items/3bd5752783fd2c2f8805  
