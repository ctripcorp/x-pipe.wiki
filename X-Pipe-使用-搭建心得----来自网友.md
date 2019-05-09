## 来自 @MRCedar(975493347@qq.com) 同学的使用心得

### 准备环境
- java8
- Redis
- 单机安装
- 配置哨兵
- ZK: 两个站点的ZK集群

### X-Pipe

>准备工作
- java8
- mysql
- 主机hosts hostname都要修改 至少添加本机信息
- 启动服务都是./startup.sh

#### Console 

##### 配置文件
config/xpipe.properties文件中修改相关信息</br>
datasource 数据源</br>
metaservers meta服务器 多个的话怎么添加？</br>
credis.service.idc.mapping.rule 站点配置</br>
console.all.addresses console的访问地址和端口</br>
zk.address zookeeper集群链接信息</br>
zk.namespace zookeeper命名空间</br>

##### 数据库
sql/init_data.sql</br>
根据sql中的信息 修改为自己规划的 ip port</br>
如 :</br>
DC_TBL</br>
SETINEL_TBL</br>
KEEPERCONTAINER_TBL</br>
CLUSTER_TBL</br>

##### 启动脚本
script/startup.sh</br>
如果启动脚本不能获取ip port 甚至启动时报错java 可以写死ip port 删除相关java量</br>
另:ip的获取可能多了.10 不同系统可能不一样 将”inet.10”改成inet就行了</br>

#### Meta-Server
##### 配置文件
config/xpipe.properties
datacenter 当前站点
metaserver.id meta数量
zk.address zookeeper集群链接信息
zk.namespace zookeeper命名空间
console.address 
dcinfos meta服务器的信息

##### 启动脚本
和console一样修改启动脚本

##### 特殊注意
创建配置文件</br>
/opt/data/100004375/meta_server.properties</br>
内容:metaserverid=10 </br>
一个站点内的id不能相同</br>

#### Keeper
##### 配置文件
`config/xpipe.properties`
datacenter 当前站点</br>
meta.server.url meta服务器信息</br>
zk.address zookeeper集群链接信息</br>
zk.namespace zookeeper命名空间</br>
replication.store.dir 缓存文件位置 </br>

##### 特殊注意
手动创建当前用户有权限的replication.store.dir(config中的配置)文件夹</br>

##### 启动脚本
同console一样修改启动脚本</br>
