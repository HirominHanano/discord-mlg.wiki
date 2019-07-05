ここでは現時点の最新版であるPython 3.7.3とDiscord.py 1.2.3を導入します。  
Windows 10での操作です。MacやLinuxはここに書いてないです。

## Pythonの導入
### [Pythonダウンロードページ](https://www.python.org/downloads/)  
まずは上のリンクをクリックして、Pythonのダウンロードページに飛びます。  
上のほうに「Download Python 3.7.3」があるのでそれをクリックしてダウンロードします。  
WindowsであればEXE実行ファイルがダウンロードされますのでそれを起動します。  
起動したら、下のほうの「Add Python 3.7 to PATH」のチェックボックスを入れてから、中央の「Install Now」をクリックしましょう。「Setup was successful」と出たら「Close」をクリックしてインストールを完了させてください。

## Discord.pyの導入
コマンドプロンプトかPowerShellを起動して以下のコマンドを打ちます。  
`python -m pip install -U discord.py`  
successfullyが出たら完了です。  
  
![discord.pyの導入確認](https://i.imgur.com/bo7Zi5L.png)  
Python 3.7.3が入っているのかはコマンドプロンプトに`python`と打てばバージョンが出てきます。  
また、上のスクリーンショットみたいに`import discord`と書いて何事もなければ導入できています。  
（上のスクリーンショットだとDiscord.pyのバージョンが古いですが...）  
終わり方は「Ctrl+Z」です。

## FFMPEGの導入
### [FFMPEGダウンロードページ](https://www.ffmpeg.org/download.html)  
まずは上のリンクをクリックして、FFMPEGのダウンロードページに飛びます。  
![FFMPEGダウンロードページ](https://i.imgur.com/ChikOBm.png)  
  
そしたらWindowsであれば画像左側の真ん中にあるWindowsっぽいマークをクリックして、下にある「Windows Builds」をクリックします。すると以下の画像のようなページに行きます。
![FFMPEG ビルドダウンロードページ](https://i.imgur.com/Ows0x7J.png)  
  
写真の赤で囲ってある「Download Builds」をクリックしてZIPをダウンロードします。  
ZIPを開いたらフォルダを開いていき、binフォルダの中身をCドライブ直下などにFFMPEGフォルダなんて作って展開します。
![FFMPEGを展開した様子](https://i.imgur.com/sUCn3L0.png)  
  
その後、PATHを通すために、環境変数を開きます。  
![Windows 10でPATHを検索](https://i.imgur.com/1IjB5LV.png)  
  
便利な便利なタスクバー左側にある検索ボックスに「path」って入れてEnterを押すだけで環境変数を開くことができます！！！！  
Windows 10ではないかなぜか無い場合はコントロールパネル→システム→システムの詳細設定を開きましょう。  
  
![システムの詳細設定](https://i.imgur.com/NqQcDyp.png)  
右下の「環境変数」をクリックしましょう。  
  
![環境変数のウィンドウ](https://i.imgur.com/yQeyjJs.png)
下側の「Path」を選択して編集をクリックしましょう。なかったら新規で「Path」変数を作ってから編集をクリックしましょう。
  
![環境変数名の編集](https://i.imgur.com/qhxSH3U.png)
右上の新規をクリックして、そこに先ほどFFMPEGを展開して「ffmpeg.exe」やら3つがあるディレクトリを書きましょう。  
OKを押せばFFMPEGの導入は完了です。  
  
![コマンドプロンプトFFMPEG](https://i.imgur.com/Y5ZUHfP.png)  
`ffmpeg -version`などとコマンドプロンプトに打って上のような感じのがかえってくれば導入成功してます。