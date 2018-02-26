## gitについて
[参考サイト](https://www.backlog.jp/git-guide/)
[Gitコマンドメモ](https://qiita.com/usizou/items/9e8ca22511b6d4e5a574#%E5%9F%BA%E6%9C%AC%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)


* git開発のメモ
	* pushする時
		* 必ず　`git status` をして差分の確認
		* 差分のファイルを確認しながら `git add`　していく
		* すべて終わったら`git commit`
			* `git commit -m "メッセ―ジ"`の記法も可能
		* `git push origin ブランチ名`
			* originをつけないとローカル上にpushしてしまうので注意
			* ブランチを切っている場合は自分のブランチにpushすること

	* branchを作る
		* 注意！masterブランチから切るべし！(親ブランチにマージしてからでないと、他のブランチにマージできないので)
		* `git checkout -b ブランチ名`
		* 作業開始前に`git commit --allow-empty`で[WIP]の名前でコミット
		* githubのホーム画面でプルリクエストの作成
		* レビューが終わったら[WIP]を外す
		* ちなみに`git checkout ブランチ名` で作業ブランチの移動

	* branch の marge
		* github上で行った方が楽かも
		* コンフリクトをしないために、mergeする順番が大切！！
			* master 
			* branch1 
			* branch2

			だとして説明する。まず、masterにbranch1をmerge.その後にmasterをpullして、branch2 に master をmergeする。その後にbranch2をmasterにmerge
		* mergeしたらブランチを消す。他のチームの人にpullしてもらう		

	* 知っておくと便利なこと 	
		* `git log`でコミット履歴の確認
		* `git diff`変更したファイルの確認
			* `git diff --cached` addしたものだけ見るよ 
		* `git checkout`の３つの使い方とその危険性
			* `git checkout ブランチ名` で作業ブランチの移動
			* `git checkout -b ブランチ名` で新規ブランチを作成して移動
			* `git checkout` のみだと作業分がすべて消えるので注意
		* `git stash`で現在の変更履歴を一時的に退避
			* `git stash list`でstashのリストを確認
			* `git stash apply stash名`で戻せる

* gitの設定

初期設定

``` bash
git config --global user.name "GitHubアカウント名"
git config --global user.email メールアドレス
git config --global color.ui true
```

git補完

``` bash
cd ~/

echo "#For Git" >> ~/.bashrc

wget https://raw.github.com/git/git/master/contrib/completion/git-prompt.sh
echo source ~/git-prompt.sh >> ~/.bashrc

wget https://raw.github.com/git/git/master/contrib/completion/git-completion.bash
echo source ~/git-completion.bash >> ~/.bashrc

echo "PS1=\"\h@\u:\W\\\$(__git_ps1) \\$ \"" >> ~/.bashrc

source ~/.bashrc
```

[sshの設定](https://qiita.com/shizuma/items/2b2f873a0034839e47ce)

## エラー対策
#### git diffがめっちゃ出るとき
```bash
old mode 100755
new mode 100644
```

[msysgit でファイルを変更していないはずなのに merge できない場合の対処](http://d.hatena.ne.jp/naga_sawa/20101220/1292806729)