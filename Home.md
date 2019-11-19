# v2.2.0以降の方へ
## [ガシャデータベースダウンロード](https://www.dropbox.com/sh/dph3omqrb0mn1y2/AAARp4G9iI6PaqmAYYGrW17xa?dl=0) 

## [ガシャデータベースの内容](https://github.com/hiromin0627/discord-mlg/wiki/ガシャデータベースの内容)

# 動作環境
- Python 3.7以降
- discord.py **v1.2.5**以降
- ffmpegを使用
- これらが動けば、OS環境は問いません
  - Windows 10 1903、CentOS 8上で動作確認済み

# 導入方法
1. Python 3.7以降を導入してください。
1. 最新版のdiscord.py（v1.2.4以降）をインストールしてください。
1. ffmpegを導入し、PATHも通してください。
1. Discordのデベロッパーサイトからトークンを入手してください。
1. Discordのデベロッパーサイトにて招待リンクを作成し、使用予定のサーバーに導入してください（管理者権限持つのが一番楽）。
1. discord-mlgのconfig.iniにトークンとテキストチャンネルID（ガシャ結果ログ出力用）を入力してください。
    1. BGMも使う場合は、トークン（BGMボット用）とテキストチャンネルID（Bot同士の会話用）を用意、入力してください。
1. main.pyをPythonで起動します（Windowsだったらrun.batファイルを使用できます）。
    1. BGMを使用するならば、bgm.pyを起動します（Windowsならrun_bgm.batが使用できます）。
1. 素敵なガシャライフを！

# お知らせ
Discordのボイスチャンネルとリアクションの仕様変更により、**discord.py 1.2.4以前では動かなくなりました**。　　
discord.pyの更新をすることによって今まで通り動作します。

# その他リンク
- [バージョン履歴](https://github.com/hiromin0627/discord-mlg/wiki/バージョン履歴)
- [Slowestroll（ひろみんブログ）](http://blog.hiromin.xyz)
- [アイドルマスターミリオンライブシアターデイズ公式ツイッター](https://twitter.com/imasml_theater)
- [韓国版アイドルマスターミリオンライブシアターデイズ公式ツイッター](https://twitter.com/imasmltd_kr)
- [中国語繁体字版アイドルマスターミリオンライブシアターデイズ公式FaceBook](https://www.facebook.com/idolmastermlTD.ch/)
- カード情報参考サイト[Fantasia | matsurihi.me](https://mltd.matsurihi.me/)
- カード情報参考・画像サイト[アイドルマスター ミリオンライブ！ シアターデイズDB【ミリシタDB】](https://imas.gamedbs.jp/mlth/)