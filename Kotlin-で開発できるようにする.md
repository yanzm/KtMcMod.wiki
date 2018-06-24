[MinecraftForge の Mod 開発環境をセットアップする](https://github.com/yanzm/KtMcMod/wiki/MinecraftForge-%E3%81%AE-Mod-%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%82%92%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%81%99%E3%82%8B) の続きである。

## プロジェクトに Kotlin の設定を追加する

[Tools] - [Kotlin] - [Configure Kotlin in Project] をクリックする。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-24_at_10_01_56.png" width=500>

All modules を選択して OK をクリックする。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-24_at_10_03_13.png" width=500>

提案が表示されたら OK, apply suggestion! をクリックする。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-24_at_10_07_44.png" width=800>


## Java ファイルを Kotlin ファイルに変換する

Project Window でモードを Android にする。（Android アプリを作るわけではないがファイルが見やすいため。モードの選択肢に Android が見当たらないときは Command + , で Preferences を開き、Plugins から Android Support Plugin を入れる。）

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-24_at_10_22_36.png" width=400>

ExampleMod をダブルクリックして開く。ExampleMode は Java のファイルで class として定義されているため水色の丸に C と書かれたマークがついている（C は class の C）。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-24_at_10_34_08.png" width=400>

Command + Option + Shift + k キーを同時に押す。

Convert Java to Kotlin ダイアログが表示された場合は OK をクリックする。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen%20Shot%202018-06-24%20at%2010.33.28.png" width=400>

ExampleMod が Kotlin に変換され、以下のようになっていれば OK。Kotlin の class になったので、水色の丸に C と書かれたマークの上に Kotlin のマークが付くようになった。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen%20Shot%202018-06-24%20at%2010.52.23.png" width=1000>

赤い波線はエラーがあることを表している。ここでは `MODID`, `NAME`, `VERSION` が定数になっていないためエラーになっている。
そこで以下のように `const` をつけてエラーを直す。赤い波線が消えれば OK。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-24_at_10_47_48.png" width=800>

