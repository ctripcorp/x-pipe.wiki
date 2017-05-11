<!-- MarkdownTOC -->

- [项目导入](#项目导入)
    - [项目代码简介](#项目代码简介)
    - [依赖的maven仓库jar包位置](#依赖的maven仓库jar包位置)
    - [cat依赖](#cat依赖)
- [代码编译](#代码编译)
- [启动](#启动)
    - [单机启动](#单机启动)
        - [启动Console](#启动console)
        - [启动MetaServer](#启动metaserver)
        - [启动KeeperContainer\(一个KeeperContainer内可以启动多个Keeper\)](#启动keepercontainer一个keepercontainer内可以启动多个keeper)

<!-- /MarkdownTOC -->


<a name="项目导入"></a>
# 项目导入
<a name="项目代码简介"></a>
## 项目代码简介
* core 所有工程相关的底层依赖
* redis
    - redis-core          redis相关核心依赖
    - redis-console       管理控制台
    - redis-keeper        Keeper相关
    - redis-meta          MetaServer相关
    - redis-integration-test    集成测试相关用例
    - package 负责项目打包
* services 此目录主要放置各个公司依赖的服务实现，其它公司的用户可以实现相关接口，将服务替换为公司内部服务
    + ctrip-service 携程相关的服务实现，比如配置、SSO等

<a name="依赖的maven仓库jar包位置"></a>
## 依赖的maven仓库jar包位置
1. XPipe所有携程相关的maven依赖放置在项目mvn_repo分支下  
    git checkout mvn_repo
1. 将依赖拷贝到本地maven仓库  
<a name="cat依赖"></a>
## cat依赖
XPipe依赖[CAT](https://github.com/ctripcorp/cat)      作为其监控系统，如果没有部署CAT，请在启动时加入参数：  
`-Dcat.client.enabled=false`

<a name="代码编译"></a>
# 代码编译

    执行命令：mvn install -DskipTests

    [INFO] xpipe-parent ....................................... SUCCESS [  3.394 s]
    [INFO] core ............................................... SUCCESS [  5.566 s]
    [INFO] redis-parent ....................................... SUCCESS [  0.316 s]
    [INFO] redis-core ......................................... SUCCESS [  4.630 s]
    [INFO] redis-keeper ....................................... SUCCESS [  2.585 s]
    [INFO] redis-meta ......................................... SUCCESS [  1.204 s]
    [INFO] redis-console ...................................... SUCCESS [ 19.111 s]
    [INFO] redis-integration-test ............................. SUCCESS [  1.554 s]



<a name="启动"></a>
# 启动
<a name="单机启动"></a>
## 单机启动
XPipe支持单机模式，可以在本地启动所有服务，模拟双机房，进行调试，不妨将两个机房命名为`jq`,`oy`  
<a name="启动console"></a>
### 启动Console  
启动文件：`com.ctrip.xpipe.redis.console.AppTest`  
对应测试Case：`startConsole8080`  
<a name="启动metaserver"></a>
### 启动MetaServer  
启动文件:`com.ctrip.xpipe.redis.meta.server.AppTest`  
对应测试Case:  

1. `startZk`   启动zookeeper
1. `start9747` 模拟机房：jq
1. `start9748` 模拟机房：oy
<a name="启动keepercontainer一个keepercontainer内可以启动多个keeper"></a>
### 启动KeeperContainer(一个KeeperContainer内可以启动多个Keeper)  
启动文件：com.ctrip.xpipe.redis.keeper.AppTest  
对应测试Case:

1. 模拟jq机房  
    `start7080`  
    `start7081`  
    `start7082`  
1. 模拟oy机房  
    `start7180`  
    `start7181`  
    `start7182`  