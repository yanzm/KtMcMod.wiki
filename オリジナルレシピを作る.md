ここでは、Minecraft に元々あるアイテムを使ったオリジナルのレシピを作る。



## レシピ JSON ファイルを配置するディレクトリを作る

レシピの JSON ファイル は `"resoures/assets/<modid>/recipes/"` ディレクトリに配置する。

Terminal を開いて、以下のコマンドを実行する（`<modid>` には @Mod の modid に指定している文字列が入る）。

```
$ mkdir -p src/main/resources/assets/<modid>/recipes/ 
```

## カカオ豆からケーキを作れるようにする

先ほど作った recipes ディレクトリの中に以下の `cocoa_to_cake.json` ファイルを作る。

（ヒント : Command + n）

cocoa_to_cake.json
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    " # ",
    " # ",
    " # "
  ],
  "key": {
    "#": {
      "item": "minecraft:dye",
      "data": 3
    }
  },
  "result": {
    "item": "minecraft:cake"
  }
}
```

材料の配置パターンがあるレシビの場合 type に "minecraft:crafting_shaped" を指定する。

pattern で材料の配置パターンを指定する。この場合、真ん中の縦にカカオ豆を3つ並べることを指定している。

カカオ豆は染料なので id は "minecraft:dye" （dye は染料）。カカオ豆は染料の中で番号が 3 なので data に 3 を指定する。
https://minecraft.gamepedia.com/Cocoa_Beans#Data_values

ケーキの id は "minecraft:cake"
https://minecraft.gamepedia.com/Cake#ID


