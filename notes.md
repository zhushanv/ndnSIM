### 初始化ndn节点
ndnHelper.InstallAll() 让所有 ns-3 节点拥有 NDN 协议处理能力：能够处理 Interest/Data、拥有 FIB/PIT/CS、能够运行 NDN 应用、能根据策略进行转发。
否则无法进行NDN相关操作
  ndn::StackHelper ndnHelper;
  ndnHelper.InstallAll();

### 根据自己的意愿创建topology
类： AnnotatedTopologyReader---读入txt文件

### 定制化节点
- node可以放入container中, 用NodeContainer类（暂时理解为存储为Ptr<node>）实现
- 为node添加信息，用AppHelper类

### 添加数据源信息
类： GlobalRoutingHelper
  ndn::GlobalRoutingHelper ndnGlobalRoutingHelper;
  ndnGlobalRoutingHelper.InstallAll();
   // Add /prefix origins to ndn::GlobalRouter
  ndnGlobalRoutingHelper.AddOrigins(prefix, producer);

### 数据转发路径
ndnSIM 的路由使用 ndn::GlobalRoutingHelper 来自动为你计算 FIB。
首先为每个节点安装全局路由模块
ndn::GlobalRoutingHelper ndnGlobalRoutingHelper;
ndnGlobalRoutingHelper.InstallAll();
标记前缀数据来源
ndnGlobalRoutingHelper.AddOrigins("/prefix", producerNode);
计算路由，自动生成所有FIB条目
ndn::GlobalRoutingHelper::CalculateRoutes();

### FIB转发策略
// Set BestRoute strategy（ndnSIM提供）
ndn::StrategyChoiceHelper::InstallAll("/", "/localhost/nfd/strategy/best-route");


### git 相关（git submodule 避免仓库套仓库的错误）