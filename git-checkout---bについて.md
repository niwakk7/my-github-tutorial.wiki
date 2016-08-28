## git checkout -bについて、二つのコマンドの意味を理解する。

>```
>$ git checkout -b <master>
>```
>```  
>$ git checkout -b <master> <origin/master>
>```  
  
ずっと違いを曖昧にしていたので、明確にする。

--------------------------

## ローカルブランチを作成する  
結論から言うと、以下のコマンドはそういう意味。
```
$ git checkout -b <master>
```

これを実行すると、ローカルブランチができる。ただし、リモート追跡ブランチはできない。
強いていれば、このコマンドだけでは、まだリモートリポジトリと繋がっていないということになる。
ローカルブランチで適当に何か試してみたいときとかは、このコマンドでブランチを切ると良い。 
リモートリポジトリに作ったブランチを登録したいときは、pushすれば良い。   
```
$ git push -u origin master
```  
このコマンドも詳細を知っていたほうがいいので、別ページで記述する。
ちなみに、この方法でのcheckoutを図にすると、以下になる。

![top-page](https://github.com/niwakk7/my-github-tutorial/blob/master/images/checkout_1.png)

--------------------------
## ローカルブランチとリモート追跡ブランチを作成する  

```
$ git checkout -b <master> <origin/master>
```  
これを実行すると、ローカルブランチとリモート追跡ブランチが両方できる。

![top-page](https://github.com/niwakk7/my-github-tutorial/blob/master/images/checkout_2.png)

ただ、リモート追跡ブランチは、リモートリポジトリのあるブランチと繋がっていないとできないので、リモートリポジトリにないブランチを指定しても、以下のようにエラーになる。　　

```
$ git checkout -b ddd origin/ddd
fatal: Cannot update paths and switch to branch 'ddd' at the same time.
Did you intend to checkout 'origin/ddd' which can not be resolved as commit?
```  

