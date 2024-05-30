# 前置

- https://github.com/ReinerLau/rtc-player/wiki/drizzle-%E5%88%9D%E5%A7%8B%E5%8C%96-SQLite

# 连接

utils/db/db.ts(名字随意)
```ts
import { drizzle } from "drizzle-orm/better-sqlite3";
import Database from "better-sqlite3";

const sqlite = new Database("sqlite.db");
export const db = drizzle(sqlite);
```

# 接口

server/api/video.ts
```ts
import { defineEventHandler } from "#imports";
import { db } from "~/utils/db";
import { videos } from "~/utils/db/schema";

export default defineEventHandler(() => {
  return db.select().from(videos).all();
});
```

# 请求

```ts
const { data } = await useFetch("/api/video");
```

# 参考

- https://orm.drizzle.team/docs/get-started-sqlite#better-sqlite3
- https://nuxt.com/docs/getting-started/data-fetching#usefetch
- https://nuxt.com/docs/guide/directory-structure/server