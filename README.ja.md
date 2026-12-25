# burstci/setup

[English](README.md) | 日本語

[burstci](https://github.com/burstci/burstci) の記録を GitHub Actions のキャッシュに置く action です。
テストを流す手順の前に 1 行足します。

```yaml
permissions:
  actions: write
  contents: read

steps:
  - uses: actions/checkout@v7
  - uses: burstci/setup@v1
  - ...
  - run: npx vitest run
```

テストを流す手順より前に置き、テストツールは `@burstci/vitest` などの burstci プラグインを入れた設定にします。
この action がするのは記録の保存と復元だけです。どのテストを流すかは burstci の設定の `mode` で決まり、条件は自由に決められます。たとえば main ブランチでは全部、それ以外では関係するテストだけを流すなら、こう書きます。

```ts
const mode = process.env.GITHUB_REF_NAME === "main" ? "all" : "select";

burstci({ mode });
```

`GITHUB_REF_NAME` は GitHub Actions が入れる値です。既定のブランチが別の名前なら `main` を置き換えます。

## 動き

キャッシュの扱いは、設定がどちらの mode を選んでも同じです。

- job の始めに、今のブランチの最新の記録を戻します。ブランチに無ければ main の記録を使います。
- 戻した後に同じブランチの古い記録を消し、job の終わりに今回の記録を残します。ブランチごと・job ごとに最新の 1 つだけが残ります。消すには `actions: write` が要ります (無い時は警告を出して残します)。
- キャッシュの鍵は job 名と matrix の番号で分けるので、job ごとに別の記録を持ちます。

## 入力

| 名前 | 既定 | 中身 |
| --- | --- | --- |
| `mode` | 空 (起きたことで決める) | output の `mode` を `select`・`all` に決めます。記録の扱いは変わりません |
| `key` | job 名と matrix の番号 | キャッシュの鍵の区別 |
| `token` | `github.token` | 古い記録を消す `actions: write` 付きの token |

## 出力

| 名前 | 中身 |
| --- | --- |
| `mode` | 使わなくても構いません。入力の `mode` の値。空なら PR・merge queue で `select`、それ以外で `all` |

## なぜ action なのか

GitHub Actions のキャッシュには action の中にだけ渡る値 (`ACTIONS_RUNTIME_TOKEN` など) が要り、`run:` の手順からは使えません。
そのためテストツールのプラグインだけでは記録を置けず、この 1 行が要ります。
