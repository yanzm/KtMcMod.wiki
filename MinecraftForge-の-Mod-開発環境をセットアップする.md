[MinecraftForge とは](https://github.com/yanzm/KtMcMod/wiki/MinecraftForge#minecraftforge-%E3%81%A8%E3%81%AF)

（情報元は https://mcforge.readthedocs.io/en/latest/gettingstarted/ ）

## 1. MinecraftForge の Mdk をダウンロードする

http://files.minecraftforge.net/ に行き、Download Recommended の Mdk をクリックする

![](https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_15_22_31.png)

広告が表示されるので、右上に SKIP ボタンが表示されるまで待つ。SKIP ボタンが表示されたらクリックする。

![](https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_15_34_40.png)

forge-[version]-mdk.zip （[version] 部分はダウンロードしたバージョンによって異なる）のダウンロードが終わるまで待つ。


## 2. ダウンロード した Mdk を展開する

### 2-1. Terminal（ターミナル） を開く

<img width="74" alt="screen shot 2018-06-09 at 13 30 38" src="https://user-images.githubusercontent.com/455504/41187682-03a68ed2-6bea-11e8-8fdd-8bab7de01936.png">

Terminal の開き方がわからないときは [Terminal （ターミナル）](https://github.com/yanzm/KtMcMod/wiki/Terminal-%EF%BC%88%E3%82%BF%E3%83%BC%E3%83%9F%E3%83%8A%E3%83%AB%EF%BC%89) を読むこと。

### 2-2. ForgeModProjects ディレクトリを作る

Home 直下に ForgeModProjects ディレクトリを作成する。（ディレクトリが何かわからないときは [Directory（ディレクトリ）](https://github.com/yanzm/KtMcMod/wiki/Directory-%EF%BC%88%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%EF%BC%89) を読むこと）

Terminal で以下のコマンドを入力して Enter を押す。（以後コマンドが出てきたときは入力して Enter を押すということ）

```sh
$ mkdir ~/ForgeModProjects
```

### 2-3. ダウンロードした Mdk を ForgeModProjects に展開する

（[version] 部分はダウンロードしたバージョンによって異なる）

```sh
$ cd ~/ForgeModProjects
$ unzip ~/Downloads/forge-[version]-mdk.zip
```


Terminal で以下のコマンドを入力して enter

```sh
$ mkdir ~/Desktop/my_forge
```

何も出力されなければ OK （コマンドが間違っていたりしたらエラーが出力される）

mkdir はディレクトリを作るコマンド（mkdir = make directory, directory = ディレクトリ）

#### 2-3. ~/Desktop/my_forge/ に移動する

以下のコマンドを実行する（コマンドを入力して enter を押すこと）

```sh
$ cd ~/Desktop/my_forge/
```

cd はディレクトリを移動するコマンド（cd = change directory）

#### 2-4. ダウンロードしたファイルコピーする

```sh
$ cp ~/Downloads/forge-1.12.2-14.23.4.2705-mdk.zip .
```

forge と -mdk.zip の間の数字はダウンロードしたバージョンによって変わるので、上の数字と同じでなくても大丈夫

最後の . は今いる場所（~/Desktop/my_forge/）を表す

cp はファイルをコピーするコマンド（cp = copy）
```
cp [コピー元のファイル] [コピー先のディレクトリ]
```

### 3. ダウンロードしたファイルを解凍する

#### 3-1.  ダウンロードしたファイルがあることを確認する

ls して出力の中に forge-1.12.2-14.23.4.2705-mdk.zip があれば OK

```
$ ls
```

ls は今いるところのファイルやディレクトリの一覧を表示するコマンド（ls = list）


#### 3-2. ダウンロードしたファイルを解凍する

```
$ unzip forge-1.12.2-14.23.4.2705-mdk.zip
```

unzip は .zip ファイルを解凍するコマンド

ダウンロードするファイルはサイズを小さくするために圧縮されている
zip で圧縮されているファイルは .zip という拡張子になっている

### 4. mdk の中身を確認する

ls で以下のファイルがあることを確認する

```
$ ls
```

* build.gradle
* gradlew.bat
* gradlew
* gradle


### 5. サンプルの mod を build（ビルド）する

#### 5-1. 以下のコマンドを実行して mod の jar（ジャー）ファイルをビルドする

```
$ ./gradlew build
```

（build は作るという意味）

作成に成功すると `[archivesBaseName]-[version].jar` 形式のファイルが build/libs/ にできる

#### 5-2. 作られた jar ファイルを確認する

```
$ ls build/libs/
```

.jar ファイルがあれば OK

作った jar ファイルを minecraft で使うには forge の mods/ ディレクトリにコピーする

```
$ cp build/libs/modid-1.0.jar ~/Desktop/forge1.12/mods/
```


### 6. サンプルの mod をテスト実行する

次のコマンドを実行する

```
./gradlew runClient
```

Minecraft が起動して、ターミナルに

```
[main/INFO]: DIRT BLOCK >> minecraft:dirt
```

が出力されていれば OK

終了するときはターミナルで Ctrl + c （control キーを押しながら c キーを押す）

