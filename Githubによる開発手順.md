## Githubによる開発手順

### ◆ブランチ作成～ブランチ上での開発まで
1. Githubのリポジトリトップ画面から、branchを選択し下図のように説明的な名前を付けたブランチを切る  
![ブランチを切る](https://github.com/FARobocon/robo/wiki/images/branch.png)
2. ローカルでリポジトリをクローンする。クローンするとmasterのブランチになっているため、checkoutでブランチを切り替える（下図）  
![チェックアウト](https://github.com/FARobocon/robo/wiki/images/checkout.png)
3. ブランチ上で開発を行う  
4. 開発が終わったら、作成したブランチにローカルでcommitし、サーバー上の同名ブランチにpushする。  
![コミット](https://github.com/FARobocon/robo/wiki/images/commit.png)  

### ◆リモートのmasterへのpull request
5. ここからはリモート上のmasterにマージする。そのためにはpull requestによって、masterに取り込み依頼をする。  
リポジトリトップ画面に表示される Compare & pull request を選択  
![pullリクエスト](https://github.com/FARobocon/robo/wiki/images/marge1.png)
Create pull requestを選択  
![pullリクエスト2](https://github.com/FARobocon/robo/wiki/images/pull_request.png)

### ◆リモートのmasterにマージ
6. ブランチから依頼されたpull requestの内容をmasterに取り込む。  
Pull request画面から、Merge pull request を選択  
![マージ](https://github.com/FARobocon/robo/wiki/images/marge_pull_request.png)
Confirm merge を選択  
![マージの確定](https://github.com/FARobocon/robo/wiki/images/marge_pull_request.png)
7. これでbranchの改造はmasterにマージされたので、不要となったbranchは削除する  
branchesを選択  
![ブランチの削除1](https://github.com/FARobocon/robo/wiki/images/delete_branch1.png)
ごみ箱を選択  
![ブランチの削除2](https://github.com/FARobocon/robo/wiki/images/delete_branch2.png)