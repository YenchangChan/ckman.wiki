## ckman 支持的接口

| 接口                                        | method   | 说明                  |
| ------------------------------------------- | -------- | --------------------- |
| `/api/login`                                | `POST`   | 登录                  |
| `/api/logout `                              | `PUT`    | 退出登录              |
| `/api/v1/ck/cluster`                        | `GET`    | 获取所有集群信息      |
| `/api/v1/ck/cluster`                        | `PUT`    | 更新集群信息          |
| `/api/v1/ck/cluster`                        | `POST`   | 导入集群              |
| `/api/v1/ck/cluster/{clusterName}`          | `DELETE` | 删除集群              |
| `/api/v1/ck/destroy/{clusterName}`          | `PUT`    | 销毁集群              |
| `/api/v1/ck/get/{clusterName}`              | `GET`    | 获取指定集群的信息    |
| `/api/v1/ck/node/{clusterName}`             | `POST`   | 增加节点              |
| `/api/v1/ck/node/{clusterName}`             | `DELETE` | 删除节点              |
| `/api/v1/ck/open_sessions/{clusterName}`    | `GET`    | 获取有效`session`个数 |
| `/api/v1/ck/query/{clusterName}`            | `GET`    | 执行`Query`           |
| `/api/v1/ck/rebalance/{clusterName}`        | `PUT`    | `Rebanlance`集群数据  |
| `/api/v1/ck/slow_sessions/{clusterName}`    | `GET`    | 获取慢`SQL`查询       |
| `/api/v1/ck/start/{clusterName}`            | `PUT`    | 启动集群              |
| `/api/v1/ck/stop/{clusterName}`             | `PUT`    | 停止集群              |
| `/api/v1/ck/table/{clusterName}`            | `GET`    | 描述表                |
| `/api/v1/ck/table/{clusterName}`            | `PUT`    | 更新表                |
| `/api/v1/ck/table/{clusterName}`            | `POST`   | 创建表                |
| `/api/v1/ck/table/{clusterName}`            | `DELETE` | 删除表                |
| `/api/v1/ck/table_metric/{clusterName}`     | `GET`    | 获取表集群信息        |
| `/api/v1/ck/upgrade/{clusterName}`          | `PUT`    | 升级集群              |
| `/api/v1/config`                            | `GET`    | 获取配置              |
| `/api/v1/config`                            | `PUT`    | 修改配置              |
| `/api/v1/deploy/ck`                         | `POST`   | 部署`ck`              |
| `/api/v1/metric/query`                      | `GET`    | 获取`query`指标       |
| `/api/v1/metric/query_range`                | `GET`    | 获取范围指标          |
| `/api/v1/package`                           | `GET`    | 获取安装包列表        |
| `/api/v1/package`                           | `POST`   | 上传安装包            |
| `/api/v1/package`                           | `DELETE` | 删除安装包            |
| `/api/v1/zk/replicated_table/{clusterName}` | `GET`    | 获取复制表状态        |
| `/api/v1/zk/status/{clusterName}`           | `GET`    | 获取集群状态          |

## 登录

`ckman`默认的登录名为`ckman`， 密码为` Ckman123456!`

登陆成功后会得到一个`token`，该`token`在1个小时内有效，`token`失效后需要重新登录。

登陆成功后会进入如下所示的主页：

![](https://github.com/YenchangChan/ckman/blob/main/docs/img/image-20210301131043176.png)

在主页上，除了有创建集群和导入集群等操作按钮外，还有集群展示的列表。

这个集群列表是通过`ckman`工作目录下`conf/clusters.json`文件导入进来的。主要展示集群名、是否支持副本、节点ip、节点数量、zk节点等信息。

重点说下`clusters.json`这个文件。

如下所示，为一个`clusters.json` 的示例文件。

```json
{
  "ck_cluster_config_version": 5,	# 配置版本，如果配置了多中心部署，会从nacos上同步集群配置，版本号大的会覆盖版本号小的
  "test": {		#集群名称
    "mode": "import",	#集群的模式，import表示是导入的集群，还有deploy，表示是通过部署的，import的集群只能查看，不能操作，deploy的集群可以查看和操作
    "hosts": [	#ck节点ip列表
      "192.168.101.40",
      "192.168.101.41",
      "192.168.101.42",
      "192.168.101.57"
    ],    #ck节点的hostname
    "names": [
      "vm10140",
      "vm10141",
      "vm10142",
      "zhanglei01"
    ],
    "port": 9000,	 #ck节点的端口
    "user": "eoi",   #ck用户
    "password": "123456",   #ck密码
    "database": "default",  #访问的数据库
    "cluster": "test",      #集群的名字
    "zkNodes": [       #zk的ip列表
      "192.168.101.40",
      "192.168.101.41",
      "192.168.101.42"
    ],
    "zkPort": 2181,		#zk的端口
    "isReplica": true,  #是否支持副本
    "version": "20.8.5.45",  #ck版本
    "sshUser": "",      #ssh连接节点主机的用户名，如果是import的集群，此处为空
    "sshPassword": "",  #ssh连接节点主机的密码
    "shards": [			#分片信息，以下表示2分片2副本
      {
        "replicas": [   #副本信息
          {
            "ip": "192.168.101.40",
            "hostname": "vm10140"
          },
          {
            "ip": "192.168.101.41",
            "hostname": "vm10141"
          }
        ]
      },
      {
        "replicas": [
          {
            "ip": "192.168.101.42",
            "hostname": "vm10142"
          },
          {
            "ip": "192.168.101.57",
            "hostname": "zhanglei01"
          }
        ]
      }
    ],
    "path": ""    #存放数据的路径，如果是import的集群，为空
  }
}
```

每次对集群进行操作（增加、删除、修改、`rebanlance`等），都会修改`clusters.json`这个文件，相应的`ck_cluster_config_version`都会发生变化。