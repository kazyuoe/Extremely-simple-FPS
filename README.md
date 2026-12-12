<p align="center">
  <img src="https://github.com/user-attachments/assets/d5b3624e-c468-4cf8-8abe-7f3f381e92b0" width="48%" alt="Gameplay Screenshot" />
  <img src="https://github.com/user-attachments/assets/7ea89a62-6285-4454-8965-169af226d6ce" width="48%" alt="Respawn Screen" />
</p>

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4)

[![License: Beerware](https://img.shields.io/badge/License-Beerware-yellow.svg)](./LICENSE)

## 概要
全員敵です

撃ち合ってください
## 操作方法
W・A・S・Dキーで移動

マウスで視点移動

Spaceキーでジャンプ

左クリックで射撃・右クリックでADS

Fキーでスクショをクリップボードにコピー

死亡後矢印キーでスポーン地点選択・死亡3秒後Enter/Spaceで確定・リスポーン

Hキーを1.2秒以内に3回押下でBot消滅・復帰
## アイテム
落ちているなんか水色のやつ(語彙力)はシールド

白に緑の模様があるやつ;医療キット(両方とも拾うことで効果を発揮)

水色のデケェ円:ジャンプパッド(乗ってね)

黄と黒の普通の円:武器が落ちている(たまにない)

その他なんかちっせぇやつ:弾薬
## その他・プレイ方法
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
