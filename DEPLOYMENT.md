# DailyForYou 服务器部署与更新运维手册 (DEPLOYMENT.md)

本文档记录 DailyForYou 各服务在 `<SERVER_IP>` 上的**实际**部署布局、更新流程与运维操作。

> **当前部署状态**：前端（静态）+ 用户与新闻服务（`backend` :6690）作为统一服务运行；
> 爬虫（`crawler`）已解耦为**离线/定时数据搬运工（无 HTTP 服务）**，可部署在家庭宽带物理机上定时抓取并写入云端 libSQL（经 18443 反代）。

---

## 1. 架构拓扑与运行环境

### 1.1 基本信息
- **公网 IP**：`<SERVER_IP>`
- **SSH 登录**：`ssh root@<SERVER_IP>`
- **Web 访问入口**：👉 **`https://39088902.xyz:18443`**
- **安全组放行**：仅需 `18443`（HTTPS 站点 + libSQL 反代）；`6690`、`8091` 一律不对外。**不使用 80 / 443 / 8080 / 8081**
- **运行时环境**：Node.js `v22.23.5`、Nginx `1.26.3`、pnpm `9.15.0`、PM2 `5.4.3`（systemd 托管）、Docker（运行 sqld）
- **TLS 证书**：Let's Encrypt，acme.sh 以 `TLS-ALPN-01` 签发。443 仅在续期时由 acme.sh 临时占用数十秒，平时完全空闲；到期 2027-03-02 自动续期

### 1.2 端口分配（重要）

| 端口 | 用途 | 监听地址 | 说明 |
| :--- | :--- | :--- | :--- |
| `18443` | **DailyForYou 站点 + `/api` + libSQL(hrana) 反代** | `0.0.0.0` | 唯一对外入口 |
| `6690` | 用户与新闻后端服务 `backend` | `127.0.0.1` | 仅 Nginx 反代 |
| `8091` | sqld（Docker 容器） | `127.0.0.1` | 仅容器映射，不对外 |
| `80` / `8080` / `8081` | **禁止使用** | — | 按用户要求全部不占用 |
| ~~`6688`~~ | 爬虫已无 HTTP 服务（已废除） | — | 爬虫作为定时任务出站直连 `https://39088902.xyz:18443` 库端点 |

### 1.3 架构拓扑图

```mermaid
flowchart TD
    subgraph CloudServer["云服务器 (<SERVER_IP>)"]
        User["用户浏览器\nhttps://39088902.xyz:18443"] -->|HTTPS 18443| Nginx["Nginx :18443"]
        Nginx -->|"/ 静态资源"| FrontDist["/opt/dailyhot/front/dist"]
        Nginx -->|"/api/*"| UserSvc["后端统一服务 (Hono)\n127.0.0.1:6690\n(鉴权/评分/从DB供给新闻)"]
        Nginx -->|"/(v2|v3)/* 与 /version"| Sqld["sqld 容器 :8091\nJWT 鉴权"]
        UserSvc <--> Sqld
        UserSvc <--> DeepSeek["DeepSeek API（评分）"]
        Sqld --- DataDir["/opt/dailyhot/sqld/data"]
    end

    subgraph HomePC["家庭宽带主机（爬虫）"]
        HomeCrawler["爬虫定时执行器\n(PM2 daemon 或 crontab)\n无 HTTP 服务"]
        HomeCrawler -->|"出站抓取"| TargetSites["外网源站 (财联社/新浪/彭博等)"]
        HomeCrawler -.->|"DeepSeek 汉化"| DeepSeek
        HomeCrawler -->|"单向出站写入\n(LIBSQL_URL=https://39088902.xyz:18443)"| Nginx
    end
```

> **架构要点**：
> 1. **全站同域单 API**：前端所有请求统一走 `/api` 反代到后端 6690，彻底避免 CORS 与多端口维护问题。
> 2. **新闻秒级直达**：后端直接从 `news_items` 读取已抓取好的新闻，响应延迟 `<10ms`。
> 3. **家庭宽带无缝接入**：爬虫机只需配置云端 `LIBSQL_URL` 与密钥，只有单向出站 HTTP 请求，无需固定公网 IP，无需路由器开任何入站端口映射。

---

## 2. 服务器目录规划

```
/opt/dailyhot/
├── back/                              # 用户服务 (:6690)
│   ├── .env                           # 生产环境变量（权限 600）
│   ├── dist/                          # tsc 编译产物，PM2 直接运行 dist/index.js
│   ├── node_modules/                  # pnpm install --prod
│   ├── logs/                          # PM2 与 winston 日志
│   ├── ecosystem.config.cjs           # PM2：dailyhot-back
│   └── package.json / pnpm-lock.yaml
├── front/
│   └── dist/                          # Vite 构建产物，Nginx 直接托管
├── data/
│   └── dailyforyou.backup.sqlite      # 迁移时的初始快照（21MB，只读备份）
└── sqld/
    └── data/                          # sqld 数据目录（Docker volume）
        ├── dbs/default/data           # 主库 SQLite 文件
        └── metastore/                 # sqld 元数据
```

- **Nginx 站点配置**：`/etc/nginx/conf.d/dailyforyou.conf`（监听 **18443**，版本已纳入仓库 `deploy/nginx-39088902.xyz.conf`）
- **sqld 容器**：`docker run --name dailyforyou-sqld`，映射 `127.0.0.1:8091`，`--auth-jwt-key-file` 强制 JWT
- **JWT 密钥**：Ed25519，私钥在本地 `/tmp/sqld_ed25519`，公钥在服务器 `/opt/dailyhot/data/sqld_ed25519.pub`
- **PM2 进程**：`dailyhot-back`，由 systemd `pm2-root.service` 托管，开机自启
- **前端构建变量**：`frontend/.env.production` → `VITE_GLOBAL_API="/api"`、`VITE_FEED_API="/api"`

---

## 3. 本地代码更新推送到云端

> 命令在**本地项目根目录**执行（macOS / Linux；Windows 用 WSL 或 Git Bash）。
> 核心原则：**只覆盖代码产物，绝不覆盖服务端 `.env`、`logs/`、`data/`。**

### 场景 A：仅更新用户服务

```bash
cd backend
pnpm build

rsync -az dist package.json pnpm-lock.yaml ecosystem.config.cjs \
  root@<SERVER_IP>:/opt/dailyhot/back/

# 仅当 package.json / lock 有变动时才需要
ssh root@<SERVER_IP> "cd /opt/dailyhot/back && pnpm install --prod --frozen-lockfile"

ssh root@<SERVER_IP> "pm2 restart dailyhot-back --update-env"
```

验证：

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://39088902.xyz:18443/api/auth/providers   # 200
curl -s -o /dev/null -w "%{http_code}\n" https://39088902.xyz:18443/api/score            # 401
```

### 场景 B：仅更新前端

```bash
cd frontend
pnpm build      # 自动读取 .env.production（/api、/feed）

rsync -az --delete dist/ root@<SERVER_IP>:/opt/dailyhot/front/dist/
```

> 前端是纯静态，无需重启进程。若浏览器命中 Service Worker 缓存，强制刷新即可。

### 场景 C：一次更新前端 + 用户服务

```bash
cd backend && pnpm build && rsync -az dist package.json pnpm-lock.yaml ecosystem.config.cjs root@<SERVER_IP>:/opt/dailyhot/back/ && cd ..
cd frontend && pnpm build && rsync -az --delete dist/ root@<SERVER_IP>:/opt/dailyhot/front/dist/ && cd ..
ssh root@<SERVER_IP> "pm2 restart dailyhot-back --update-env"
```

### 场景 D：首次全新部署（换机时照此重来）

```bash
# 1. 目录
ssh root@<SERVER_IP> "mkdir -p /opt/dailyhot/back/{logs,data} /opt/dailyhot/front"

# 2. 用户服务
cd backend && pnpm build
rsync -az dist package.json pnpm-lock.yaml ecosystem.config.cjs scripts \
  root@<SERVER_IP>:/opt/dailyhot/back/
scp .env root@<SERVER_IP>:/opt/dailyhot/back/.env
ssh root@<SERVER_IP> "chmod 600 /opt/dailyhot/back/.env && cd /opt/dailyhot/back && \
  pnpm install --prod --frozen-lockfile && pm2 start ecosystem.config.cjs && pm2 save"

# 3. 前端
cd ../frontend && pnpm build
rsync -az dist/ root@<SERVER_IP>:/opt/dailyhot/front/dist/

# 4. Nginx（配置见 4.2）后 reload
ssh root@<SERVER_IP> "nginx -t && nginx -s reload"
```

> 生产 `.env` 与本地 `.env` 的差异：
> `HOST=127.0.0.1`、`LIBSQL_URL=http://127.0.0.1:8091`、
> `AUTH_DOMAIN=39088902.xyz`、`AUTH_URI=https://39088902.xyz:18443`。
> `HOST` 不能留默认 `0.0.0.0`，否则 6690 会直接暴露在公网网卡上。

---

## 4. 云端常用运维命令清单

登录服务器：`ssh root@<SERVER_IP>`

### 4.1 服务管理 (PM2)
```bash
# 进程状态（dailyhot-back 应始终 online）
pm2 status

# 实时日志 / 最近 50 条
pm2 logs dailyhot-back
pm2 logs dailyhot-back --lines 50 --nostream

# 重启（改了代码或 .env 后用 --update-env 让新环境变量生效）
pm2 restart dailyhot-back --update-env

# 停止 / 启动
pm2 stop dailyhot-back
pm2 start /opt/dailyhot/back/ecosystem.config.cjs

# 保存当前进程列表（重启服务器后自动恢复），并确认 systemd 托管
pm2 save
systemctl is-enabled pm2-root && systemctl is-active pm2-root

# 爬虫服务部署后（当前未部署）
# pm2 logs dailyhot-crawler
# pm2 restart dailyhot-crawler
```

### 4.2 Web 服务器管理 (Nginx)
```bash
# 改完配置先测语法
nginx -t

# 平滑重载（不中断连接）
nginx -s reload

# 站点配置与既有 libSQL 配置
ls -l /etc/nginx/conf.d/dailyforyou.conf      # 本项目，监听 18443

# 查看 18443 是否在监听
ss -lntp | grep 18443

# 错误日志
tail -f /var/log/nginx/error.log
```

> **切换爬虫机器**：编辑 `dailyforyou.conf` 里的 `upstream dailyforyou_crawler { server ... }`，
> 改成爬虫实际地址后 `nginx -t && nginx -s reload`。前端不用重新构建。

### 4.3 数据库检查与备份

生产使用本机 sqld：backend 直连 `http://127.0.0.1:8091`，crawler 经 `https://39088902.xyz:18443` 的 hrana 反代写入。
sqld 数据由 Docker 容器挂载在 `/opt/dailyhot/sqld/data`，**不要手动改目录内文件**。

```bash
# 连通性（sqld 强制 JWT，令牌取 .env 里的 LIBSQL_AUTH_TOKEN）
curl -s -X POST http://127.0.0.1:8091/v2/pipeline \
  -H "Authorization: Bearer <LIBSQL_AUTH_TOKEN>" -H "Content-Type: application/json" \
  -d '{"requests":[{"type":"execute","stmt":{"sql":"SELECT 1"}},{"type":"close"}]}'

# 表规模速查
cd /opt/dailyhot/back && node --input-type=module -e "
import fs from 'node:fs';
const env = fs.readFileSync('.env','utf8');
const pick = (k) => { const m = new RegExp('^'+k+'=(.*)\$','m').exec(env); return m ? m[1].replace(/^\"|\"\$/g,'') : ''; };
const { createClient } = await import('@libsql/client');
const c = createClient({ url: pick('LIBSQL_URL'), authToken: pick('LIBSQL_AUTH_TOKEN') });
for (const t of ['users','auth_identities','user_news_states']) {
  console.log(t, (await c.execute('select count(*) c from '+t)).rows[0].c);
}"
```

---

## 5. 核心铁律与避坑事项 (Gotchas)

1. **切勿覆盖云端 `.env` 文件**：
   生产密钥（`DEEPSEEK_API_KEY`、`AUTH_JWT_SECRET`、`LIBSQL_AUTH_TOKEN`）只保存在 `/opt/dailyhot/back/.env`（权限 600）。
   推送时只 rsync `dist` / `package.json` / `pnpm-lock.yaml` / `ecosystem.config.cjs`，
   严禁 `scp -r backend/*` 这类全量覆盖，否则会冲掉生产密钥。生产与本地 `.env` 的差异见第 3 章末尾。
2. **不要引入外部 SQLite 驱动**：
   项目使用 Node.js 22 原生 `node:sqlite`（`DatabaseSync`），不要在服务器执行 `pnpm add better-sqlite3` 或 `sqlite3`。
3. **端口不可乱占**：
   `80` / `443` / `8080` / `8081` 一律不得监听（用户明确要求，避免被扫描器与 GFW 探测）。
   本项目站点固定 **18443**，后端 6690 与 sqld 8091 只绑 `127.0.0.1`（见 1.2 端口分配）。

---

## 6. 多用户与钱包登录：上线前置条件

### 6.1 新增环境变量（写入云端 `.env`）

| 变量 | 说明 |
| :--- | :--- |
| `AUTH_JWT_SECRET` | **必填**。`openssl rand -hex 32` 生成；非 development 环境缺失会直接启动失败 |
| `DEFAULT_USER_ADDRESS` | 承接历史数据的钱包地址（小写）。设置后重启即绑定到默认账户 |
| `AUTH_DOMAIN` / `AUTH_URI` | 登录消息中的域名与 URI，建议填真实访问地址，避免钱包展示的域名异常 |
| `AUTH_JWT_TTL` | 登录令牌有效期，默认 `604800`（7 天） |
| `AUTH_NONCE_TTL` | 签名挑战有效期，默认 `300` 秒 |
| `SCORE_RATE_LIMIT_PER_MIN` | 每用户每分钟评分请求上限，默认 `240`，作为滥用防护 |
| `SCORE_PROMPT_MAX_LENGTH` | 用户自定义 Prompt 长度上限，默认 `20000` |

### 6.2 首次启动会执行数据库迁移（不可逆，先备份）

两个服务各自执行独立迁移，互不写入对方的表：

- **爬虫**：账本 `crawler_migrations`，创建 `news_items`（已存在则跳过）。
- **用户服务**：账本 `user_migrations`，创建 `users` / `auth_identities` / `auth_nonces` / `user_profiles` / `user_news_states`；其中 `u003` 会补齐 `source/title/url` 三列，并从 `news_items` **一次性**回填历史索引（仅迁移期读取，运行期不再依赖）。

迁移前务必备份用户数据（libSQL 数据目录快照，或 `sqld` 自带的备份方式）。

迁移后验证：

```bash
node --input-type=module -e "
import('@libsql/client').then(async ({createClient})=>{
  const c=createClient({url:process.env.LIBSQL_URL,authToken:process.env.LIBSQL_AUTH_TOKEN});
  for (const sql of [
    'select count(*) c from user_news_states',
    \"select count(*) c from user_news_states where title != ''\",
    'select version, note from user_migrations'
  ]) console.log(sql, JSON.stringify((await c.execute(sql)).rows));
});"
```

> 若使用本地 SQLite（`LIBSQL_URL` 为空），两个服务各自使用 `data/users.sqlite` 与 `data/news.sqlite`，备份与迁移同样生效。

### 6.3 必须启用 HTTPS

登录令牌与钱包签名消息在明文 HTTP 链路上可被窃取。上线前必须在 Nginx 配置 TLS（Let's Encrypt / 云厂商证书均可），
并确保 `AUTH_URI` 使用 `https://`。仅内网或 VPN 访问时才可暂时保留 HTTP。

### 6.5 多服务更新顺序

拆分后发布顺序建议：**先爬虫，再用户服务，最后前端**。

```bash
# 1. 爬虫（部署后才有这一步）
cd crawler && pnpm build && rsync -az dist package.json pnpm-lock.yaml ecosystem.config.cjs \
  root@<SERVER_IP>:/opt/dailyhot/crawler/
ssh root@<SERVER_IP> "pm2 restart dailyhot-crawler --update-env"

# 2. 用户服务
cd ../backend && pnpm build && rsync -az dist package.json pnpm-lock.yaml ecosystem.config.cjs \
  root@<SERVER_IP>:/opt/dailyhot/back/
ssh root@<SERVER_IP> "pm2 restart dailyhot-back --update-env"

# 3. 前端
cd ../frontend && pnpm build && rsync -az --delete dist/ \
  root@<SERVER_IP>:/opt/dailyhot/front/dist/
```

> 表归属分离，任一服务单独重启都不会丢数据。用户服务重启期间登录与评分短暂不可用，
> 已加载的页面与爬虫不受影响。

### 6.6 回滚策略

- 迁移失败会自动回滚事务，迁移账本不写入记录，修复原因后重启即重跑。
- 两个账本独立：`crawler_migrations`（爬虫）与 `user_migrations`（用户服务），升级互不影响。
- 需要退回旧版本：`news_scores` 未被修改，直接回滚代码与 `dist` 即可；期间新产生的评分需要人工从 `user_news_states` 回灌到旧表。

---

## 7. 爬虫与用户服务分机部署（家用宽带最佳实践）

在新架构下，爬虫**完全没有对外 HTTP 服务，不需要对外开放任何端口**，只负责定时出站抓取目标网站并写入云端数据库；后端服务（`backend` :6690）则统揽全部对外 HTTP API 与新闻数据供给。

这使得**家用宽带物理机**成为爬虫的理想部署地：
- 家用宽带 IP 变动或处于大内网 NAT 环境完全不影响出站抓取和出站写入数据库；
- 家庭 IP 具备天然的高信誉度，不易触发各大目标源站的反爬限流；
- 云端 Nginx 只需代理前端静态和 `backend :6690`，不再需要代理任何外部爬虫机器。

### 7.1 家用宽带主机上的爬虫部署步骤

1. **同步代码与依赖**：
   ```bash
   git clone <repo_url> DailyForYou
   cd DailyForYou/crawler
   pnpm install
   pnpm build
   ```

2. **配置环境变量 (`crawler/.env`)**：
   ```bash
   # 指向云服务器的 hrana 反代端点与 JWT（令牌在 ~/.dailyforyou/sqld_client.jwt 或服务器 .env）
   LIBSQL_URL="https://39088902.xyz:18443"
   LIBSQL_AUTH_TOKEN="<JWT>"

   # DeepSeek 翻译密钥（用于 Bloomberg、Reuters 等外文信源汉化）
   DEEPSEEK_API_KEY="sk-xxxxxxxx"

   # 定时抓取间隔（分钟，默认 2 小时）
   CRAWL_INTERVAL_MINUTES=120
   ```

3. **运行与调度方式（二选一）**：
   - **方式 A：PM2 守护进程模式（推荐）**
     ```bash
     pm2 start ecosystem.config.cjs
     pm2 save
     pm2 startup
     ```
   - **方式 B：系统 Crontab 定时单次触发**
     在 `crontab -e` 中添加：
     ```cron
     */15 * * * * cd /path/to/DailyForYou/crawler && /usr/local/bin/pnpm crawl >> /var/log/dailyhot-crawl.log 2>&1
     ```

### 7.2 云服务器 Nginx 配置

完整配置以仓库内 `deploy/nginx-39088902.xyz.conf` 为准（监听 **18443**，含 `/api` 反代、
libSQL hrana 端点 `^/(v2|v3)/` 反代、以及非匹配 SNI 的 `ssl_reject_handshake`）。
部署方式：

```bash
scp deploy/nginx-39088902.xyz.conf root@<SERVER_IP>:/etc/nginx/conf.d/dailyforyou.conf
ssh root@<SERVER_IP> "nginx -t && systemctl reload nginx"
```

不要手写简化版——`/api/` 反代少了 `proxy_buffering off` 会让评分接口长等待被截断，
漏了 `^/(v2|v3)/` 反代则 crawler 无法写入。

1. **各自本地 SQLite**（最简单）：爬虫 `news.sqlite`、用户 `users.sqlite`，零共享。
2. **共享一个 libSQL**：两边 `LIBSQL_URL` 指向同一地址，表不重叠，互不影响。
3. **各自独立 libSQL**：完全隔离，适合按服务独立扩容与备份。

> 注意：`u003` 迁移的索引回填，只在用户服务自己的库里存在 `news_items` 时执行。如果历史数据原在共享库、之后才拆成独立库，需要先把 `user_news_states` 导出再导入用户库——`source/title/url` 已在列里，导入即可。

### 7.4 必须检查的四件事

1. **HTTPS**：前端是 https 时两个 API 也必须 https，否则浏览器会拦截混合内容。
2. **CORS**：直连模式确认 `ALLOWED_DOMAIN` 覆盖前端域名；同域反代模式不涉及。
3. **时钟**：JWT 与 nonce 依赖服务器时间，两台机器都要开 NTP。
4. **防火墙**：6690 与 8091 只绑 `127.0.0.1`；对外只开 18443。爬虫无端口，纯出站。
