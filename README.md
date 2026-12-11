# localRAG

中小微企业本地 AI Agent 知识库 —— **纯检索层**，不调用任何 LLM。
把公司目录变成可被 WorkBuddy 等 MCP 客户端检索的知识库，返回原文片段 + 文件名 + 页码 + 路径。

> 完整需求见 `docs/PRD-V1.1-正式归档.md`（唯一开发依据）。
> 文档导航见 `docs/00-文档索引.md`。

## 快速开始（Windows CMD）

```bat
:: 1. 安装依赖（已装可跳过）
cd /d D:\Tools-project\localRAG
.venv\Scripts\python.exe -m pip install --no-cache-dir -r requirements.txt

:: 2. 设置源码路径并启动（首次会引导配置）
set PYTHONPATH=src
.venv\Scripts\python.exe -m localrag
```

PowerShell 中把 `set PYTHONPATH=src` 换成：

```powershell
$env:PYTHONPATH = "src"
```

Git Bash / Linux / macOS 可以用 `PYTHONPATH=src .venv/Scripts/python.exe -m localrag`。

也可以直接双击运行打包版（无需设置 PYTHONPATH）：`dist\localrag\localrag.exe`。

启动后打开 http://127.0.0.1:8765 。

常用参数：

```bash
--port 8765          # 改端口（改后需在 WorkBuddy 重新粘贴连接配置）
--host 0.0.0.0       # 局域网模式
--no-browser         # 不自动开浏览器
--log-level DEBUG    # 文本日志，便于排查
```

## 开发

Windows CMD 先执行 `set PYTHONPATH=src`（PowerShell 用 `$env:PYTHONPATH = "src"`），再运行：

```bat
.venv\Scripts\python.exe -m pytest -q      :: 测试
.venv\Scripts\python.exe -m localrag       :: 本地运行
```

Git Bash / Linux / macOS 用 `PYTHONPATH=src .venv/Scripts/python.exe -m pytest -q` 这种写法。

## 向量化性能

CPU 上 e5-small 的前向计算是入库瓶颈，可用环境变量调整（默认值已按实测调优）：

| 变量 | 默认 | 说明 |
|---|---|---|
| `LOCALRAG_EMBED_THREADS` | `min(CPU核数, 8)` | ONNX 线程数。4 核以下机器不要调大 |
| `LOCALRAG_EMBED_BATCH` | `8` | 每批条数。**调大反而更慢**：一批要 padding 到批内最长块 |

参考：213 页 PDF（895 块）在 8 核 CPU 上约 100 秒，其中解析约 11 秒。进度可在「文档」页实时查看。

## 增量复用与并行

- **块级向量缓存**：文本完全相同的块（sha256 命中）不再进模型。实测 256 块文档：
  首次 16.9 秒，重建 2.7 秒。改一份文档后通常只算改动的那几段。
  缓存表 `vector_cache` 以 `(块哈希, 模型签名)` 为主键，换模型自动失效，90 天未被命中会被清理。
- **多文档并行**：默认 2 个工作线程（`LOCALRAG_INDEX_WORKERS` 可调）。一个文档在跑嵌入时，
  另一个同时在解析，批量导入省掉解析那段；单文档仍走单线程（ONNX 已经吃满 CPU）。
- 每个线程使用独立 SQLite 连接，WAL + busy_timeout 30s，写事务都很短。

模型目录优先级：`data/models` → 随包内置 `models/`。打包时若存在 `data/models`，会自动打进 `_internal/models`，客户无需下载。

## 目录结构

```
src/localrag/
├── main.py              FastAPI 应用工厂
├── config.py            配置（env + 启动校验）
├── errors.py            32 个错误码 + 异常体系
├── logging_setup.py     结构化 JSON 日志 + request_id
├── db/                  连接、schema、迁移
├── middleware/          request_id、全局错误处理
├── api/                 HTTP 控制器（不含业务逻辑）
├── services/            业务逻辑
├── repositories/        数据访问
└── web/                 页面与模板
tools/                   issue.py 等运维脚本
tests/                   测试
docs/                    需求与文档
```

## 关键约束

| 约束 | 说明 |
| --- | --- |
| **零出网** | 除用户主动点「下载模型」外，软件不发任何外部请求 |
| **纯检索层** | 不调用 LLM、不生成答案，只返回可溯源片段 |
| **不支持扫描件** | 无文字层的 PDF / 图片型 PPT 记 E1004，提示用户先 OCR |
| **单包** | 一套代码一个 zip，无「个人版/团队版」代码分支 |
| **离线授权** | Ed25519 验签，不需要联网；机器码只传 16 位短码 |
