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
  - id: burstci
    uses: burstci/setup@v1
  - ...
  - run: npx vitest run
    env:
      XXX: ${{ steps.burstci.outputs.mode }}
```

テストを流す手順より前に置き、テストツールは `@burstci/vitest` などの burstci プラグインを入れた設定にします。
この action は環境変数を設定しません。output の `mode` を、設定が読む名前でテストに渡します (例: `burstci({ mode: process.env.XXX === "all" ? "all" : "select" })`)。変数名は自由です (burstci は読みません)。

## 動き

| 起きたこと | mode | テスト |
| --- | --- | --- |
| PR・merge queue | `select` | 変更に関係するテストだけを流します |
| それ以外 (main への push など) | `all` | 全部のテストを流して記録を取ります |

キャッシュの扱いはどちらの mode も同じです。

- job の始めに、今のブランチの最新の記録を戻します。ブランチに無ければ main の記録を使います。
- 戻した後に同じブランチの古い記録を消し、job の終わりに今回の記録を残します。ブランチごと・job ごとに最新の 1 つだけが残ります。消すには `actions: write` が要ります (無い時は警告を出して残します)。
- キャッシュの鍵は job 名と matrix の番号で分けるので、job ごとに別の記録を持ちます。

## 入力

| 名前 | 既定 | 中身 |
| --- | --- | --- |
| `mode` | 空 (上の表のとおり起きたことで決める) | `select`・`all` |
| `key` | job 名と matrix の番号 | キャッシュの鍵の区別 |
| `token` | `github.token` | 古い記録を消す `actions: write` 付きの token |

## 出力

| 名前 | 中身 |
| --- | --- |
| `mode` | 決まった動き (`select`・`all`) |

## なぜ action なのか

GitHub Actions のキャッシュには action の中にだけ渡る値 (`ACTIONS_RUNTIME_TOKEN` など) が要り、`run:` の手順からは使えません。
そのためテストツールのプラグインだけでは記録を置けず、この 1 行が要ります。
