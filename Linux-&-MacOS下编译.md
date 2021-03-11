### 编译环境配置

1.  安装Node.js

由于ckman将前端代码静态嵌入到了server中，因此需要安装Node.js以编译前端代码：

MacOS上安装Node.js:

```bash
brew install node
```

Linux下安装Node.js:

```bash
yum install -y nodejs
```

安装完成后，在frontend目录下执行：

```
cd frontend
sudo rm -rf node_modules package-lock.json && npm install
```

2.  安装pkger

```bash
go get github.com/markbates/pkger/cmd/pkger
```

3.  安装 nfpm2.2.4:

nfpm是一款用来打包rpm的工具，如果不打算做成rpm包，可以不安装。

由于nfpm新版本配置文件和旧版本差别很大，建议安装指定的2.2.4版本。

```
wget -q https://github.com/goreleaser/nfpm/releases/download/v2.2.4/nfpm_2.2.4_Linux_x86_64.tar.gz
tar -xzvf nfpm_2.2.4_Linux_x86_64.tar.gz
cp nfpm /usr/local/bin
```

### 编译命令

Linux和MacOS下编译命令都是一样的：

```bash
make package VERSION=1.2.5   
```

以上命令会编译成打包成一个tar.gz安装包，该安装包解压即可用。

### rpm编译

```bash
make rpm
```

## 