# 0.	系统准备

+ **注意：DOMjudge 评测系统不支持 Windows 操作系统，请在 Linux 操作系统上部署**



### 设置 Linux Control Groups (cgroups)

编辑 /etc/default/grub 文件（需要sudo权限）

```bash
sudo vim /etc/default/grub
```

在 GRUB_CMDLINE_LINUX_DEFAULT 项目后面添加以下内容：

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet cgroup_enable=memory swapaccount=1 isolcpus=2 systemd.unified_cgroup_hierarchy=0"
```

重载 grub 配置文件

```bash
sudo update-grub
```

重启系统

# 1.	安装 docker 和 docker-compose

请 **务必** 参照 docker 官方部署文档安装 docker

https://docs.docker.com/engine/install/

和 docker-compose

https://docs.docker.com/compose/install/

接下来，我们在 `/etc/docker-compose/` 目录下设置 docker-compose 项目，使得之后在此文件夹里的 docker-compose 项目都可以通过系统服务来进行管理

```bash
sudo mkdir -p /etc/docker-compose
```

接下来设置系统服务

创建 `/etc/systemd/system/docker-compose@.service` 文件并添加以下内容：

```
[Unit]
Description=%i service deployed with docker compose
Requires=docker.service
After=docker.service

[Service]
user=root
Type=simple
WorkingDirectory=/etc/docker-compose/%i
ExecStart=/usr/local/bin/docker compose up --remove-orphans

[Install]
WantedBy=multi-user.target
```

重新载入系统服务配置文件

```bash
sudo systemctl daemon-reload
```

至此准备工作已经完成

# 2.	部署 DOMjudge

## （1）clone 本仓库到 `/etc/docker-compose/` 文件夹

```bash
cd /etc/docker-compose/
sudo git clone https://github.com/SirlyDreamer/domjudge-compose.git domjudge
```

## （2）初始化 DOMjudge 系统和数据库

**[必须]**首先修改用于设置数据库密钥的配置文件 `database.secret`

生成两个强密码，替换 `<GENERATE A STRONG PASSWORD>` 的内容

然后只运行数据库和后端系统，以获取判题机 judgehost 的密钥

```
sudo docker compose up -d dj-mariadb domserver
```

获取 judgehost 的密钥

```bash
sudo docker exec -it domserver cat /opt/domjudge/domserver/etc/restapi.secret
```

用获取到的密钥替换 `judgehost.secret` 文件中 `<GET THIS FROM TERMINAL>` 的内容

## （3）启动判题机

系统默认会创建四个判题机，请根据需要设置判题机的个数，最好不要超过CPU的核心数量

修改 `docker-compose.yml` 中 judgehost 服务中 deploy 项的 replicas 值，即可指定判题机个数

```yaml
...
  judgehost:
  ...
      deploy:
          ...
          replicas: 4 # CHANGE THIS
          ...
...
```

然后运行指令启动所有服务

```bash
sudo docker compose up -d
```

浏览器输入部署机器的 IP 地址即可访问 DOMjudge

管理员账户：admin

密码需要通过命令行获取

```bash
sudo docker exec -it domserver cat /opt/domjudge/domserver/etc/initial_admin_password.secret
```

确定 DOMjudge 可以正常使用后，我们创建系统服务以设置开机启动

```bash
sudo systemctl enable docker-compose@domjudge.service
```

至此，DOMjudge系统已经部署完成