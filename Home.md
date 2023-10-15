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