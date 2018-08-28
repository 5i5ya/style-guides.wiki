# 顶层约束

## <a id="inter">接口方面</a>

+ 所有的对内对外的接口均要求使用REST风格设计
  + REST 模型成熟度目标为level 2，即识别HTTP协议谓词
  + 鼓励level 3，但需自行约定 HATEOAS 建模细节，建议至少包括rel和href，其中ref[参考](https://tools.ietf.org/html/rfc5988#section-6.2.2)
  + 内容规格设计为JSON，仅当request Accept Header中明确了其他更高权重的MIME type时，才考虑按其需求进行返回，但要注意服务一致性（所有的接口都提供这种能力）
  + JSON顶层为可能包含的字段有三个：content，links和error
    - 根据返回码不同而不同
    - 其中links如果接口设计的REST成熟度为level 3时存在
  + 不在顶层约束中设计http之外的code，也不建议使用额外的码表来管理扩展状态，一般来说只有错误时可能有潜在需要，可根据业务情况在error中自行添加
  + content为JSON的object，规格根据业务自定
  + 如content中返回集合数据，必需要有分页（pagination）设计，下辖两个字段
    - total，number（整型），表示不分页的集合总数
    - payload，array，数据集合内容
  + 客户端请求参数为per_page和page，表示返回的结果集大小，以及按这个大小分页是第几页
  + per_page和page均可以省略，省略时认为缺省值分别是10和1
  + per_page超过服务端能处理的最大值时，按服务端最大值返回
  + page值给出小于1则按1返回，给出的值大于指定per_page的最大页码值，则返回最后一页
  + 具体示例见[此](https://www.eolinker.com/#/share/index?shareCode=aynwcM)

### 多租户相关强调

+ 【强制】每一个涉及特定租户功能的web接口都要验证必选参数tenant_alias，指明是操作的哪一个租户，根据接口功能确定是否强制要求给出机构标识

## SCM

+ VCS 使用 git
+ 构建管理使用 maven
+ 如有二方库管理需求，使用git submodule进行管理，即不以任何方式导入maven中心库没有的jar包
  - 严控二方库（跨服务使用的组件）的产生 
    * 不重复造轮子，是否有三方库（maven中心库中有）可以满足需要
    * 当有这样的需求产生时，首先考虑是否设计内聚性出现了问题
    * 多个服务序列化通信时的value对象，可以考虑冗余声明，同时使用lombok等方式减少不必要的代码量
  - [_git submodule管理二方库的参考 to be continue_]() 
+ IDL式的组件，版本仓库中仅保留IDL源文件，代码生成依赖 maven

## 后端架构
 
+ 要求整体架构使用前后端分离的方式实现
+ 后端使用微服务架构风格进行设计
  - 各服务选用Spring Boot来做项目基础框架
    - 使用 [Spring Boot Initializer](https://docs.spring.io/initializr/docs/current/reference/htmlsingle/#initializr-documentation) 生成项目脚手架，保留maven wrapper到git仓库
  - 使用 Spring Cloud Eureka 做注册中心
  - 和认证系统对接使用OAuth2协议
  - 服务对外认证由网关层统一处理
+ 根据业务关联性纵向拆分服务，对于服务及服务间关系的有如下设计层面的指导性原则：
  - 每个服务按需来选用自己的持久化存储基础设施，基础设施选型可包含不限于以下选型：MySQL，MongoDB，Neo4j等，但同一类型的存储不要选择多个，比如关系型数据库，不要同一个工程中同时使用MySQL和PostgreSQL
  - 每个服务按项目初始的开发人员最大产能习惯或倾向性来选择持久层框架，但不要在一个项目中使用多个持久层框架
  - 必须做到仅通过api调用来访问其他服务管理的私有数据
  - 可以为提高效率在不同的服务中做数据冗余设计（持久的，或缓存的），但禁止直接访问其他服务的私有持久化存储地址（不共享存储）
  - ~服务间调用可以使用Feign~
  - 服务间如有异步调用使用消息中间件选用和kafka或RabbitMQ
    - kafka和RabbitMQ的选用原则，OLTP相关推荐是RabbitMQ，OLAP场景选择kafka

## 关系数据库

- 每个服务的数据库都要支持多租户多机构数据共享存储：
  + 【强制】所有要按租户进行区分的数据表均增加tenant_id字段或有关系表记录与tenant_id关系且tenant_id不能为空
  + 【强制】和机构有关的，需增加 organization_id 字段或有关系表记录与organization_id关系且不能为空
+ 其他问题参考[数据库风格指南文档](https://github.com/arrail/style-guides/wiki/sql-style-guides)

## Java 编码

+ Java版本固定为8，目前不要使用9和10的任何特性
+ Java服务开发时，需要的类库版本如果包含在Spring Boot 2.x.x.RELEASE中，则以boot的 BOM 为准，不要再另行声明版本号，这方面如有特殊需要，请文档注明
+ 其他方面参考[Java编程风格指南文档](https://github.com/arrail/style-guides/wiki/java-guides)

## 组件版本

+ Spring Boot 2.x.x.RELEASE
  - 即确认大版本号是2，确定是Release版，项目使用Spring Cloud组件则使用Spring Boot Initializer生成（后续增量添加时如果不确定，可以用Spring Boot的Initializer来辅助处理pom dependency变化），依赖Spring Boot的BOM声明
+ Redis 3.2.12
+ MySQL 5.7.x
+ Kafka 0.11.0.2
+ RabbitMQ 3.7.6

