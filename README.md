The English version is below the text.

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

This is the source code for an FPS game made by some Japanese 7th grader who spent a few hours wrestling with AI.

It is insanely lightweight. It easily runs at 60fps even on notoriously low-spec potato PCs.

*Note: To play the game, extract the zip file, open the extracted folder in your terminal, and run the following command:*
```console
dotnet run -c Release -p:AllowUnsafeBlocks=true
```

Or, if typing a command every single time you launch it sounds like a pain, run this on Windows (PowerShell):
```powershell
dotnet publish -c Release -r win-x64 -p:AllowUnsafeBlocks=true -p:PublishSingleFile=false -o "\$HOME\Desktop\Publish"
```
Or on Linux:
```bash
dotnet publish -c Release -r linux-x64 -p:AllowUnsafeBlocks=true -p:PublishSingleFile=false -o ~/Desktop/Publish
```
After running it, please enjoy the grueling quest of hunting down the executable file inside the `Publish` folder generated on your desktop.
