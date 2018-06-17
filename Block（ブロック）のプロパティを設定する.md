## Hardness （硬さ）

ブロックの硬さは `setHardness(float hardness)` で指定します。

例） 5 を設定
```java
public class BlockAluminium extends Block {

    public BlockAluminium() {
        ...

        // 引数が float 型なので f をつける
        setHardness(5f);
    }
}
```

Minecraft のブロックの硬さは https://minecraft.gamepedia.com/Breaking#Blocks_by_hardness などにある。


### 壊せないようにする

ブロックを壊せないようにするには `setBlockUnbreakable()` を呼び出すか、硬さとして -1 を指定します。

例） 
```java
public class BlockAluminium extends Block {

    public BlockAluminium() {
        ...

        setBlockUnbreakable();
        // または
        setHardness(-1f);
    }
}
```

## Resistance （爆発耐性）

ブロックの爆発耐性は `setResistance(float resistance)` で指定します。

```java
public class BlockAluminium extends Block {

    public BlockAluminium() {
        ...

        // 引数が float 型なので f をつける
        setResistance(1f);
    }
}
```

Minecraft のブロックの爆発耐性は https://minecraft.gamepedia.com/Explosion#Blast_resistance などにある。


## LightLevel （発光量）

このブロックが出す光の量

## LightOpacity （光を遮る度合い）

Opacity = 不透明度

このブロックをによってどのくらい光を遮るか


## HarvestLevel （収穫レベル）

Harvest = 収穫

このブロックを収穫するのに必要なツールとレベルを設定する

```
Harvest level
Wood:    0
Stone:   1
Iron:    2
Diamond: 3
```

## サウンド

このブロック用の足音





