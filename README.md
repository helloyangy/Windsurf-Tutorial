# WindsurfAPI 部署指南

Windsurf 现在有 Free 方案，还是很香的，注册仅需要一个邮箱。

![Windsurf注册](./_resources/61b5c48e319276b926ff2268c6941d7b.png)

**项目地址：** https://github.com/dwgx/WindsurfAPI

---

## 服务器推荐

推荐服务器部署，不要选择国内地区，实现24小时调用自由，还可以共享给朋友、同事等。

| 配置 | 价格 | 带宽 | 流量 | 推荐地区 |
|------|------|------|------|----------|
| 2核4G / 60GB SSD | 199元/年 | 30M | 1.5T/月 | 首尔 |

> **提示：** 系统选 Linux，可以同样价格续费。
>
> **购买地址：** https://curl.qcloud.com/oyWDLkRJ

![服务器购买](./_resources/22afd9f9fcd8e64750c52595659bbf66.png)

---

## 部署步骤

### 1. Ubuntu 24 系统安装 Docker

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run hello-world
```

![Docker安装完成](./_resources/d7d4d40767f0c4696dcc2c3aac3e1897.png)

### 2. 克隆项目并进入目录

```bash
git clone https://github.com/dwgx/WindsurfAPI.git
cd WindsurfAPI
```

![克隆项目](./_resources/0aade33af2e4eb46f527b33318a25442.png)

### 3. 复制环境变量模板

```bash
sudo cp .env.example .env
```

![复制环境变量](./_resources/9bb9909a88a69484302dd5c78d4fa66e.png)

### 4. 设置登录密码

```bash
sudo echo 'DASHBOARD_PASSWORD=123456' >> .env
```

> **注意：** `123456` 只是示例，**请务必使用强密码**！

![设置密码](./_resources/b94ef5ce554782771c337dcd76f10f8e.png)

### 5. 启动容器

```bash
sudo docker compose up -d --build
```

![启动容器](./_resources/5f0661558d747da4415cf2eec4c44676.png)

### 6. 访问 Dashboard

浏览器访问以下地址并输入登录密码：

```
http://<你的服务器IP>:3003/dashboard
```

> **注意：** 确保服务器安全组和防火墙已开放 `3003` 端口。

![Dashboard登录](./_resources/df8c9beaeb1acc137f606510c3006998.png)

### 7. 登录取号

![登录取号](./_resources/1338feb769e86a2300f04cab37171176.png)

### 8. 完成

![部署成功](./_resources/e5e2886ab80042c1008485d0ed2608c4.png)

---

## API 信息

| 项目 | 地址/名称 |
|------|-----------|
| 接口 | `http://<你的服务器IP>:3003/v1` |
| 模型 | `gemini-2.5-flash` |