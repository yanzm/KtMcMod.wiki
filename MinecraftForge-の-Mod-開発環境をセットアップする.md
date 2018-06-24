[MinecraftForge とは](https://github.com/yanzm/KtMcMod/wiki/MinecraftForge#minecraftforge-%E3%81%A8%E3%81%AF)

（情報元は https://mcforge.readthedocs.io/en/latest/gettingstarted/ ）

## 1. MinecraftForge の Mdk をダウンロードする

http://files.minecraftforge.net/ に行き、Download Recommended の Mdk をクリックする

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_15_22_31.png" width=900>

広告が表示されるので、右上に SKIP ボタンが表示されるまで待つ。SKIP ボタンが表示されたらクリックする。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_15_34_40.png" width=900>

SKIP ボタンをクリックするとダウンロードが始まるのでその画面は閉じてよい。

forge-[version]-mdk.zip （[version] 部分はダウンロードしたバージョンによって異なる）のダウンロードが終わるまで待つ。


## 2. ダウンロード した Mdk を展開する

### 2-1. Terminal（ターミナル） を開く

<img width="74" alt="screen shot 2018-06-09 at 13 30 38" src="https://user-images.githubusercontent.com/455504/41187682-03a68ed2-6bea-11e8-8fdd-8bab7de01936.png">

Terminal の開き方がわからないときは [Terminal （ターミナル）](https://github.com/yanzm/KtMcMod/wiki/Terminal-%EF%BC%88%E3%82%BF%E3%83%BC%E3%83%9F%E3%83%8A%E3%83%AB%EF%BC%89) を読むこと。

### 2-2. ForgeModProject1 ディレクトリを作る

Home 直下に ForgeModProject1 ディレクトリを作成する。（ディレクトリが何かわからないときは [Directory（ディレクトリ）](https://github.com/yanzm/KtMcMod/wiki/Directory-%EF%BC%88%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%EF%BC%89) を読むこと。また、以下で出てくるコマンドついても書いてあるので読むこと。）

Terminal で以下のコマンドを入力して Enter を押す。（以後コマンドが出てきたときは入力して Enter を押すということ）

```sh
$ mkdir ~/ForgeModProject1
```

何も出力されなければ OK。（コマンドが間違っていたりしたらエラーが出力される）

ForgeModProject1 ディレクトリができているか確認するには

```sh
$ ls ~/
```

で ForgeModProject1 が表示されていれば OK。


### 2-3. ダウンロードした Mdk を ForgeModProject1 に展開する

cd コマンドで ForgeModProject1 ディレクトリに移動する。

```sh
$ cd ~/ForgeModProject1
```

unzip コマンドで zip ファイルを展開する。

（[version] 部分はダウンロードしたバージョンによって異なる）

```sh
$ unzip ~/Downloads/forge-[version]-mdk.zip
```

unzip は .zip ファイルを展開するコマンド。ダウンロードするファイルはサイズを小さくするために圧縮されている。zip で圧縮されているファイルは .zip という拡張子になっている。


### 2-4. 展開されたファイルを確認する

（~/ForgeModProject1 に移動している前提）

ls コマンドを実行して

* build.gradle
* gradlew.bat
* gradlew
* gradle

が表示されていれば OK。

```sh
$ ls
CREDITS-fml.txt
LICENSE-new.txt
MinecraftForge-Credits.txt
Paulscode IBXM Library License.txt
Paulscode SoundSystem CodecIBXM License.txt
README.txt
build.gradle
eclipse
forge-1.12.2-14.23.4.2705-changelog.txt
gradle
gradle.properties
gradlew
gradlew.bat
src
```


## 3. IntelliJ IDEA で開発できるようにする

（IntelliJ IDEA をまだインストールしていない場合は [IntelliJ IDEA](https://github.com/yanzm/KtMcMod/wiki/IntelliJ-IDEA) を読んでインストールする。）

<img width="123" alt="screen shot 2018-06-09 at 16 36 07" src="https://user-images.githubusercontent.com/455504/41189071-3c6779c0-6c03-11e8-8595-ded7de29349b.png">

IntelliJ IDEA を開き、Import Project をクリックする。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_20_16_08.png" width=500>

ForgeModProject1 を選択し、Open をクリックする。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_20_26_24.png" width=600>

Gradle を選択して Next をクリックする。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_20_26_56.png" width=600>

Finish をクリックする。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_20_27_06.png" width=600>

Build: Sync が終わるまで待つ。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen%20Shot%202018-06-24%20at%209.14.28.png" width=400>

左下のボタンで Tool Window を表示し、Terminal クリックする。（Terminal がないときは 「[IntelliJ IDEA に Terminal Plugin を入れる](https://github.com/yanzm/KtMcMod/wiki/Terminal-%EF%BC%88%E3%82%BF%E3%83%BC%E3%83%9F%E3%83%8A%E3%83%AB%EF%BC%89#intellij-idea-%E3%81%AB-terminal-plugin-%E3%82%92%E5%85%A5%E3%82%8C%E3%82%8B) 」を読んで Plugin を入れる）

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_23_33_28.png" width=300>

Terminal で以下のコマンドを実行する。終了するまでしばらくかかるので待つ。終了したときに BUILD SUCCESSFUL と表示されていれば OK。

```sh
$ ./gradlew setupDecompWorkspace
```

次に以下のコマンドを実行する。終了するまでしばらくかかるので待つ。終了したときに BUILD SUCCESSFUL と表示されていれば OK。

```sh
$ ./gradlew genIntellijRuns
```

右上の Gradle をクリックして Gradle projects Window を開き、左上の水色矢印の Refresh アイコンをクリックする。しばらく時間がかかるので、再び水色矢印アイコンが押せるようになるまで待つ。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_23_39_21.png" width=400>

右上の Run/Debug Configurations に Minecraft Client をセットする。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_23_46_38.png" width=400>

実行ボタンをクリックする。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen_Shot_2018-06-23_at_23_50_28.png" width=400>

Minecraft が起動し、Mods に Example Mod があれば OK。

<img src="https://github.com/yanzm/KtMcMod/blob/master/images/Screen%20Shot%202018-06-23%20at%2023.51.31.png" width=600>





