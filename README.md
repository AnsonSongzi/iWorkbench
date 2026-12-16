# iWorkbench

多人多端团队工作台 · 组件自由搭配 · 数据源以 [iDeskTodo](https://github.com/AnsonSongzi/idesktodo) 为主

---

## 这是什么

iWorkbench 是一个「插件化工作台」：内核只管契约，业务能力全部是插件。第一阶段聚焦两条真实链路：

1. **iDeskTodo 对接** —— 读取桌面端待办，实时同步，必要时回写
2. **GitHub 仓库通道** —— 快捷上传代码/快照，提交后可核验

## 目录

| 文件 | 说明 |
|------|------|
| `index.html` | 对接配置页（单文件、零依赖，双击即可打开，也可直接开 GitHub Pages 使用） |
| `config.sample.json` | 工作台配置样例（数据源、插件清单、GitHub 通道） |
| `README.md` | 本文件 |

## 快速开始

### 第一步：在 iDeskTodo 桌面端开启服务

iDeskTodo 桌面端内置 Web 联动服务，默认监听 `127.0.0.1:8787`。

- 本机使用：无需额外设置，直接连 `http://127.0.0.1:8787`
- 手机/其他设备访问：在 iDeskTodo「设置」中打开「允许手机访问（同一 Wi-Fi）」，服务会改绑 `0.0.0.0`，界面会显示应填写的局域网地址

### 第二步：打开对接配置页

双击 `index.html`，或访问 GitHub Pages 地址。

1. 在「服务地址」填入 `http://127.0.0.1:8787`
2. 点「测试连接」——会调用 `GET /api/workbench/ping`
3. 连接成功后自动拉取 `GET /api/workbench/manifest`，展示应用版本、能力位、字段 schema
4. 点「拉取待办」查看实时数据

配置会保存在浏览器 localStorage，下次自动回填。

## iDeskTodo 开放的工作台接口（apiVersion: workbench/1）

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/health` | 健康检查 |
| GET | `/api/workbench/ping` | 测试连接，返回应用名、apiVersion、待办条数、服务器时间 |
| GET | `/api/workbench/manifest` | 能力自描述：版本、能力位、端点清单、字段 schema、priority 取值 |
| GET | `/api/todos` | 拉取全部待办 |
| POST | `/api/todos` | 合并写入（按 `updated_at` 后写覆盖） |

### manifest 结构示意

```json
{
  "ok": true,
  "app": "iDeskTodo",
  "apiVersion": "workbench/1",
  "version": "1.1.0",
  "capabilities": { "read": true, "write": true, "merge": true, "lan": false, "snapshot": true, "cors": true },
  "endpoints": [
    { "method": "GET", "path": "/api/todos", "summary": "拉取待办", "mutates": false }
  ],
  "todo": {
    "mergeKey": "id",
    "conflictRule": "updated_at 较大者覆盖",
    "acceptedBodies": ["单对象", "数组", "{\"items\":[...]}"]
  },
  "priorityValues": ["urgent", "high", "normal", "low"]
}
```

## 设计原则（为什么能「自由搭配」）

| 原则 | 落地方式 |
|------|----------|
| 内核不认业务 | 只认 `manifest` 契约 + 事件总线 |
| 权限显式声明 | 插件必须声明所需权限，未声明一律拒绝 |
| 插件间解耦 | 禁止直接 import，只能通过事件通信 |
| 故障隔离 | 单插件失败只降级自身，不阻塞启动 |
| 版本锁 | `apiVersion` 不兼容时显式提示 |

## 路线图

- [x] Phase 0：可行性评估
- [x] Phase 1 · W1：iWorkbench 仓库建立、iDeskTodo 开放工作台接口
- [ ] Phase 1 · W2：内核 + 插件注册表 + 权限网关
- [ ] Phase 1 · W3–W4：GitHub 上传插件（单文件 / 多文件 / diff 预检 / 远端核验）
- [ ] Phase 1 · W5–W6：iDeskTodo 读写插件（备份 + 原子写 + 冲突合并）
- [ ] Phase 1 · W7：待办快照 → GitHub 提交链路
- [ ] Phase 2：多人协同（RBAC + WebSocket 广播）
- [ ] Phase 3：AI 智能体集合体

## 安全说明

- 待办数据只在本地 / 局域网内传输，不上传任何第三方服务
- 工作台对 iDeskTodo 的写入走「写前备份 + 原子写 + 写后校验」
- GitHub Token 请使用 fine-grained PAT，仅授予 `contents:write`

## License

MIT
