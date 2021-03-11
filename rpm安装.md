### 安装

`rpm`安装直接使用命令安装即可：

```bash
rpm -ivh ckman-1.2.5.x86_64.rpm
```

安装完成后，在`/etc/ckman`目录下，会生成工作目录（日志和配置文件等都在该目录下）。

### 启动

`rpm`方式安装的`ckman`有两种启动方式：

#### 方式一：

```bash
/usr/local/bin/ckman -c=/etc/ckman/conf/ckman.yaml -p=/run/ckman/ckman.pid -l=/var/log/ckman/ckman.log -d
```

#### 方式二：

```bash
systemctl start ckman
```

## 