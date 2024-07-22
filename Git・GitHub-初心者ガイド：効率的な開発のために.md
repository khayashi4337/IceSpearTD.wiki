# Git・GitHub 初心者ガイド：効率的な開発のために

## 1. Gitとは何か？

Gitは、コードの変更を追跡し、複数の人が同じプロジェクトで作業するのを助けるツールです。変更履歴を記録して、いつでも前の状態に戻れるようにしてくれます。

## 2. GitHubとは何か？

GitHubは、Gitを使ったプロジェクトを保存し、共有するためのウェブサイトです。世界中の開発者がGitHubを使って協力し合っています。

## 3. Gitの基本概念

### ステージング
ステージングは、変更したファイルを次のコミットに含めるために準備する作業です。
`git add` コマンドを使ってファイルをステージングエリアに追加します。

### コミット
コミットは、ステージングした変更を保存するポイントです。
各コミットには説明メッセージをつけて、何を変更したのかを記録します。

### ブランチ
ブランチは、コードの別バージョンを作るための機能です。主なブランチには以下のようなものがあります：

- `main`（または`master`）: 最終的な、安定したコードを保存する場所
- `develop`: 開発中のコードを保存する場所
- 機能ブランチ: 新しい機能を開発するときに使う

```mermaid
gitGraph
    commit
    branch develop
    checkout develop
    commit
    branch feature
    checkout feature
    commit
    commit
    checkout develop
    merge feature
    checkout main
    merge develop
```

## 4. よく使うGitコマンド

### 状態を確認する
```
git status
```

### 変更をステージングする
```
git add . --all
```

### 変更を記録（コミット）する
```
git commit -m "変更の説明"
```

### リモートの変更を取得する
```
git pull
```

### ブランチを切り替える
```
git checkout ブランチ名
```

### 新しいブランチを作成して切り替える
```
git checkout -b 新しいブランチ名
```

### 変更をリモートにプッシュする
```
git push
```

## 5. 便利なエイリアス

.bash_profileに便利なエイリアスを設定できます。例えば：

```bash
alias gs="git status"
alias ga="git add . --all"
alias gco="git commit -m"
alias gp="git push"
```

これらを使うと、長いコマンドを短く入力できます。例えば：

- `gs` で状態確認
- `ga` で全ての変更をステージング
- `gco "メッセージ"` でコミット
- `gp` でプッシュ

## 6. .bash_profileのカスタマイズ

.bash_profileは、ターミナルの設定ファイルです。以下のエイリアスを使って簡単に編集できるようにすると便利です：

```bash
alias vb="vi ~/.bash_profile"
alias sb="source ~/.bash_profile"
```

- `vb` で.bash_profileを編集
- `sb` で変更を反映

この組み合わせで、素早く自分好みの設定ができます！

## 7. 開発の基本フロー

1. `develop`ブランチに移動: `git checkout develop`
2. 最新の変更を取得: `git pull`
3. 新しい機能のブランチを作成: `git checkout -b 機能名`
4. コードを変更し、テスト
5. 変更をステージング: `ga`（`git add . --all`のエイリアス）
6. 変更をコミット: `gco "変更の説明"`（`git commit -m`のエイリアス）
7. 変更をプッシュ: `gp`（`git push`のエイリアス）

## 8. その他の便利なコマンド

### 変更の差分を見る
```
git diff
```

### コミット履歴を見る
```
git log
```

### 間違ってステージングした場合にリセットする
```
git reset --hard
```

## 9. VIエディタの使い方

- `I`や`A`を押すと編集モードになります
- 編集が終わったら`ESC`を押して、`:wq`と入力してEnterを押すと保存して終了
- すぐに保存して終了したい場合は`Shift + ZZ`

## 10. プロジェクトの開始方法

1. PowerShellを開く
2. プロジェクトのフォルダに移動: `cd プロジェクトのパス`
3. `cd app`
4. `python ../utils/server.py 8000`でサーバーを起動

これで`http://localhost:8000`にアクセスすればプロジェクトが見られます！

## 11. 困ったときは？

- 分からないことがあったら、必ず質問しましょう！
- オンラインのGitチュートリアルも参考になります
- エラーメッセージは大事な情報なので、よく読んでみましょう

頑張ってプログラミングを楽しみましょう！