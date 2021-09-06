## リポジトリのインストール

githubのリポジトリ（フォルダ）をローカルにクローン（インストール）してください。
```
cd <your working repository>
git@github.com:oist/optinist.git
```

## 作業ブランチの確認
ブランチとは、
>ブランチ(branch)は、1つのプロジェクトから分岐させることにより、プロジェクト本体に影響を与えずに開発を行える機能のことを言います。ブランチは直訳すると「木の枝、支流、支系」の意味となります。そのため現行のバージョンのプロジェクトから枝分かれさせて他の作業を行うときに使われます。


optinistディレクトリに移動し、作業ブランチを確認してください。
```
cd optinist
git branch
```

おそらくこのように表示されると思います。mainブランチは開発のメインとなるブランチであるため、直接は書き込まずに開発メンバーと確認したコードのみを書き込むブランチになります。したがって、mainブランチに影響を与えないように新しいブランチを作成して開発を行います。
```
*main
```

## ブランチの作成
ブランチを作成します。（-bオプションは、ブランチを作成したと同時に、そのブランチに移動するというオプションです。）
```
git checkout -b <branch name>
```

例として「doya_lab」というブランチを作成します。
```
git checkout -b doya_lab
```

作業ブランチを確認します。
```
git branch
```

おそらくこのように表示されると思います。今は「doya_lab」ブランチで作業していることになります。
```
main
*doya_lab
```

## コードの追加の前準備
gitでは以下のような流れが有ります。
> 新しいコードの追加 → git add → git commit

追加したコードをcommitをすることで、追加したコードを記憶しておき、gitのソースコードバージョン管理としての役割を果たします。（main_v1.py, main_v2.pyなどファイルをコピーして管理する必要がなくなります。）

commitする前のgit addとはなにか、
>「git add」コマンドでコミットしたいファイルを「インデックス」あるいは「ステージングエリア」と呼ばれる領域に追加します。ステージングはその中からコミットに含めたい変更を選別する作業といえます。

要するに、commitしたいファイル（バージョン管理したいファイル）だけを選択する作業です。


## ステージングの確認
現在のブランチのファイルで、どれがaddされていないか、どれがcommitされていないかを確認するコマンドがgit statusです。
以下のコマンドを打ちます。
```
git status
```

↓↓ 新しいファイルがない or 全てcommitが完了しているとき、↓↓
```
nothing to commit, working tree clean
```

↓↓ まだaddまたは、commitされていないファイルがあるとき ↓↓
```
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   Untitled.ipynb
```


doya_labブランチにコードを追加します。
```

```