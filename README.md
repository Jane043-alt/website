# 同人本拼团 · 个人仓库 —— 云服务器部署手册

目标：把系统放到一台云服务器上，配好域名和 HTTPS，让群里的人在任何设备、任何网络都能打开。

下面以 **Ubuntu 22.04 / 24.04 轻量应用服务器**（腾讯云 / 阿里云 / 华为云均可，2 核 2G 起步就够）为例。
其他发行版把 `apt` 换成 `dnf`/`yum` 即可，步骤一致。

目录顺序：① 买机器 → ② 装环境 → ③ 传代码 → ④ 传数据 → ⑤ 配环境变量 →
⑥ 开机自启 → ⑦ Nginx + HTTPS → ⑧ 安全检查 → ⑨ 日常备份/更新

---

## 0. 先在本机打包数据（Windows 上执行）

```bash
cd "C:/Users/DELL/WorkBuddy/2026-12-02-00-38-05"
bash deploy/pack-local.sh
```

会生成 `deploy/wh-data-YYYYMMDD.tar.gz`，里面是：

- `warehouse.db` —— 808 条商品 + 账号（已做 WAL 检查点，可安全拷贝）
- `covers/` —— 808 张封面（会自动剔除目录里的源表格 `切本记录.xlsx`）

体积约 120 MB，用 `scp` 传到服务器即可。

---

## 1. 买服务器 + 域名

| 项目 | 建议 |
| --- | --- |
| 配置 | 2 核 2G / 40G 系统盘（SQLite + 808 张图完全够） |
| 系统 | Ubuntu 24.04 LTS |
| 带宽 | 3-5 Mbps 足够（页面很小，主要是封面图） |
| 安全组 | 只放行 **22 / 80 / 443**，不要放行 3001 |
| 域名 | 买个域名，加一条 A 记录：`wh.你的域名.com` → 服务器公网 IP |

> 国内服务器用域名提供 Web 服务需要 **ICP 备案**，备案没下来之前 80/443 会被拦。
> 想跳过备案：用中国香港/新加坡的轻量服务器，或先用第 2 节的临时隧道试。

---

## 2. 装运行环境

```bash
# Node.js 22（项目要求 >= 18.17）
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs git nginx sqlite3

node -v    # v22.x
```

> `better-sqlite3` 是原生模块，**必须在服务器上重新安装依赖**，不能把本机的 `node_modules` 直接拷过去。

---

## 3. 传代码

建一个专用账号跑服务（不要用 root）：

```bash
sudo adduser --disabled-password --gecos "" wh
sudo mkdir -p /opt/wh && sudo chown wh:wh /opt/wh
```

在**本机**执行（把 IP 换成你的）：

```bash
cd "C:/Users/DELL/WorkBuddy/2026-12-02-00-38-05"

# 只传运行需要的部分，node_modules / 数据库 / 封面都不传
tar -czf wh-code.tar.gz \
  --exclude=node_modules --exclude=client/node_modules --exclude=server/data \
  --exclude=deploy/wh-data-*.tar.gz --exclude=client/dist \
  .

scp wh-code.tar.gz root@服务器IP:/tmp/
```

在**服务器**上解包并安装依赖：

```bash
sudo -u wh tar -xzf /tmp/wh-code.tar.gz -C /opt/wh
cd /opt/wh
sudo -u wh npm install --omit=dev
```

### 构建前端

两种做法，任选：

**A. 服务器上构建（推荐，一次搞定）**

```bash
cd /opt/wh/client
sudo -u wh npm install
sudo -u wh npm run build      # 产物在 client/dist
```

**B. 本机构建好再传**（服务器内存小、或装不上 vite 时用）

```bash
# 本机
cd "C:/Users/DELL/WorkBuddy/2026-12-02-00-38-05"
npm run build
scp -r client/dist root@服务器IP:/opt/wh/client/
sudo chown -R wh:wh /opt/wh/client/dist     # 在服务器上执行
```

---

## 4. 传数据

```bash
# 本机
scp deploy/wh-data-YYYYMMDD.tar.gz root@服务器IP:/tmp/

# 服务器
sudo mkdir -p /opt/wh/data
sudo tar -xzf /tmp/wh-data-YYYYMMDD.tar.gz -C /opt/wh
sudo chown -R wh:wh /opt/wh/data
ls /opt/wh/data          # 应该有 warehouse.db 和 covers/
ls /opt/wh/data/covers | wc -l    # 应该是 808
```

---

## 5. 配置环境变量

```bash
sudo -u wh cp /opt/wh/deploy/env.production.example /opt/wh/.env
sudo -u wh nano /opt/wh/.env     # 改域名和 REGISTER_CODE
```

关键几项：

| 变量 | 值 | 说明 |
| --- | --- | --- |
| `NODE_ENV` | `production` | 必须，否则不托管前端、Cookie 不加密传输 |
| `HOST` | `127.0.0.1` | 只让 Nginx 反代访问，3001 不对外 |
| `DB_FILE` | `/opt/wh/data/warehouse.db` | |
| `COVER_DIR` | `/opt/wh/data/covers` | |
| `TRUST_ORIGIN` | `https://wh.你的域名.com` | **必须和实际访问地址完全一致**，否则提交表单会被 CSRF 校验拦下 |
| `REGISTER_CODE` | 自己设一串 | 设了之后团员注册要多填一个码，防止陌生人试 cn |

---

## 6. 开机自启（systemd）

```bash
sudo cp /opt/wh/deploy/wh.service /etc/systemd/system/wh.service
sudo nano /etc/systemd/system/wh.service   # 确认 User / WorkingDirectory / node 路径
sudo systemctl daemon-reload
sudo systemctl enable --now wh
sudo systemctl status wh --no-pager
```

看到 `封面目录: /opt/wh/data/covers` 就对了。此时本机可用：

```bash
curl http://127.0.0.1:3001/api/health
```

排错看日志：`sudo journalctl -u wh -f`

---

## 7. Nginx 反向代理 + HTTPS

```bash
sudo cp /opt/wh/deploy/nginx.conf /etc/nginx/sites-available/wh
sudo nano /etc/nginx/sites-available/wh       # 把 wh.example.com 换成你的域名
sudo ln -s /etc/nginx/sites-available/wh /etc/nginx/sites-enabled/wh
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

先确认 `http://你的域名` 能打开，再上证书：

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d wh.你的域名.com
```

certbot 会自动写入 443 证书并把 80 跳转到 HTTPS。验证续期：

```bash
sudo certbot renew --dry-run
```

**注意 Nginx 里两个参数**（`deploy/nginx.conf` 已写好）：

- `client_max_body_size 220m;` —— 带封面的 Excel 有 100 多 MB，不改会返回 413
- `proxy_read_timeout 300s;` —— 导入解析要十几秒，太短会 504

---

## 8. 安全检查（上线前必做）

1. **改掉默认密码**：登录后让群主/仓库账号改密码（现在还是 `owner123456` / `store123456`）。
2. **设置 `REGISTER_CODE`**：否则任何知道域名的人，只要猜中名册里的 cn 就能注册。
3. **确认 3001 不对外**：`ss -lntp | grep 3001` 应显示 `127.0.0.1:3001`。云安全组里也不要开。
4. **确认 HTTPS 生效**：浏览器地址栏有锁，`http://` 会自动跳 `https://`。
5. 想更稳妥：`sudo ufw allow 22,80,443/tcp && sudo ufw enable`。

---

## 9. 备份与更新

### 每日备份数据库

```bash
sudo cp /opt/wh/deploy/backup.sh /opt/wh/backup.sh
sudo chmod +x /opt/wh/backup.sh
sudo crontab -e
# 每天 4:10 备份，保留 30 天
10 4 * * * /opt/wh/backup.sh >> /var/log/wh-backup.log 2>&1
```

备份文件（`.db.gz`）在 `/opt/wh/backups/`。封面目录建议另外用对象存储或网盘同步，图片丢了不好补。

### 更新代码

```bash
# 本机打完包传上去，或服务器上 git pull
cd /opt/wh
sudo -u wh npm install --omit=dev
cd client && sudo -u wh npm run build && cd ..
sudo systemctl restart wh
```

---

## 常见问题

| 现象 | 原因 / 处理 |
| --- | --- |
| 打开是 502 | 服务没起来：`systemctl status wh`、`journalctl -u wh -n 50` |
| 登录成功但一操作就 403 | `TRUST_ORIGIN` 和实际域名不一致（含 `https://`、有无 `www`） |
| 上传 Excel 报 413 | Nginx `client_max_body_size` 太小 |
| 上传后转圈很久然后 504 | `proxy_read_timeout` 太短，或服务器内存不足（导入 100MB 表约需 1G 内存） |
| 封面全是裂图 | `COVER_DIR` 不对，或 `data/covers` 权限不是 `wh` |
| 抓取链接提示没有 Playwright | 可选功能。`cd /opt/wh && sudo -u wh npm i playwright && sudo -u wh npx playwright install --with-deps chromium` |
| 备案没下来打不开 | 国内机器 80/443 未备案会被拦，换香港节点或等备案 |

---

## 只想先给几个人试试？（不买服务器）

用 Cloudflare 隧道，5 分钟、免费，适合试水：

```bash
# 本机（Windows，管理员 PowerShell）
winget install --id Cloudflare.cloudflared
cloudflared tunnel --url http://localhost:3001
```

输出的 `https://xxx.trycloudflare.com` 就是公网地址，手机流量也能开。
缺点：**你这台电脑必须一直开着**，链接每次重启会变；想固定域名需要自己的域名托管到 Cloudflare。
