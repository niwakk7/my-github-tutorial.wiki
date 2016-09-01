まず、githubでリポジトリを作ったときに出るメッセージを見てみる。
```
touch README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin git@github.com:niwakk7/xxx.git <-ココ
git push -u origin master
```
これは、originという名前(識別子)でgit@github.com:niwakk7/xxx.gitの*リモートリポジトリを指すようになる*。なので、考え方としては、"origin"という名前はリポジトリURLの別名ということになる。ここまで考えるとわかりやすい。

```
git@github.com:niwakk7/xxx.gitにoriginという名前でリモートリポジトリを作るコマンド。
```