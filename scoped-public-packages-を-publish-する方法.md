[](https://docs.npmjs.com/creating-and-publishing-scoped-public-packages)

[npmで名前空間を持ったモジュールを公開する方法(scoped modules) | Web Scratch](https://efcl.info/2015/04/30/npm-namespace/)

```json
"publishConfig": {
  "access": "public"
}
```

via: [No docs on how to publish public scoped packages · Issue #914 · lerna/lerna](https://github.com/lerna/lerna/issues/914#issuecomment-318497928)

> If you want to publish a package on npm using the name @npmtestscope/firstpackage, you need to make sure that the namespace @npmtestscope exists on npm. To create that namespace, you need to create an organization on npm with the name npmtestscope.

via: [node.js - How to publish NPM Scoped Packages / NPM scope not found? - Stack Overflow](https://stackoverflow.com/questions/43824012/how-to-publish-npm-scoped-packages-npm-scope-not-found)

```bash
$ lerna publish
info cli using local version of lerna
lerna notice cli v3.8.5
lerna info current version 1.0.5
lerna info Looking for changed packages since v1.0.5
? Select a new version (currently 1.0.5) Patch (1.0.6)

Changes:
 - @lemon-sour/cli: 1.0.5 => 1.0.6
 - lemon-sour: 1.0.5 => 1.0.6

? Are you sure you want to publish these packages? Yes
lerna info git Pushing tags...
lerna info publish Publishing packages to npm...
lerna info Verifying npm credentials
lerna http fetch GET 200 https://registry.npmjs.org/-/npm/v1/user 1054ms
lerna http fetch GET 200 https://registry.npmjs.org/-/org/hisasann/package?format=cli 239ms
lerna success published @lemon-sour/cli 1.0.6
lerna notice
lerna notice package: @lemon-sour/cli@1.0.6
lerna notice === Tarball Contents ===
lerna notice 746B  package.json
lerna notice 1.1kB LICENSE
lerna notice 102B  README.md
lerna notice 69B   lib/cli.js
lerna notice === Tarball Details ===
lerna notice name:          @lemon-sour/cli
lerna notice version:       1.0.6
lerna notice filename:      lemon-sour-cli-1.0.6.tgz
lerna notice package size:  1.3 kB
lerna notice unpacked size: 2.0 kB
lerna notice shasum:        570b4ea7e37ccb0da970c31e2edf5cc81a4dc14a
lerna notice integrity:     sha512-bjt1JAXaEyaLf[...]uNjRt+Bt3CxLg==
lerna notice total files:   4
lerna notice
lerna http fetch PUT 200 https://registry.npmjs.org/@lemon-sour%2fcli 3679ms
lerna success published lemon-sour 1.0.6
lerna notice
lerna notice package: lemon-sour@1.0.6
lerna notice === Tarball Contents ===
lerna notice 804B  package.json
lerna notice 1.1kB LICENSE
lerna notice 122B  README.md
lerna notice 97B   lib/lemon-sour.js
lerna notice === Tarball Details ===
lerna notice name:          lemon-sour
lerna notice version:       1.0.6
lerna notice filename:      lemon-sour-1.0.6.tgz
lerna notice package size:  1.3 kB
lerna notice unpacked size: 2.1 kB
lerna notice shasum:        8d67f7209618790b962e5bd12026b95dce80e78d
lerna notice integrity:     sha512-8mmCzNVnmZOXY[...]TMTiYDFE4j1ug==
lerna notice total files:   4
lerna notice
lerna http fetch PUT 200 https://registry.npmjs.org/lemon-sour 6371ms
Successfully published:
 - @lemon-sour/cli@1.0.6
 - lemon-sour@1.0.6
lerna success published 2 packages
```