参考文档： http://www.eryajf.net/2468.html

>   node_exporter和prometheus不一定要部署在同一台主机，在prometheus的配置文件中指定监控的node_exporter即可。
>
>   ```yaml
>   static_configs:
>       - targets: ['localhost:9100']
>   ```
>
>   node_exporter一般是用来监控系统性能指标的，因此一般是配置在各个节点上。
>
>   prometheus和ckman不一定要配置在同一台主机，在ckman配置文件中指定prometheus的地址和端口即可。
>
>   ```yaml
>   prometheus:
>     hosts:
>       - 192.168.21.73:9090
>   ```
