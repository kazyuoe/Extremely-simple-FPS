これは、日本の中1の誰かさんがAIを使用して数時間格闘してできたFPSゲームのソースコードです。

めちゃくちゃ軽いです。GIGA School構想の低スペックで有名なカスPCでも余裕で60fpsです。

※ゲームを遊ぶ場合、zipを展開してから展開したフォルダをターミナルで開き以下のコマンドを実行します:
~~~dotnet.exe
dotnet run -c Release -p:AllowUnsafeBlocks=true
~~~

もしくは起動のたびにコマンドを打つのが面倒なら
~~~powershell
dotnet publish -c Release -r win-x64 -p:AllowUnsafeBlocks=true -p:PublishSingleFile=false -o "$HOME\Desktop\Publish"
~~~
Linuxなら
~~~bash
dotnet publish -c Release -r linux-x64 -p:AllowUnsafeBlocks=true -p:PublishSingleFile=false -o ~/Desktop/Publish
~~~
を実行後、デスクトップに出力されたPublishフォルダの中から実行ファイルを探す苦行を行ってください<br><br>
