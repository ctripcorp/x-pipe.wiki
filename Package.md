<!-- MarkdownTOC -->

- [打包](#打包)
    - [打包命令](#打包命令)
- [配置](#配置)
    - [基础依赖](#基础依赖)
    - [Console](#console)
        - [DB 初始化脚本](#db-初始化脚本)
        - [基础配置文件](#基础配置文件)
        - [数据源配置文件](#数据源配置文件)
    - [Meta Server](#meta-server)
        - [`jq` 机房配置](#jq-机房配置)
        - [`oy` 机房配置](#oy-机房配置)
    - [Keeper Container](#keeper-container)
        - [配置文件](#配置文件)
- [启动](#启动)
    - [启动 Zookeeper](#启动-zookeeper)
    - [启动 Console](#启动-console)
    - [启动 Meta Server](#启动-meta-server)
    - [启动 Keeper Container](#启动-keeper-container)

<!-- /MarkdownTOC -->

<a name="打包"></a>
# 打包
<a name="打包命令"></a>
## 打包命令
    mvn clean install -Plocal,package -DskipTests
看到如下输出，代表打包成功：

     [INFO] ------------------------------------------------------------------------
    [INFO] Reactor Summary:
    [INFO]
    [INFO] xpipe-parent ....................................... SUCCESS [3.613 s]
    [INFO] core ............................................... SUCCESS [8.144 s]
    [INFO] redis-parent ....................................... SUCCESS [0.293 s]
    [INFO] redis-core ......................................... SUCCESS [4.382 s]
    [INFO] redis-keeper ....................................... SUCCESS [3.646 s]
    [INFO] redis-meta ......................................... SUCCESS [2.135 s]
    [INFO] redis-console ...................................... SUCCESS [4.919 s]
    [INFO] redis-integration-test ............................. SUCCESS [2.355 s]
    [INFO] services ........................................... SUCCESS [0.346 s]
    [INFO] local-service ...................................... SUCCESS [1.486 s]
    [INFO] package ............................................ SUCCESS [0.908 s]
    [INFO] package-redis-meta ................................. SUCCESS [3.448 s]
    [INFO] redis-keeper-package ............................... SUCCESS [2.918 s]
    [INFO] redis-console-package .............................. SUCCESS [2.825 s]
    [INFO] ------------------------------------------------------------------------

<a name="配置"></a>
# 配置
<a name="基础依赖"></a>
## 基础依赖
由于服务依赖于 Zookeeper，假设 Zookeeper 地址为 `127.0.0.1:2181`
假设目前存在两个机房：jq、oy

<a name="console"></a>
## Console
打包位置：`redis/package/redis-console-package/target/`  
打包格式：zip  
将此 zip 包解压缩到用户目录，假设加压缩后根目录为 `console`

<a name="db-初始化脚本"></a>
### DB 初始化脚本
Console 包解压缩之后，可以看到 `console/sql` 目录，目录下面存放数据库初始化脚本。

<a name="基础配置文件"></a>
### 基础配置文件
文件位置： `console/config/xpipe.properties`  
重点配置项：
    
- metaservers   
    指定各机房 meta server 地址
- zk.address  
    Zookeeper 地址
<a name="数据源配置文件"></a>
### 数据源配置文件
文件位置：`console/config/datasources.xml`

<a name="meta-server"></a>
## Meta Server
打包位置：`redis/package/redis-metaserver-package/target/`  
打包格式：zip

<a name="jq-机房配置"></a>
### `jq` 机房配置
在 `jq` 机房服务器解压压缩包：

文件位置： `console/config/xpipe.properties`  
重点配置项：

- datacenter  
    配置当前数据中心名字
- metaserver.id  
    当前 meta server 的 id，支持一个数据中心多个 meta server，不同 meta server 需要对应不同 id
- zk.address  
    当前数据中心 Zookeeper 地址，假设为 127.0.0.1:2181
- zk.namespace  
    Zookeeper 命名空间
- console.address  
    console 地址
- dcinfos  
    各数据中心 meta server 地址 

<a name="oy-机房配置"></a>
### `oy` 机房配置
在 `oy` 机房服务器解压压缩包，基础配置项和 `jq` 机房类似  
注意：
    机房名字需要改成特定机房，
    如果共享 Zookeeper，`zk.namespace` 需要有不同的配置。

<a name="keeper-container"></a>
## Keeper Container
打包位置：`redis/package/redis-keeper-package/target/`
打包格式：zip

支持一个数据中心多个 keeper container 服务器，只要按照如下配置方式配置好即可。

<a name="配置文件"></a>
### 配置文件
文件位置： `console/config/xpipe.properties`  
重点配置项：

- datacenter  
    当前数据中心名
- meta.server.url  
    当前数据中心 meta server 地址
- zk.address  
    Zookeeper server 地址，此处 Zookeeper 地址需要和对应机房 meta server 配置的地址相同
- zk.namespace  
    Zookeeper 命名空间
    此处命名空间需要和对应机房 meta server 配置的命名空间相同
- replication.store.dir  
    本地数据文件保存位置

<a name="启动"></a>
# 启动
<a name="启动-zookeeper"></a>
## 启动 Zookeeper
    请在 https://zookeeper.apache.org / 下载 zookeeper 3.4.8 版本，并且启动
    本地启动端口：2181
<a name="启动-console"></a>
## 启动 Console
进入解压缩后的目录，运行 `scripts/startup.sh` 脚本

<a name="启动-meta-server"></a>
## 启动 Meta Server
进入解压缩后的目录，运行 `scripts/startup.sh` 脚本

<a name="启动-keeper-container"></a>
## 启动 Keeper Container
进入解压缩后的目录，运行 `scripts/startup.sh` 脚本