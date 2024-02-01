<details open><summary><h1>日本語</h1></summary>

バグ報告はDiscordサーバーで受け付けています  
以下の手順に従ってチケットを作成し，必要な情報を記載してください  
バグの内容を把握しなければ修正できないため，バグが発生した際には積極的に報告をお願いします

## バグ報告の手順

1.  参加していない場合は[Discordサーバーに参加](https://discord.gg/Et9RbMs6Y6)する
1.  **#報告済みのバグ・よくあるお問い合わせなど**チャンネルを確認する  
    「報告不要」とあるものに該当する場合は報告を行う必要はありません
1.  ログファイルを用意する  
    **ホストのログファイルは必ず添付してください**  
    ホスト以外にもMod導入済みの人がいる場合，可能であれば他のMod導入者のログファイルも添付してください  
    何らかの理由でログファイルを紛失してしまった場合はチケットにその旨を記載してください
    - バグ発生後，AmongUsを**終了せず**，以下のいずれかの操作を行うとデスクトップに`TownOfHost-v...`のような形式のファイル名でログファイルが出力されます
      - `LCtrl`+`F1`を押す
      - ゲーム内チャットに`/dump`と送信する
      - 歯車マークの設定内「TOHの設定」から「ログを出力」をクリックする
    - AmongUsを終了してしまった場合，AmongUsを**絶対に起動せず**，TOHがインストールされているAmongUsフォルダの`BepInEx`フォルダ内にある`LogOutput`からはじまる名前のファイルをどこかにコピーしておいてください  
      **<u>AmongUsを起動するとログファイルが消失してしまい，復元できません．ログファイルの保全を行うまでAmongUsを起動しないでください！</u>**
    <!-- AmongUsを終了してしまった場合，AmongUsを**絶対に起動せず**，`Win`+`R`を押すと現れる下の画像のような画面に`%TOWN_OF_HOST_DIR_ROOT%/BepInEx`と入力してOKを押し，開かれたフォルダにある`LogOutput`からはじまる名前のログファイルをどこかにコピーしておいてください  
      ![image](https://github.com/tukasa0001/TownOfHost/assets/86903430/eef0365d-ed07-4788-99d1-6f50466d518d)-->
1.  Discordの **#ticket** チャンネルからバグ報告チケットを作成する
1.  作成したチケットに以下の情報を送信する
    - ログファイル
    - 発生時の状況の可能な限り詳細な説明
    - (あれば)発生時のスクリーンショットや動画キャプチャ，配信アーカイブなど
    - その他の追加情報

チケット内で開発者から追加で質問等をすることがあるので，チケットが解決するまでは確認できるようにしておいてください

## 注意点

- ログ内の該当箇所がわかる場合でも，ログファイルの一部を切り取るのではなく，元のまま添付してください．一部を切り取ると必要な情報が欠けてしまうことがあります

</details>

----

<details open><summary><h1>English</h1></summary>

We are receiving bug reports on our Discord.  
Please create a bug ticket following these steps.

## Steps

1.  [Join our discord](https://discord.gg/Et9RbMs6Y6) if not joined yet.
1.  Check **reported-bugs** forum.  
    If your bug matches those listed as "no report needed", you do not need to report it.
1.  Prepare log files.  
    **The host's log file must be attached.**  
    If there are other modded players besides the host, if possible, please attach their log files too.  
    If you lost your log file for some reason, please let us know in the ticket.
    - After the bug occurs, do any of the following operations **WITHOUT QUITTING AMONGUS**, and a log file is output on your desktop with a name in the format `TownOfHost-v...`. 
      - `LCtrl`+`F1`
      - Send `/dump` to in-game chat
      - In the gear mark options menu, click on "TOH Options" and then "Output Log".
    - If you have quit AmongUs, **NEVER start AmongUs**, and keep somewhere else the file named starting with `LogOutput` in the `BepInEx` folder of the AmongUs folder where TOH is installed.  
      **<u>If you start AmongUs, the log will be LOST permanently and canNOT be restored. Do NOT start AmongUs until you are sure that your log file has been kept safe!</u>**
    <!-- If you have quit AmongUs, **NEVER start AmongUs**, press `Win`+`R`, enter `%TOWN_OF_HOST_DIR_ROOT%/BepInEx`, hit OK, and keep somewhere else the file named starting with `LogOutput`. 
      ![image](https://github.com/tukasa0001/TownOfHost/assets/86903430/eef0365d-ed07-4788-99d1-6f50466d518d)-->
1.  Create a bug ticket from the Discord **#ticket** channel.
1.  Send the following informations in your ticket:
    - log file(s)
    - a detailed description of the situation when your issue occurred
    - (if you have) screenshots, video captures, streaming archives, etc.
    - more additional informations

Developers may ask additional questions in the ticket, please keep the ticket accessible until it is resolved!

## Note

- Keep the log file original, do not trim it. Trimming can cause loss of important information.

</details>
