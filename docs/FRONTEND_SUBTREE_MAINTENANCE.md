# Fullview 前端维护说明

仓库中正式发布的 Fullview 前端位于 `frontend_main/full_view/`。它不再作为
`git subtree` 管理，也不与 `frontend-upstream` 自动同步。

## 当前约定

- 主仓 remote：`bme_1325_formal_jwb_wym`
- 正式前端路径：`frontend_main/full_view/`
- 本地启动命令：`cd frontend_main/full_view && python dev-server.py 8000`
- 后端同步观察入口：`http://127.0.0.1:8787/fullview-sync-monitor`

`frontend/`、`scene/` 与 `frontend_stardew/` 是本地保留的旧前端副本，不属于
发布仓库，也不应重新加入 Git。`frontend_main/update/fullview_update/` 同样是本地
快照，不是可运行的正式入口。

## 日常维护

1. 将地图、规则、页面或 mock 服务变更提交到 `frontend_main/full_view/`。
2. 将变更背景或接入记录保存在 `frontend_main/update/` 的 Markdown 文件中。
3. 不要提交 SQLite、日志、Python 缓存或 `update/fullview_update/` 快照。
4. 修改后执行前端 README 中的语法与 JSON 校验，并手动检查地图页和
   `console.html`。

## 目录索引

- [README](../README.md)
- [当前整体架构](./CURRENT_ARCHITECTURE_VISUALIZATION.md)
- [Fullview README](../frontend_main/README.md)
