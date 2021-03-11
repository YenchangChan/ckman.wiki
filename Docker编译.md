鉴于编译环境的诸多依赖，配置起来可能比较麻烦，因此也提供了docker编译的方式，直接运行下面的命令即可：

```bash
make docker-build VERSION=1.2.5
```

如果想利用docker编译rpm版本，可以先进入docker环境，再编译：

```bash
make docker-sh
make rpm
```

