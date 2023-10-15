## 環境構築

```bash
yarn install

yarn dev

# or start the server and open the app in a new browser tab
yarn dev -- --open
```

## Database型の自動生成
supabaseのデータベースを更新した場合、以下コマンドでDatabase型を更新する。

```
// dev環境
supabase gen types typescript --project-id opdsugupdbgnwyuunhdz --schema public > src/database.ts
```

## グローバルな状態管理能方法について

現状、どの方法に統一するか決められていない。
現状以下の 2 パターンがベストだと考えている。

- subscribe を利用して、store の更新内容を限定的にする.
- store と context を利用して、状態にアクセス可能な範囲を限定的にする（API 経由で取得した値の管理に良さそう）。

## formで利用するidに関して
以下のissueで議題に上がっている通り、現状SvelteにはReactにおけるuseIdのようなものが存在しない。
https://github.com/sveltejs/svelte/issues/7517

そこで、formのid利用に関するルールを設けることにする。
- 各fieldのidには必ず接頭にurlをつける。
  - /group/new というurlであれば、group-new-{field id}のような形式にする
- inputは、{url}-fieldId-{name}
- エラーメッセージは、{url}-errorMessageId-{name}