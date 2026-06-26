# Docker 容器启动故障排查：Volume 挂载权限与网络寻址

## 知识条目 1：Docker Volume 挂载时的 UID 不匹配导致权限拒绝

### 问题现象
- `docker-compose up` 启动后容器立即退出，状态码 `Exited (1)`
- 日志中无明确错误信息
- 手动进入容器执行启动命令后，出现 `Error: EACCES: permission denied` 错误

### 根因分析
容器内运行进程的用户 UID 与宿主机上挂载目录的 owner UID 不一致时，容器内进程无权读写挂载目录中的文件。

典型场景：
- `node:18-alpine` 镜像中 `node` 用户的 UID 为 `1000`
- macOS 宿主机普通用户的 UID 通常为 `501`
- 宿主机 `./data` 目录 owner 为 UID `501`，容器内 UID `1000` 无法写入

### 排查方法
1. 在宿主机上执行 `id -u` 获取当前用户 UID
2. 执行 `ls -la ./data` 查看挂载目录的 owner UID
3. 确认镜像内运行用户的 UID（查阅镜像文档或进入容器执行 `id -u`）

### 解决方案
在 Dockerfile 中创建一个与宿主机 UID 相同的用户，并以该用户运行应用：

```dockerfile
FROM node:18-alpine
WORKDIR /app
# 创建与宿主机相同 uid 的用户（此处以 uid 501 为例）
RUN addgroup -g 501 appgroup && adduser -u 501 -G appgroup -D appuser
COPY package*.json ./
RUN npm ci --only=production
COPY . .
# 切换到匹配宿主机 uid 的用户
USER appuser
CMD ["node", "server.js"]
```

### 关键要点
- 不要使用 `chmod 777` 来绕过权限问题，这会引入安全风险
- 不同基础镜像的用户 UID 可能不同，需查阅镜像文档确认
- 该问题在本机开发（volume 挂载本地目录）时高发，生产环境通常无此问题

---

## 知识条目 2：Docker 容器内 localhost 指向容器自身而非宿主机

### 问题现象
容器内应用通过 `localhost` 连接数据库等宿主机服务时连接失败。

### 根因分析
Docker 容器拥有独立的网络命名空间。在容器内部，`localhost`（`127.0.0.1`）指向的是容器自身的回环接口，而非宿主机。因此容器内配置 `DATABASE_URL=postgres://localhost:5432/mydb` 会尝试连接容器内部的 5432 端口，而不是宿主机上的数据库服务。

### 解决方案

| 平台 | 连接地址 |
|------|----------|
| macOS / Windows (Docker Desktop) | `host.docker.internal` |
| Linux | `host.docker.internal`（Docker 20.10+，需添加 `--add-host`）或宿主机 IP |

修正后的环境变量配置：

```yaml
environment:
  - DATABASE_URL=postgres://host.docker.internal:5432/mydb
```

### 关键要点
- 该问题与 volume 权限问题相互独立，需分别排查
- 容器编排场景中，不同容器间的服务发现应使用服务名（如 Docker Compose 的 service name），而非 localhost
- 生产环境中数据库通常作为独立容器运行，应使用容器网络内的服务名进行寻址
