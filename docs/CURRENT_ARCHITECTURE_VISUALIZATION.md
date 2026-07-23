# 当前整体架构总览

## 正式运行结构

本仓库是以 `FastAPI + SQLite + EventBus + 显式状态机` 为核心的医院流程模拟系统。
后端保存业务真值，并提供运行控制、调试和 Fullview 同步能力；正式浏览器前端位于
`frontend_main/full_view/`。

### 入口

- 后端应用：`backend/app/main.py`、`backend/server.py`
- 运行控制：`GET /runtime-console`
- Fullview 同步观察：`GET /fullview-sync-monitor`
- 正式 Fullview：`frontend_main/full_view/index.html`
- Fullview 本地 mock 服务：`cd frontend_main/full_view && python dev-server.py 8000`

## 前端边界

`frontend_main/full_view/` 负责全院地图、房间与移动规则、以及后端 movement /
transfer / discharge 请求的可视化承接。其 `dev-server.py` 同时提供本地展示所需的
轻量 mock API。

该前端的主要数据与规则位于：

- `map-config.json`：楼层、房间和床位布局
- `event-rules/`：患者移动规则
- `backend-data/*.json`：本地展示用患者、人员、房间和事件数据

历史 `frontend/`、`scene/` 和 `frontend_stardew/` 目录仅保留在现有工作机中供参考，
不属于发布仓库或正式入口。

## 后端职责

- `backend/app/domain/`：patient / visit 生命周期状态机
- `backend/app/repositories/`：SQLite 持久化
- `backend/app/services/`：流程编排、运行态投影、调度和 Fullview 同步
- `backend/app/events/`：事务后副作用、审计与下游同步
- `backend/app/api/`：业务 API、运行控制页和调试入口

`runtime-console` 是正式的后端运行控制面；`department-runtime-debug` 等页面用于
兼容与调试。前端展示不改变后端状态机或持久化真值。

## 维护原则

1. 业务流程、状态机与持久化变更放在 `backend/`。
2. 地图、可视化和 Fullview mock API 变更放在 `frontend_main/full_view/`。
3. 接入记录与变更背景放在 `frontend_main/update/` 的 Markdown 文件中。
4. 不提交运行数据库、日志、缓存、私密配置或 `update/fullview_update/` 本地快照。

更多 Fullview 启动和接入说明见 [frontend_main/README.md](../frontend_main/README.md)。
