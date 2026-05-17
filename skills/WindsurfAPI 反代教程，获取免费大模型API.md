Windsurf 现在有 Free 方案，还是很香的，注册仅需要一个邮箱。

![61b5c48e319276b926ff2268c6941d7b.png](../_resources/61b5c48e319276b926ff2268c6941d7b.png)

项目地址：https://github.com/dwgx/WindsurfAPI

推荐服务器部署，不要选择国内地区，实现24小时调用自由，还可以共享给朋友，同事等。

腾讯云国外价格是199元一年，2核4G30M带宽，60GBSSD盘 1.5T月流量，推荐首尔地区↓↓↓，系统选Linux，可以同样价格续费。

购买地址：https://curl.qcloud.com/oyWDLkRJ

![22afd9f9fcd8e64750c52595659bbf66.png](../_resources/22afd9f9fcd8e64750c52595659bbf66.png)

**教程**

1.Ubuntu24系统安装Docker

```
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

![d7d4d40767f0c4696dcc2c3aac3e1897.png](../_resources/d7d4d40767f0c4696dcc2c3aac3e1897.png)

2.克隆项目并进入目录

```
git clone https://github.com/dwgx/WindsurfAPI.git
cd WindsurfAPI
```

![0aade33af2e4eb46f527b33318a25442.png](../_resources/0aade33af2e4eb46f527b33318a25442.png)

3.复制环境变量模板

```
sudo cp .env.example .env
```

![9bb9909a88a69484302dd5c78d4fa66e.png](../_resources/9bb9909a88a69484302dd5c78d4fa66e.png)

4.填入密码

```
sudo echo 'DASHBOARD_PASSWORD=123456' >> .env
```

123456是示例，一定要强密码！！！

![b94ef5ce554782771c337dcd76f10f8e.png](../_resources/b94ef5ce554782771c337dcd76f10f8e.png)

5.启动容器

```
sudo docker compose up -d --build
```

![5f0661558d747da4415cf2eec4c44676.png](../_resources/5f0661558d747da4415cf2eec4c44676.png)

6.浏览器访问，并输入登录密码

```
http://你的服务器IP:3003/dashboard
```

需要安全组，防火墙已开放 3003

![df8c9beaeb1acc137f606510c3006998.png](../_resources/df8c9beaeb1acc137f606510c3006998.png)

7.登录取号

![1338feb769e86a2300f04cab37171176.png](../_resources/1338feb769e86a2300f04cab37171176.png)

8.成功

![e5e2886ab80042c1008485d0ed2608c4.png](../_resources/e5e2886ab80042c1008485d0ed2608c4.png)

接口：http://你的服务器IP:3003/v1

模型：gemini-2.5-flash