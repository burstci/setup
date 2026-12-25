# burstci/setup

[English](README.md) | 日本語

[burstci](https://github.com/burstci/burstci) の記録を GitHub Actions のキャッシュに置く action です。
テストを流す手順の前に 1 行足します。

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: burstci/setup@v1
  - ...
  - run: npx vitest run
    env:
      TEST_MODE: ${{ github.ref_name == 'main' && 'all' || 'select' }}
```

テストを流す手順より前に置き、テストツールは `@burstci/vitest` などの burstci プラグインを入れた設定にします。
この action がするのは記録の保存と復元だけです。どのテストを流すかは burstci の設定の `mode` で決まり、この例の設定は `TEST_MODE` から受け取ります。

```ts
const mode = process.env.TEST_MODE === "all" ? "all" : "select";

burstci({ mode });
```

どちらの値にするかは workflow が決めます。この例では main なら全部、それ以外 (PR・merge queue) なら関係するテストだけを流します。
変数名も条件も自由です。既定のブランチが別の名前なら `main` を置き換えます。
`pull_request_target` では `github.ref_name` に PR の取り込み先のブランチ名が入るので、main 向けの PR でも全部のテストを流します。

## 動き

キャッシュの扱いは、設定がどちらの mode を選んでも同じです。

- job の始めに、今のブランチの最新の記録を戻します。ブランチに無ければ main の記録を使います。
- 戻した後に、[権限があれば](#古い記録を消す-任意)同じブランチの古い記録を消し、job の終わりに今回の記録を残します。消せた時は、ブランチごと・job ごとに最新の 1 つだけが残ります。
- キャッシュの鍵は job 名と matrix の番号で分けるので、job ごとに別の記録を持ちます。

## 古い記録を消す (任意)

記録の保存と復元に `permissions` は要りません。
古い記録を消すには `actions: write` 付きの token が要ります。無い時は古い記録を残して警告を出すだけで、job は落ちません。
自動で消すには、workflow か job に次を足します。

```yaml
permissions:
  actions: write
  contents: read
```

`permissions` を書くと、書いていない権限はなくなります。そのため `actions/checkout` が使う `contents: read` も一緒に書きます。job が他の権限を使うなら、それも足してください。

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
