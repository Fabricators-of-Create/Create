# フォーク版の配布JAR

ファイル名: `[Fabric1.20.1]Create-<Create本体のバージョン>-v.<フォーク版バージョン>.jar`

例（すべて書式例で、実際のリリース番号ではない）:

- 開発版: `[Fabric1.20.1]Create-6.0.8.1-v.0.1.2.a-beta.jar`
- 正式版: `[Fabric1.20.1]Create-6.0.8.1-v.1.0.0.a.jar`

## バージョンの決め方

| 要素 | ルール |
| --- | --- |
| 親 | 開発中は `0`。最初の正式版で `1` にする。 |
| メジャー | 大きな変更が入ったときに上げる。 |
| マイナー | 同じメジャーの中で修正・小さな更新を加えたときに上げる。 |
| 文字 | 通常は `a`。その番号で予定した変更が反映されていなかった場合や、ビルド失敗によるやり直し時に `b`、`c` と進める。メジャーかマイナーを上げたら `a` に戻す。 |
| 状態 | 親が `0` のときだけ `-alpha`、`-beta`、`-prelease` のいずれかを付ける。正式版では付けない。 |

## ビルド

```sh
./gradlew build -PforkVersion=0.1.2.a-beta
```

`build/libs/` の配布用 `remapJar` だけが指定名になる。`-PforkVersion` を省略した場合は従来の名前を使う。
この設定は JAR 内の Mod ID・バージョンや開発用 JAR の名前を変更しない。

GitHub Releases はアセット名に含まれる一部の記号を変更することがある。角括弧を含む名前を厳密に保持したい場合は、JAR を ZIP に入れて添付する。[GitHubの仕様](https://docs.github.com/en/rest/releases/assets#upload-a-release-asset)
