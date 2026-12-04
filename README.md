# 英语入门学习帮

纯前端 PWA 英语学习应用：IndexedDB(Dexie) + FSRS 复习调度 + 音标学习 + BYOK AI 对话。
零服务器、零数据库费用，全部数据保存在使用者浏览器本地。

- 在线访问：https://xfan-y.github.io/
- 内容：1236 条分级词句 / 24 场景 / 48 个 IPA 音素，随应用打包，离线可用
- 部署：`dist/` 通过 GitHub Pages 从 `main` 根目录发布；
  更新内容后执行 `npm run seed && npm run build && npm run deploy:pat`
- 注意：`base: './'`、manifest `start_url/scope: './'`、HashRouter，
  因此同一份产物在根域名与项目子路径下都能工作。
