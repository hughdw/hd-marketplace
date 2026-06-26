# 对话知识提炼 — Docker 容器启动问题排查

---

## Docker volume 挂载 UID 不匹配导致文件权限拒绝

### 问题定义
使用 `docker-compose` 启动容器时，容器因文件权限问题退出（Exit 1），挂载的宿主机目录无法被容器内进程写入，导致应用启动失败。

### 适用场景
- 通过 `volumes` 将宿主机目录挂载到容器内的场景
- 容器内的应用需要对挂载目录进行写操作
- 宿主机用户 UID 与镜像中默认用户 UID 不一致
- 典型镜像：`node:*-alpine`、`python:*-alpine` 等预定义非 root 用户的镜像
- 环境：macOS / Linux，Docker Compose

### 最终结论
容器内默认用户（如 `node`，UID 1000）与宿主机目录所有者（UID 501 或其他）不一致，导致即便是同一"用户名"（如都是 `node`），容器内进程仍无权写入挂载目录。**解决方法不是在 Dockerfile 中简单写 `USER node`，而是在镜像中创建一个 UID 与宿主机目录所有者完全一致的用户，然后用该用户运行应用。**

### 解决方案

**排查步骤：**

1. 获取宿主机挂载目录的所有者 UID：
   ```bash
   id -u
   ls -la ./data
   ```

2. 进入容器手动运行应用，捕获真实错误信息：
   ```bash
   docker run -it --rm -v $(pwd)/data:/app/data myapp sh
   # 进入容器后手动执行启动命令
   node server.js
   ```

3. 确认错误为 `EACCES: permission denied` 即权限问题后，对比宿主机 UID 与容器内用户 UID。

**修复方法（Dockerfile）：**

```dockerfile
FROM node:18-alpine
WORKDIR /app

# 创建与宿主机相同 UID 的用户（假设宿主机 UID 为 501）
RUN addgroup -g 501 appgroup && adduser -u 501 -G appgroup -D appuser

COPY package*.json ./
RUN npm ci --only=production
COPY . .

USER appuser
CMD ["node", "server.js"]
```

**备选方案：**
- 在 `docker-compose.yml` 中使用 `user: "${UID}:${GID}"` 动态传入宿主机 UID/GID
- 将数据目录放在 Docker volume（非 bind mount）中，由 Docker 自动管理权限

### 关键推理/修正点
对话中经历了两次修正：

1. **第一次建议**：在 Dockerfile 中加 `USER node` —— 使用镜像自带的 `node` 用户。**失败原因**：虽然用户名是 `node`，但 `node:18-alpine` 镜像中 `node` 用户的 UID 固定为 1000，而宿主机目录所有者 UID 为 501，UID 不匹配，权限问题依然存在。

2. **最终修正**：Linux 文件权限判断依据的是 **UID 而非用户名**。必须通过 `adduser -u <宿主机UID>` 显式创建一个 UID 与宿主机完全一致的用户，才能让容器内进程具备对 bind mount 目录的写权限。

### 注意事项
- `chmod 777` 虽可快速绕过，但引入安全风险，不推荐用于生产环境
- `host.docker.internal` 仅在 Docker Desktop for Mac/Windows 上可用，Linux 上需使用 `--add-host` 或宿主机实际 IP
- 如果团队内开发者 UID 不同，硬编码 UID 的 Dockerfile 不具有可移植性；建议用构建参数 `ARG USER_UID` 动态传入

### 标签
Docker, docker-compose, 权限, EACCES, UID 映射, bind mount

---

## 容器内 localhost 指向容器自身而非宿主机

### 问题定义
在容器化的应用配置中，使用 `localhost` 作为数据库地址，但 `localhost` 在容器内指向容器自身，导致无法连接到运行在宿主机上的数据库服务。

### 适用场景
- 应用以容器方式运行，数据库或其他服务运行在宿主机上
- 在 `docker-compose.yml` 或 `.env` 中配置的连接地址包含 `localhost` 或 `127.0.0.1`
- 开发环境使用 Docker Desktop（Mac/Windows），生产环境可能有所不同

### 最终结论
容器有自己独立的网络命名空间。容器内的 `localhost`（127.0.0.1）指向容器自身的回环接口，而不是宿主机。要访问宿主机上的服务，需使用 Docker 提供的特殊 DNS 名称 `host.docker.internal`。

### 解决方案

**Mac/Windows（Docker Desktop）：**

将连接字符串中的 `localhost` 替换为 `host.docker.internal`：

```yaml
# docker-compose.yml
environment:
  - DATABASE_URL=postgres://host.docker.internal:5432/mydb
```

**Linux：**

`host.docker.internal` 在 Linux 上默认不可用，可使用以下替代方案：
- Docker 20.10+ 启动时添加 `--add-host=host.docker.internal:host-gateway`
- 在 `docker-compose.yml` 中配置 `extra_hosts`：
  ```yaml
  extra_hosts:
    - "host.docker.internal:host-gateway"
  ```
- 直接使用宿主机在 docker0 网桥上的 IP（通常为 `172.17.0.1`）

**更推荐的做法：**
如果数据库也通过 Docker 运行，将两者放入同一个 Docker 网络，使用服务名互相访问：
```yaml
services:
  app:
    environment:
      - DATABASE_URL=postgres://db:5432/mydb
  db:
    image: postgres:15
```

### 关键推理/修正点
无。该问题在对话中一次性定位并解决，未经历修正迭代。

### 注意事项
- 本例中该问题不是导致容器启动失败的直接原因（权限问题才是），但在容器正常启动后会因为连接不上数据库而报错
- 两个问题是独立的：修复 UID 问题使容器能启动，修复 localhost 问题使应用能连接数据库
- `host.docker.internal` 解析到的 IP 在不同 Docker 版本和平台上可能不同，建议查阅对应版本的官方文档

### 标签
Docker, 网络, localhost, host.docker.internal, 数据库连接, 容器网络

---

| 编号 | 问题标题 | 是否值得沉淀 | 原因 | 标签 |
|------|---------|-------------|------|------|
| 1 | Docker volume 挂载 UID 不匹配导致文件权限拒绝 | 是 | 高频典型问题，排查路径和修正链条清晰，解决方案可操作，适用于任何涉及 bind mount 写操作的容器化场景 | Docker, 权限, EACCES, UID 映射, bind mount |
| 2 | 容器内 localhost 指向容器自身而非宿主机 | 是 | Docker 网络入门必知概念，开发者易踩的坑，解决方案明确，覆盖不同平台 | Docker, 网络, localhost, host.docker.internal, 容器网络 |
