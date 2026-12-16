# iDeskTodo 工作台对接接口（workbench/1）

> 自 v1.1.0 起，iDeskTodo 桌面端内置的 Web 联动服务新增「工作台对接」命名空间，供 [iWorkbench](https://github.com/AnsonSongzi/iWorkbench) 等外部工作台自动发现能力、配置对接并读写待办。
>
> 本文档为接口契约的唯一来源。实现位置：`src/memo/WebServer.java`。

---

## 1. 基础约定

| 项 | 说明 |
|----|------|
| 默认地址 | `http://127.0.0.1:8787` |
| 绑定范围 | 默认仅 `127.0.0.1`；开启「允许手机访问（同一 Wi-Fi）」后绑定 `0.0.0.0` |
| 端口范围 | `1024–65535`，配置项 `settings.json` → `web_enabled` / `web_port` |
| 协议版本 | `workbench/1`（响应字段 `apiVersion`） |
| 数据格式 | `application/json; charset=utf-8` |
| 跨域 | 所有响应带 `Access-Control-Allow-Origin: *`、`Access-Control-Allow-Methods: GET, POST, OPTIONS` |
| 鉴权 | 无鉴权（仅本机/局域网可达，请勿直接暴露到公网） |

响应统一结构：成功为 `{"ok":true, ...}`，失败为 `{"ok":false,"error":"..."}`。

---

## 2. 端点总览

| 方法 | 路径 | 用途 | 是否改动数据 |
|------|------|------|--------------|
| GET | `/api/health` | 健康检查（原有） | 否 |
| GET | `/api/workbench/ping` | 工作台测试连接 | 否 |
| GET | `/api/workbench/manifest` | 能力自描述 | 否 |
| GET | `/api/todos` | 拉取全部待办（原有） | 否 |
| POST | `/api/todos` | 合并写入待办（原有） | 是 |
| OPTIONS | `/api/workbench/*` | CORS 预检，返回 `204` | 否 |

---

## 3. GET /api/workbench/ping

工作台配置页「测试连接」按钮应调用本接口。

```json
{
  "ok": true,
  "app": "iDeskTodo",
  "apiVersion": "workbench/1",
  "count": 3,
  "timestamp": 1766000000000,
  "timeText": "2026-12-16 10:53:32"
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `app` | string | 固定 `iDeskTodo`，用于识别对端应用 |
| `apiVersion` | string | 协议版本，工作台据此判断兼容性 |
| `count` | number | 当前待办总条数（经 EDT 读取 Swing 模型） |
| `timestamp` | number | 服务器毫秒时间戳，可用于时钟偏移校正 |
| `timeText` | string | 服务器可读时间 `yyyy-MM-dd HH:mm:ss` |

---

## 4. GET /api/workbench/manifest

能力自描述。工作台在连接成功后应立即拉取并缓存，用于**动态生成**配置表单与按钮可用性，不得写死。

```json
{
  "ok": true,
  "app": "iDeskTodo",
  "apiVersion": "workbench/1",
  "version": "1.1.0",
  "capabilities": {
    "read": true,
    "write": true,
    "merge": true,
    "lan": false,
    "snapshot": true,
    "cors": true
  },
  "endpoints": [
    { "method": "GET",  "path": "/api/health",            "summary": "健康检查",       "mutates": false },
    { "method": "GET",  "path": "/api/workbench/ping",    "summary": "测试连接",       "mutates": false },
    { "method": "GET",  "path": "/api/workbench/manifest","summary": "能力自描述",     "mutates": false },
    { "method": "GET",  "path": "/api/todos",             "summary": "拉取待办",       "mutates": false },
    { "method": "POST", "path": "/api/todos",             "summary": "合并写入待办",   "mutates": true  }
  ],
  "todo": {
    "mergeKey": "id",
    "conflictRule": "updated_at 较大者覆盖",
    "acceptedBodies": ["单对象", "数组", "{\"items\":[...]}"]
  },
  "priorityValues": ["urgent", "high", "normal", "low"]
}
```

### 能力位语义

| 能力位 | 运行期取值依据 | 工作台应对策略 |
|--------|----------------|----------------|
| `read` | 恒为 `true` | 禁用读取入口即无意义 |
| `write` | `!readOnly` | 为 `false` 时隐藏全部写入按钮 |
| `merge` | `!readOnly` | 为 `false` 时不得提交批量合并 |
| `lan` | 构造时的 `lanAccess` | 为 `false` 时提示用户开启「允许手机访问」才能跨设备 |
| `snapshot` | 恒为 `true` | 可生成 `docs/todos/YYYY-MM-DD.md` 快照 |
| `cors` | 恒为 `true` | 浏览器端可直接 fetch，无需代理 |

### 待办字段 schema（`todo` 描述）

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 唯一标识，**合并键** |
| `title` | string | 标题 |
| `done` | boolean | 是否完成 |
| `priority` | string | 取值见 `priorityValues` |
| `due_date` | string | 截止日期 `yyyy-MM-dd`，可为空 |
| `contact` | string | 关联联系人/客户，可为空 |
| `content` | string | 备注正文 |
| `created_at` | string | 创建时间 |
| `updated_at` | string | 更新时间，**冲突判定依据** |
| `category` | string | 分类 |
| `tags` | array | 标签 |
| `remind_at` | string | 提醒时间，可为空 |

实际可写字段以 manifest 返回为准，工作台不得硬编码字段集合。

---

## 5. GET /api/todos

```json
{ "items": [ { "id": "…", "title": "…", "done": false, "priority": "high", "updated_at": "…" } ] }
```

---

## 6. POST /api/todos

支持三种 Body 形态：

```json
{ "id":"t1", "title":"新待办" }
```
```json
[ { "id":"t1" }, { "id":"t2" } ]
```
```json
{ "items": [ { "id":"t1" }, { "id":"t2" } ] }
```

响应：

```json
{ "ok": true, "received": 2, "applied": 1, "skipped": 1, "count": 3 }
```

| 字段 | 说明 |
|------|------|
| `received` | 本次提交条数 |
| `applied` | 实际写入（新增或更新）条数 |
| `skipped` | 因 `updated_at` 较旧或非法而被跳过条数 |
| `count` | 写入后的待办总数 |

**合并规则**：按 `id` 匹配，`updated_at` 较大者覆盖；`readOnly` 模式下返回 `403 {"ok":false,"error":"只读模式已开启"}`。

---

## 7. 错误码

| HTTP | 场景 | Body |
|------|------|------|
| 403 | 只读模式下写入 | `{"ok":false,"error":"只读模式已开启"}` |
| 404 | `/api/workbench/` 下未知子路径 | `{"ok":false,"error":"未知接口"}` |
| 405 | 非 GET/OPTIONS 访问 `/api/workbench/*` | `{"ok":false,"error":"不支持的请求方法"}` |
| 400 | Body 无法解析 | `{"ok":false,"error":"…"}` |

---

## 8. 工作台侧对接流程（推荐）

```
① GET /api/workbench/ping       → 判断连通性 + 应用身份
② GET /api/workbench/manifest   → 缓存 apiVersion / capabilities / schema
③ 校验 apiVersion 前缀为 workbench/1，不匹配则提示版本不兼容
④ 依据 capabilities.write 决定写入按钮可见性
⑤ GET /api/todos                → 渲染列表
⑥ POST /api/todos（按需）        → 提交后重新 GET 校验 count 与条目
```

### 对接检查清单

- [ ] 写入前对本地 `todos.json` 做备份
- [ ] 提交后必须重新 GET 校验，不信任 POST 的返回即结束
- [ ] `updated_at` 必须由工作台侧保留原值，禁止自造，否则会覆盖较新数据
- [ ] 未知字段必须原样保留，禁止整条重建
- [ ] `lan: false` 时不要给出局域网地址，避免误导

---

## 9. 兼容性

`apiVersion` 采用「命名空间/主版本号」格式。主版本号变化表示存在破坏性变更；新增字段与新增端点不提升主版本号，工作台必须忽略未知字段。

## 10. 参考实现

完整可运行的对配置页：[iWorkbench/index.html](https://github.com/AnsonSongzi/iWorkbench)
