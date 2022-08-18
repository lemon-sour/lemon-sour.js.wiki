## npm に公開

```bash
$ git tag -a v1.0.0 -m "My first version v1.0.0"
$ git tag  # tag を確認
$ git push origin tags/v1.0.0
$ npm publish --access=public ./  # --access=public がないと名前付きスコープのモジュールをpublishできない

```

## patch のバージョンのアップ

```bash
$ npm version patch              # <- v1.0.0 からv1.0.1 にアップ
v1.0.1
$ git tag                        # <- git のtag も自動的に作成される
v1.0.0
v1.0.1
$ git push origin tags/v1.0.1    # <- ただし、git push まではやってくれないので、必要に応じて自分でgit push ...
$ npm publish ./                 # <- npm で公開
```

via: [初めてのnpm パッケージ公開 - Qiita](https://qiita.com/TsutomuNakamura/items/f943e0490d509f128ae2#npm-%E3%81%AB%E5%85%AC%E9%96%8B)