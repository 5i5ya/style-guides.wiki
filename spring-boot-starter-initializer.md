# Spring Boot Initializer

介绍 Spring Boot Initializer的用法

# 概述

Spring Boot相对于传统的基于maven项目结构组织的Spring + SpringMVC项目究竟有什么不同？

+ 进一步省掉了部分自己的项目脚手架的工作

  俗话说，万事开头难；但是其实建一个项目也许不是什么难事，因为这个世界上有要给叫maven的东西，用约定由于配置的理念，把这个事情帮我们规定的已经七七八八的了，但是还有一些具体的东西，也许是maven的创造者和维护者觉得不归他们管，或者有心无力，就没规定得那么死，结果导致大量的开发者自己在做很多其实最终看起来结果又是差不多的一些事

  熟悉maven的同学都知道，maven 社区并没有对这个事情撒手不管，maven有个插件叫[archetype](https://maven.apache.org/archetype/maven-archetype-plugin/)，他有个goal叫做generate，执行了他就会有一个大列表来选择创建一个project的骨架，从我们的经验来看，预置的那些基本上都没什么卵用，有的人就动手自己写一些archetype（很不幸的是我自己就这么干过，真是浪费人生，不如去打几圈麻将），主要包含这么几个内容：

  - pom文件模板，特别是多模块maven项目的parent部分
    
    通常会有type，版本起跳，还有一些类似Java版本、字符集编码等的properties属性值，还有重头戏是dependencyManagement，用来定义所有？！可能？！用到的依赖库的版本信息，这就是所谓的BOM

  - 项目基本结构
    
    其实是maven的基本上定了，自己再自定义的基本上没有好下场（是的这种破事儿我也干过），但是一般都会预先创建好src/main/java，src/test/java等目录，web项目里面要预置部署描述符（无论是不是被Spring简化过的），非web里面要有启动类，启动类扫描的Spring的xml Bean定义，还有启动脚本等等

  - SCM库需要排除的路径
    
    目的很简单，仓库里只有源码和必要的配置文件，但实现这个是最挠头的，曾经svn这个真的是比较恶心，很难放到archetype里面的，我曾经迂回用一个脚本来干这种事情；git的gitignore文件则非常好

  现在有了 Spring Boot ，基本上做到了上面的所有事情（当然不是全部，但试图增加任何东西之前一定想清楚自己在做什么，否则管保将来一定没有好下场）并且做了更多

  * 她帮你预置好了gitignore文件，基本覆盖了所有情况
  * 她严格的遵循maven工程目录结构，统一了web和中间件两类java工程的形态，并帮你整理好了程序入口
  * 她帮你整理好了你能想到的绝大多数第三方库版本，也就是提供了一份超级完善的BOM

  配合使用她 Spring Boot 的 initializer，可以更简单的直达上面三个目的