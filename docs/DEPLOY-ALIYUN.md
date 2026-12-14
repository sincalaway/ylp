# 御洛平部署到阿里云 ECS（详细指南）

本指南面向 **阿里云 ECS（中国内地地域）+ 域名 yuluoping.com（已备案 浙ICP备2026075855号-1）**，使用仓库自带的 Docker Compose 运行应用、Nginx 做反向代理并开启 HTTPS。全程约 30–60 分钟。

```
用户浏览器 ──HTTPS 443──▶ Nginx（ECS 宿主机）──▶ 127.0.0.1:3000 Docker 容器（Next.js）
                                                     └─ ./content 挂载到宿主机，数据持久化
```

---

## 0. 备案前提（务必先确认）

- 内地 ECS 用域名对外提供访问，**备案必须挂在阿里云名下**：
  - 如果 `浙ICP备2026075855号-1` 是在阿里云办理的 → 直接使用。
  - 如果是在其他云厂商办理的 → 需要在阿里云 [ICP 代备案管理系统](https://beian.aliyun.com/) 办理 **接入备案**，否则 80/443 访问会被拦截。
- 网站上线后 **30 日内** 需在 [全国互联网安全管理服务平台](https://beian.mps.gov.cn/) 办理 **公安联网备案**，拿到号码后可在页脚 ICP 号旁边补充（修改 `components/site-shell.tsx`）。
- 页脚已展示 ICP 备案号并链接到 `https://beian.miit.gov.cn/`，符合管局要求。

## 1. 购买与配置 ECS

| 项目 | 建议 |
| --- | --- |
| 地域 | 华东 1（杭州）/ 华东 2（上海）等内地地域（与备案主体省份无强制要求） |
| 规格 | **2 vCPU / 4 GiB**（最低 2 vCPU / 2 GiB + swap；构建全文索引峰值约 1 GB 内存） |
| 镜像 | **Ubuntu 22.04 / 24.04 64 位**（本文命令以 Ubuntu 为准；Alibaba Cloud Linux 3 见文末附录） |
| 系统盘 | ESSD 40 GiB 起 |
| 公网 | 分配公网 IPv4，带宽 3–5 Mbps 起（按固定带宽或按流量均可） |
| 登录 | 推荐 SSH 密钥对；或设置强密码 |

### 安全组规则（ECS 控制台 → 网络与安全 → 安全组 → 入方向）

| 端口 | 来源 | 用途 |
| --- | --- | --- |
| 22/TCP | 你自己的 IP（不要 0.0.0.0/0） | SSH |
| 80/TCP | 0.0.0.0/0 | HTTP（证书验证、跳转） |
| 443/TCP | 0.0.0.0/0 | HTTPS |

> 不要放行 3000 端口，应用只监听本机回环地址。

## 2. 域名解析（阿里云 云解析 DNS）

控制台 → 云解析 DNS → `yuluoping.com` → 添加记录：

| 记录类型 | 主机记录 | 记录值 |
| --- | --- | --- |
| A | `@` | ECS 公网 IP |
| A | `www` | ECS 公网 IP |

验证：本地执行 `ping yuluoping.com` 返回 ECS 公网 IP 即可（生效一般 1–10 分钟）。

## 3. 登录服务器并做基础准备

```bash
ssh root@<ECS公网IP>

# 更新系统（阿里云 Ubuntu 镜像默认已使用 mirrors.cloud.aliyuncs.com 内网源，速度很快）
apt update && apt -y upgrade

# 时区
timedatectl set-timezone Asia/Shanghai

# 内存 ≤ 4G 时建议加 4G swap，防止构建时 OOM
fallocate -l 4G /swapfile && chmod 600 /swapfile
mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
free -h
```

## 4. 安装 Docker、Nginx、Git

```bash
apt install -y docker.io docker-compose-v2 nginx git
systemctl enable --now docker nginx
docker --version && docker compose version
```

### 4.1 配置 Docker 镜像加速（内地服务器必做）

内地访问 Docker Hub 不稳定，构建时拉取 `node:22-alpine` 容易失败。

1. 打开阿里云控制台 → **容器镜像服务 ACR** → 镜像工具 → **镜像加速器**，复制你的专属地址（形如 `https://xxxxxx.mirror.aliyuncs.com`，ECS 上可用）。
2. 写入配置并重启：

```bash
mkdir -p /etc/docker
cat > /etc/docker/daemon.json <<'EOF'
{
  "registry-mirrors": ["https://xxxxxx.mirror.aliyuncs.com"],
  "log-driver": "json-file",
  "log-opts": { "max-size": "20m", "max-file": "3" }
}
EOF
systemctl daemon-reload && systemctl restart docker

# 测试能否拉取
docker pull node:22-alpine
```

> 若加速器仍拉取失败，可在本地或海外机器 `docker pull node:22-alpine` 后推送到你自己的 ACR 个人实例，再在 `.env` 里设置 `NODE_IMAGE=registry.cn-hangzhou.aliyuncs.com/<命名空间>/node:22-alpine`。

## 5. 获取代码

```bash
mkdir -p /srv && cd /srv
git clone https://github.com/sincalaway/ylp.git
cd ylp
```

GitHub 在内地偶尔很慢，可选：

- 重试几次，或使用 `git clone --depth 1` 只拉最新版本；
- 在本地电脑 `git clone` 后打包上传：`scp ylp.tar.gz root@<IP>:/srv/`，再 `tar xzf ylp.tar.gz`；
- 把仓库同步到 Gitee / 阿里云 Codeup 私有仓库，服务器从国内仓库拉取。

## 6. 配置环境变量

```bash
cp .env.example .env
openssl rand -hex 32        # 生成一串随机密钥，复制备用
nano .env
```

`.env` 填写示例：

```ini
ADMIN_PASSWORD=请换成至少12位的强密码
ADMIN_SESSION_SECRET=粘贴上面 openssl 生成的 64 位字符串
NEXT_PUBLIC_SITE_URL=https://yuluoping.com

# 内地构建加速：npm 依赖走国内镜像
NPM_REGISTRY=https://registry.npmmirror.com
```

```bash
chmod 600 .env   # 仅 root 可读
```

## 7. 构建并启动

```bash
cd /srv/ylp
docker compose up -d --build
```

- 首次构建约 5–10 分钟（安装依赖 + 生成医典阁全文索引）。
- 查看进度 / 日志：`docker compose logs -f`
- 检查是否启动成功：

```bash
docker compose ps
curl -I http://127.0.0.1:3000      # 返回 HTTP/1.1 200 即正常
```

> 容器内以 `node` 用户（uid 1000）运行。若后台上传/保存报权限错误，执行一次：`chown -R 1000:1000 /srv/ylp/content`

## 8. 配置 Nginx 反向代理

```bash
cat > /etc/nginx/sites-available/yuluoping <<'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name yuluoping.com www.yuluoping.com;

    client_max_body_size 22m;          # 后台上传书籍大小上限
    gzip on;
    gzip_types text/css application/javascript application/json image/svg+xml;

    location /_next/static/ {
        proxy_pass http://127.0.0.1:3000;
        expires 365d;
        add_header Cache-Control "public, immutable";
    }

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 120s;
    }
}
EOF

ln -sf /etc/nginx/sites-available/yuluoping /etc/nginx/sites-enabled/yuluoping
rm -f /etc/nginx/sites-enabled/default
nginx -t && systemctl reload nginx
```

此时浏览器访问 `http://yuluoping.com` 应能看到网站。

## 9. 开启 HTTPS

二选一：

### 方案 A：Let's Encrypt（免费、自动续期，推荐）

```bash
apt install -y certbot python3-certbot-nginx
certbot --nginx -d yuluoping.com -d www.yuluoping.com \
  --agree-tos -m 你的邮箱 --redirect
certbot renew --dry-run    # 测试自动续期
```

`--redirect` 会自动把 HTTP 跳转到 HTTPS。

### 方案 B：阿里云免费 SSL 证书

1. 控制台 → **数字证书管理服务** → SSL 证书 → 免费证书 → 申请（分别为 `yuluoping.com`、`www.yuluoping.com` 申请，DNS 验证会自动在云解析添加记录）。
2. 签发后下载 **Nginx** 格式，上传到服务器 `/etc/nginx/ssl/`。
3. 在上面的 Nginx 配置中追加：

```nginx
server {
    listen 443 ssl http2;
    server_name yuluoping.com www.yuluoping.com;
    ssl_certificate     /etc/nginx/ssl/yuluoping.com.pem;
    ssl_certificate_key /etc/nginx/ssl/yuluoping.com.key;
    client_max_body_size 22m;
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

并把 80 端口的 `server` 改为 `return 301 https://$host$request_uri;`。注意阿里云免费证书有效期较短，需要到期前手动更换。

### 可选：www 统一跳转到主域名

在 443 的配置里加：

```nginx
if ($host = www.yuluoping.com) { return 301 https://yuluoping.com$request_uri; }
```

## 10. 上线检查清单

- [ ] `https://yuluoping.com` 打开正常，浏览器显示锁形图标
- [ ] 页脚显示主办单位、ICP 备案号（点击跳转工信部）、公益服务热线
- [ ] `/admin` 用 `.env` 中的密码能登录，上传一本小书后能在医典阁看到
- [ ] `https://yuluoping.com/sitemap.xml`、`/robots.txt` 地址为正式域名
- [ ] 安全组没有放行 3000 端口

## 11. 日常维护

```bash
cd /srv/ylp

# 更新代码并重建（约 3–8 分钟，期间旧容器继续服务直到新容器启动）
git pull && docker compose up -d --build

# 清理旧镜像，释放磁盘
docker image prune -f

# 查看日志 / 重启
docker compose logs --tail 200
docker compose restart
```

- 后台新上传的书，需要执行一次「更新代码并重建」才会进入全文搜索。
- 服务器重启后容器会自动拉起（`restart: unless-stopped`）。

### 备份

内容与密钥都在宿主机：`/srv/ylp/content/` 和 `/srv/ylp/.env`。

```bash
# 每天 3 点打包 content 到 /srv/backup，保留 14 天
mkdir -p /srv/backup
crontab -e
# 加入一行：
0 3 * * * tar czf /srv/backup/content-$(date +\%F).tar.gz -C /srv/ylp content && find /srv/backup -name 'content-*.tar.gz' -mtime +14 -delete
```

另外可以在 ECS 控制台为系统盘创建 **自动快照策略**，或把备份同步到 OSS（`ossutil cp`）。

## 12. 常见问题

| 现象 | 处理 |
| --- | --- |
| 构建卡在 `pull node:22-alpine` / `TLS handshake timeout` | 检查第 4.1 步镜像加速器；或使用 `NODE_IMAGE` 指向自己的 ACR 镜像 |
| `pnpm install` 很慢或超时 | 确认 `.env` 里已设置 `NPM_REGISTRY=https://registry.npmmirror.com` 后重新 `docker compose up -d --build` |
| 构建时进程被杀（Killed / exit 137） | 内存不足，按第 3 步加 swap 或升级到 4 GiB |
| 浏览器提示「网站暂时无法访问 / 未备案」 | 备案未接入阿里云，见第 0 步 |
| 502 Bad Gateway | 容器未启动：`docker compose ps`、`docker compose logs`；确认 `curl 127.0.0.1:3000` 正常 |
| 后台上传失败 `413 Request Entity Too Large` | 调大 Nginx `client_max_body_size` |
| 后台保存提示无权限 | `chown -R 1000:1000 /srv/ylp/content` |
| HTTPS 证书申请失败 | 确认 A 记录已生效、安全组放行 80 |

## 附录：Alibaba Cloud Linux 3 / CentOS 系安装 Docker 与 Nginx

```bash
dnf -y install dnf-plugins-core git nginx
dnf config-manager --add-repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
dnf -y install docker-ce docker-ce-cli containerd.io docker-compose-plugin
systemctl enable --now docker nginx
```

该系统的 Nginx 站点配置放在 `/etc/nginx/conf.d/yuluoping.conf`（没有 sites-available 目录），其余步骤相同；证书可用 `dnf install certbot python3-certbot-nginx`（需 EPEL）或直接使用方案 B。
