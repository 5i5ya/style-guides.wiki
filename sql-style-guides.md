# 关系数据库使用设计风格指南

## 参考

1. [阿里巴巴开发手册1.4.0版](https://yq.aliyun.com/articles/69327)
2. [SQL style guide](https://www.sqlstyle.guide/)
3. [My personal SQL coding standards](https://www.xaprb.com/blog/2006/04/26/sql-coding-standards/)
4. [Is there a naming convention for MySQL?](https://stackoverflow.com/questions/7899200/is-there-a-naming-convention-for-mysql)
5. [SQL Antipartterns](http://www.r-5.org/files/books/computers/languages/sql/style/Bill_Karwin-SQL_Antipatterns-EN.pdf)

## 内容

以阿里的开发手册1.4版（以下简称手册）中的MySQL部分为蓝本及基础，并结合：

+ 业务特点
+ 组织级设计风格约定

而最终形成的文本

如果遵循阿里开发手册中的意见（page25-30），这里不再特别列出，以下，仅记录对手册的修改和补充部分

## 手册中内容的调整

### 第（一）3项，关于表名的命名形式

原文：

> 【强制】表名不使用复数名词。 

扩充：

> 【强制】表名不使用复数名词，同时【建议】使用集合类名词来作为表名，通常的一个例子是用staff代替employee

说明：

+ 表名的单数还是复数是个由来已久的设计抉择
+ 这个问题是因为从根源上表的本质是实体集，确实应该是复数名词
+ 通常的guide将禁止复数形式的理由是工具性的考虑：
  - 复数单词形式和代码中类的名字习惯是不一致的，不利于持久层框架工具的转换，必然需要额外的注解或配置文件来处理这个问题
+ 因此强制不使用复数形式

### 第（一）9项，关于主键的设计和必备字段

原文：

>	【强制】表必备三字段：id, gmt_create, gmt_modified。
>	说明：其中 id 必为主键，类型为 bigint unsigned、单表时自增、步长为 1。gmt_create,gmt_modified 的类型均为 datetime 类型，前者现在时表示主动创建，后者过去分词表示被动更新。

修改：
>	id部分改为【建议】，gmt_create和gmt_modified遵循原规范的【强制】级别

说明：
>	本文认为手册对 id 设计的规定虽然是有效的，但是武断的，unsigned bigint毫无疑问有着更好的磁盘内存的存储效率；但自然键更符合业务本意，且***不一定***会造成性能问题；因此这里【建议】只有确定用字符串或者不确定使用字符串会是否会引发性能问题时，才使用bigint unsigned类型做主键，即如果确定字符串不会影响性能，即可使用字符串自然键
	对于另两个必备字段，
	
## 手册内容的补充

- 表使用InnoDB引擎，且不修改缺省的数据库隔离级别，即这两方面保持缺省值；如有特殊需求，需要在相关文档中加以强调和注明
- 表名、字段名限定在50个字符以内
- 要求每个字段都有注释说明清楚业务含义
- 由于此规范不做数据库范式的强制性要求，因此允许不使用参照表，且用整型表示枚举值的情况，这时需要在注释中明确记录0,1,2,...分别都表达的具体含义
- 微服务设计谨慎的使用[共享数据库模式]()，而建议使用[Database per Service](http://microservices.io/patterns/cn/data/database-per-service.html)
- 当使用数据库每服务模式时，出于效率考虑，允许冗余存储其他库的数据，但字段规格应当与业务主库中的定义保持一致，同时注意上述枚举整型值的注释保持一致的更新
