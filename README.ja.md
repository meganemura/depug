# depug

[![npm version](https://img.shields.io/npm/v/@meganemura/depug?logo=npm)](https://www.npmjs.com/package/@meganemura/depug)

depug は TypeScript のテストが失敗したとき、コーディングエージェントが読める形で調査に必要な情報を記録します。
実行時に何が起きたかを、実測に基づいて確認できます。

通常、エージェントは失敗したテストを調べる際に周辺のコードから値を推測します。
depug は計測処理を組み込んでテストを再実行し、実際の値を報告します。

vitest と Node 標準のテストランナーに対応しています。
開発には Node v26.7.0、vitest 4.1.11、typescript 6.0.3 を使用しました。

## インストール

```sh
npm install --save-dev @meganemura/depug
```

depug は専用の `typescript` を同梱しているため、プロジェクト側でバージョンを合わせたり変更したりする必要はありません。

バージョンを固定している場合は、更新先のバージョンを明示します。
`npm install @meganemura/depug` や `npm update` は固定した条件が満たされていると判断し、何も変更せずに 0 で終了します。
最新版との差は `npm outdated` で確認できます。

```sh
npm install --save-dev --save-exact @meganemura/depug@latest
```

ソースから使う場合は `npm install && npm run build` を実行し、依存先にそのディレクトリを指定します。

vitest の設定には次のレポーターを追加するだけです。

```ts
import { defineConfig } from "vitest/config";
import DepugReporter from "@meganemura/depug/reporter";

export default defineConfig({
  test: {
    reporters: ["default", new DepugReporter()],
  },
});
```

以下のサブコマンドには追加の設定が不要です。
各コマンドが既存の設定をもとに専用の設定ファイルを生成し、テストを 1 件実行した後に削除します。

## 失敗時の出力から調査を始める

テストが失敗すると次の 2 行が表示されます。

```text
depug evidence: /abs/path/tmp/depug/run-20260903-010701-94176/001-expandipv6-should-result-be-valid.json (the value's source already returned; rerun to reach it)
depug rerun: npx vitest run "src/utils/ipaddr.test.ts" -t "^expandIPv6 Should result be valid$"
```

括弧内のメッセージから、ファイルだけで原因を調べられるかどうかがわかります。

- **the failing call is in these frames** は、誤った値を生成したコードがまだスタックに残っていることを示します。
  ファイルを確認してください。
- **the value's source already returned; rerun to reach it** は、値を生成した関数がすでに処理を終えたことを示します。
  この実行でどれだけ深くスタックを記録しても見つからないので、サブコマンドで再実行します。

あるプロジェクトの履歴に残る実際の失敗 155 件のうち、94.2% が後者でした。
以下の機能はこの場合に使います。

depug が再実行コマンドを自動で起動することはありません。
サブコマンドを呼んだときだけプロセスを起動するので、全件成功した場合に再実行の負荷はかかりません。

## サブコマンド

失敗時に表示されたコマンドの前に、使いたいサブコマンドを付けます。

```sh
depug frames    -- npx vitest run "src/utils/ipaddr.test.ts" -t "^expandIPv6 Should result be valid$"
depug preflight -- ...
depug probe "src/utils/ipaddr.ts:expandIPv6@13:14"    -- ...
depug flt   "src/utils/ipaddr.ts:expandIPv6@13:14#7"  -- ...
depug exec  "src/app.ts:sumUntil@18:17#1" --line 21 --statement "total = 100" -- ...
```

### frames でテストが呼び出した関数を調べる

```text
depug frames: tmp/depug/frames-P8OxUK/frames-3222.jsonl
depug calls: 15
```

関数に入ると `call`、抜けると `return` を、関数 ID 付きの JSONL レコードとしてイベントごとに 1 行ずつ記録します。
実行回数を知るには対象の関数の `call` を数えます。
[同梱スキル](skills/depug/SKILL.md)と[記録形式の仕様](docs/evidence-schema.md)に、コマンドと、ID を含む行を数えるだけでは実行回数にならない理由を記載しています。

行番号しかわからない場合は `--at` で関数 ID に変換できます。

```sh
depug frames --at src/utils/url.ts:208 -- npx vitest run ...
```

```text
depug at src/utils/url.ts:208, innermost first:
  src/utils/url.ts:parse@201:12#1
  src/utils/url.ts:hc@151:14#1
```

その行が参照するローカル変数を持つ最も内側の関数から順に表示します。
表示対象は実行時に記録された呼び出しだけです。

#### アプリケーションの計測範囲

`frames` と `preflight` は指定した 1 つ以上のディレクトリ配下だけをアプリケーションとして計測します。
既定は `src/` です。
別の場所にコードがある場合は `package.json` に一度指定しておきます。

```json
{ "depug": { "include": ["cli", "viewer/lib"] } }
```

コマンドラインの `--include <path>` で設定を上書きできます。
複数指定も可能です。
テストファイルは場所にかかわらず計測しないので、観測したい関数は対象範囲内のテスト以外のファイルに置いてください。

インデックスが空の場合は、各ディレクトリの計測対象ファイル数、範囲の設定元、テストファイルが範囲外かどうかが注記に表示されます。

```text
depug calls: 0
depug note: no application calls were recorded
depug note: src/ holds 61 file(s) depug would instrument (--include from the default)
depug note: the test's own file tests/probe.test.ts is outside that set, and a test file is never instrumented; a function to watch has to live under --include
```

計測対象が 0 件かどうかを見れば、パスの誤りと、テストが対象の関数を何も呼ばなかった場合を区別できます。

### preflight で呼び出し番号が安定しているか確認する

```text
depug preflight: deterministic (app calls: 214)
```

他のサブコマンドはテスト内の呼び出し番号で対象を指定します。
実行ごとに番号が変わると別の呼び出しを指すため、先にこの確認を行います。
あるプロジェクトの 53 ファイルにわたる 80 テストで計測したところ、全件で 2 回目も同じ結果になりました。

### probe で関数の引数と戻り値を調べる

```text
src/utils/ipaddr.ts:expandIPv6@13:14  calls: 7, threw: 0
  ipV6: "1::1", "::1", "2001:2::", "2001:0:0:db8::1", "::ffff:127.0.0.1", "::ffff:0.0.0.1"
  returns: ..., "0000:0000:0000:0000:0000:ffff:7f00:0001", "0000:0000:0000:0000:0000:0000:ffff:0001"
  observed: string
  declared: string
```

関数が何度も実行され、どの呼び出しで問題が起きたかわからない場合に使います。
呼び出しごとに引数と戻り値を並べて表示します。

**実際の値**と**宣言された型**も比較できます。

```text
  observed: {id: string, email: undefined (3 / 5 calls) | string (2 / 5 calls)}
  declared: {email: string, id: number}
  mismatch: id was string, declared number (5 of 5 calls)
  mismatch: email was absent, declared string (3 of 5 calls)
```

この出力は全件成功したテストスイートのものです。
`JSON.parse`、`as` による型アサーション、`process.env`、`any` 型の引数はいずれも値を検査せずに通します。
型注釈で保証できない部分で何が渡ったかは、実行して初めてわかります。

### flt で呼び出しのどこで値が変わったか調べる

```text
call  locals: {"ipV6": "::ffff:0.0.0.1"}
line  14  new:     {"sections": ["", "", "ffff", "0.0.0.1"]}
line  16  changed: {"sections": {"old": ["", "", "ffff", "0.0.0.1"], "new": ["", "", "ffff", "1"]}}
```

原因は 16 行目です。
埋め込まれた IPv4 アドレスが 2 グループに分かれず、1 グループにまとめられています。

別の呼び出しや `new Promise((resolve) => {...})` を返すアロー関数など、本体が単一の式の場合は追跡できる文がありません。
その場合は内部で行われた呼び出しを、次の `flt` に渡せる完全な ID で示します。
呼び出しがなく関数を返した場合は、内部で宣言した関数の呼び出しを示します。
`--index` があれば指定の frames インデックスを読み、なければテストをもう一度実行して作成します。

各文の実行後に書き込むので、記録は完了順に並びます。
ソース上の位置は `line` を確認してください。
ループは最初と最後の反復を残し、途中は回数を示すマーカーにまとめます。

### rerun で制限時間を設けて再実行する

失敗時に表示される再実行コマンドには、すでに `rerun` が含まれています。

```sh
npx depug rerun -- npx vitest run "test/user.test.ts" -t "^parses a user$"
```

コマンドを実行し、時間内に戻らなければ停止します。
既定は 120 秒で、`--timeout <s>` で変更できます。

テストが応答しなくなると CPU コアを 1 つ占有したままになり、どちらのランナーも停止させられません。
`--test-timeout` のタイマーも、ブロックされたワーカーのイベントループで動くため機能しません。
あるマシンでは表示されたコマンドによる再実行が 3 件、平均負荷 4〜5 のまま 8〜12 日間続いた例があります。
そこで、イベントループが動いているランナー側にシグナルを送って停止させます。

再実行を伴うサブコマンドには独自のタイマーがあります。
表示された行をその後ろに貼り付けると、二重に監視しないよう外側の `rerun` を取り除きます。

```sh
depug frames -- npx depug rerun -- npx vitest run "test/user.test.ts" -t "^parses a user$"
```

### exec で値を変えた場合の挙動を調べる

```text
depug value: 100
depug result: fail (exit 1)
```

式はその行のスコープで実行されるため、`total = 100` は関数内の `total` に代入します。
テストの挙動が変わったり副作用が生じたりするため、値とともにその実行結果も報告します。
この機能を有効にできるのはランチャーだけです。

## 調査例

あるプロジェクトの IPv6 処理で値が切り詰められる不具合を修正直前のコミットで再現し、3 コマンド、約 4 秒で原因を特定した例です。

1. テストスイートが失敗し、2 行の情報が表示されます。
2. `probe` が 7 回の呼び出しを表示します。
   7 回目の戻り値では `ffff` が 6 回目より 1 グループ後ろにあります。
3. `#7` に `flt` を実行すると、16 行目で `["", "", "ffff", "0.0.0.1"]` が `["", "", "ffff", "1"]` に変わったことがわかります。

どの手順でも、実装を読んで値を推測する必要はありませんでした。

## 観測できない情報

次の記録は観測上の制約を示すものです。
記録にないことだけでプログラムの挙動を断定しないでください。

- `suspend` の後に `resume` がなければ、待機していた Promise が拒否されています。
- probe の `parameters_not_observed` は、分割代入された引数を単一の変数として読み取れないことを示します。
  値は不明であり、`undefined` とは限りません。
- トレースの `skipped_iterations` はループの途中の反復を観測していないことを示します。
- `test.concurrent` では同一ワーカーの 2 つの並行テストが実行中のテストを示すポインターを共有するため、レコードの `test` が別のテストを指す場合があります。
  呼び出し ID は正確です。
- v0.1 のトレースには `suspend` と `resume` は含まれません。

## 実行コスト

常時有効な部分は失敗時にだけファイルを書き出します。
node:test で `--experimental-test-coverage` を有効にし、単純なテスト 700 件、各テストがシェルを起動する 200 件、シェルで実作業を行う 200 件の 3 種類を各 9 回測定しました。
レポーターの負荷は測定誤差の範囲内で、2 つ目のレポーターを併用しても同様でした。

あるプロジェクトでは、ゲートの検査ごとにシェルを起動し、実プロセス間でロックを奪い合うテスト 700 件（各約 226 ミリ秒）で約 2 割の負荷増加が報告されました。
ただし毎回 depug が後だったため、順序の影響を分離できていません。
同じマシンで**同一の設定**を 3 回続けて実行しただけで 137 秒、171 秒、199 秒と 45% も変動しました。
比較時の差 25〜35 秒を上回るため、この結果から負荷の有無は判断できません。

プロセスを多用する大規模なテストスイートでは実際に測定してください。
A、B の順で繰り返すと常に A が先になり、時間経過による性能変化が後の条件に偏って現れます。
まず同一条件で変動を確認し、両方の順序で複数回測定してください。

サブコマンドの計測コストは、主に `typescript` の読み込みによるワーカーごとの固定費約 67 ミリ秒と、記録イベントごとの約 46 ナノ秒です。
倍率は処理内容によって変わり、同じ計測でも関数本体が重い場合は 1.12 倍、単純な関数を 400 万回呼ぶ場合は 2.04 倍でした。

あるプロジェクトの全 4961 テストを計測したところ、計測なしと結果は同じで、所要時間は 14 秒から 14.31 秒になりました。

## モノレポ

vitest プロジェクトごとに実行を分ける場合も、`--include` が対象コードを含むプロジェクト内を指していれば、追加の引数は不要です。

```sh
depug frames --include packages/zod/src -- npx vitest run "packages/zod/src/.../array.test.ts" -t "^array min/max$"
```

vitest はルート設定のプラグインを各プロジェクトの設定に適用しないため、depug は各プロジェクトを直接設定します。
パッケージごとに設定がある場合は対象コードのある設定を拡張し、相対パスの解決先が変わらないようそのパッケージのディレクトリをルートに保ちます。
ルート設定内に各プロジェクトを直接記述している場合は、それぞれに計測処理を組み込みます。

両方の構成について、実際のリポジトリ各 2 件で確認しました。

## テストランナー

各サブコマンドは渡されたコマンドに応じて自動で設定を切り替えます。

```sh
depug frames -- npx vitest run "test/user.test.ts" -t "^parses a user$"
depug frames -- node --test test/user.test.ts
```

depug は実行前に TypeScript を書き換えるため、どちらのランナーでも計測内容は同じです。
vitest では vite プラグイン、Node では `NODE_OPTIONS` 経由で `module.registerHooks` を使います。
ID、位置情報、出力ファイルは共通です。

node:test では `--test-reporter` でレポーターを指定します。

```sh
node --test --test-reporter=@meganemura/depug/node-test-reporter --test-reporter-destination=stdout \
     --test-reporter=spec --test-reporter-destination=stderr
```

node:test の `--test-name-pattern` が照合するのはテスト自体の名前だけで、親スイート名は含みません。
フラグを繰り返すと対象が広がるため、再実行時には同じファイル内の同名テストも実行されます。
これは node:test の CLI の仕様で、表示されるコマンドで対象を確認できます。

## バージョン 0.1 の対応範囲

vitest と node:test に対応し、jest は今後対応予定です。
ファイルがインターフェースで、[記録形式の仕様](docs/evidence-schema.md)がその契約です。
[設計上の判断](docs/design-decisions.md)には、各判断の根拠となる計測結果も載っています。

[同梱スキル](skills/depug/SKILL.md)でエージェント向けに記録の読み方を説明しています。

depug は同じ作者の Ruby gem、bulldogger に相当する TypeScript 用ツールです。

## ライセンス

MIT ライセンスです。
`LICENSE` を参照してください。

[English](README.md)
