# ppoino-cars

<img style="width: 100%;" src="https://github.com/y-yosuke/ppoino-cars/assets/3119480/5ec43e96-f4ab-4a26-9f49-c0757fb65aeb">

## CAD データを部品ごとに編集する

このリポジトリでは、例えばリアウイングの検討用モデルが拡張子だけが異なる `.3dm` と `.igs` で公開されています。新しい作業ディレクトリで次のようにすると、ほかの車種のモデルをダウンロードせずに、この組だけを取り出せます。

```sh
git clone --depth 1 --filter=blob:none --sparse https://github.com/y-yosuke/ppoino-cars.git
git -C ppoino-cars sparse-checkout set models/formula-ppoino
```

車体を部位別に分けた STEP データは [formula-ppoino の models](https://github.com/y-yosuke/formula-ppoino/tree/master/models) にあります。例えばノーズコーンと周辺の参照データだけを取得する場合は、次のようにファイルを指定します。

```sh
git clone --depth 1 --filter=blob:none --sparse https://github.com/y-yosuke/formula-ppoino.git
git -C formula-ppoino sparse-checkout set --no-cone '/README.md' '/models/fp_nose_cone_assy.stp' '/models/fp_environment.stp'
```

部品の変更を共有するときの確認例です。

1. 編集するファイル名と作業範囲を Issue で共有し、同じ部品の同時編集を避けます。
2. 元のモデルと単位・原点をそろえて部品ごとに書き出し、再度読み込んで取り付け位置と面のトリムを確認します。
3. リポジトリのルートで `git status --short -- models/` を実行し、意図したファイルだけが変更されているか確認します。
4. プルリクエストに同じ視点から見た変更前後の画像を添えると、ファイルの差分だけでは分かりにくい形状の変更も確認できます。

## License
- [Creative Commons 4.0 (BY)](https://creativecommons.org/licenses/by/4.0/)

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.
