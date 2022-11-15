Welcome to the dx3-cs2cc wiki!  

# Python3.9.x + Beautiful Soup + tkinter + pyinstaller

Python3.9.x + Beautiful SoupでWebスクレイピング  
tkinter でGUI  
pyinstallerでexe化  

<details>
<summary>環境構築</summary>

# 環境

|環境|バージョン|
|----|-----|
|OS|Windows 10 64bit|
|Python|3.9.13|
|Beautiful Soup4|4.8.1|
|PyInstaller|5.6.2|

# Pythonのインストール
[公式配布版Pythonインストーラ](https://www.python.org/downloads/windows/)を使用します。  
が、公式はダウンロードリンクが分かりにくすぎるので[非公式Pythonダウンロードリンク](https://pythonlinks.python.jp/ja/index.html)を使用します。  

1. 3.9.13のインストーラーをダウンロード
2. パッケージのインストール
3. "Add Python 3.x to PATH"にチェックを入れてインストール

# PowerShellの環境設定(初回のみ)

```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```

# VSCodeの設定

～インストールは割愛～  
拡張機能で、`ms-python`を検索し、一覧からPythonを選択しインストール  

## Linter機能の無効化

`Ctrl+Shift+P` > `select linter` > `Disable Linting`  

# 仮想環境(venv)の作成・有効化

作成
```
python -m venv venv
```
有効化
```
.\venv\Scripts\activate
```

## venvの自動実行

毎回有効化するのがめんどくさいので、ターミナルを開くとvenvに入ってくれるようにする。 

`Ctrl+Shift+P` > `>settings` > 基本設定: JSON(設定)を開く  

![image](https://user-images.githubusercontent.com/111757799/201958928-454caf76-44f5-4d47-acc1-6c82a1dadcd9.png)

```
"python.venvFolders": [
        "envs",
        ".pyenv",
        ".direnv"
    ],
```

## インタープリタの設定

![image](https://user-images.githubusercontent.com/111757799/201959596-ee76f0d8-4bd0-45f7-9348-ba94b6e00092.png)

venvへのパスを設定します。  
![image](https://user-images.githubusercontent.com/111757799/201959705-c4486aa4-cbde-4cc5-97cc-e2335cfd4446.png)

</details>

<details>
<summary>PyInstaller</summary>

## PyInstallerでexe化
```
pyinstaller filename.py --icon=filename.ico --onefile --noconsole --add-data "filename.ico;./"
```

|command|内容|
|----|----|
|--icon=filename.ico|exeファイルにアイコンを設定|
|--onefile|関連ファイルを1つにまとめてexe化|
|--noconsole|コンソールを非表示|
|--add-data|GUI内にアイコンファイルを埋め込み|

</details>
