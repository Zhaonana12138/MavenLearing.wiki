原文地址：https://www.cnblogs.com/xdp-gacl/p/3498271.html

# 一、Maven的基本概念

　　Maven(翻译为"专家"，"内行")是跨平台的项目管理工具。主要服务于基于Java平台的项目构建，依赖管理和项目信息管理。

## 1.1、项目构建

　　项目构建过程包括【清理项目】→【编译项目】→【测试项目】→【生成测试报告】→【打包项目】→【部署项目】这几个步骤，这六个步骤就是一个项目的完整构建过程。

　　理想的项目构建是高度自动化，跨平台，可重用的组件，标准化的，使用maven就可以帮我们完成上述所说的项目构建过程。

## 1.2、依赖管理

　　依赖指的是jar包之间的相互依赖，比如我们搭建一个Struts2的开发框架时，光光有struts2-core-2.3.16.3.jar这个jar包是不行的，struts2-core-2.3.16.3.jar还依赖其它的jar包，依赖管理指的就是使用Maven来管理项目中使用到的jar包，Maven管理的方式就是“自动下载项目所需要的jar包，统一管理jar包之间的依赖关系”。

# 二、Maven下载

 下载地址：http://maven.apache.org/download.cgi

 Maven目录分析

* bin：含有mvn运行的脚本
* boot：含有plexus-classworlds类加载器框架
* conf：含有settings.xml配置文件
* lib：含有Maven运行时所需要的java类库
* LICENSE.txt, NOTICE.txt, README.txt针对Maven版本，第三方软件等简要介绍

# 三、Maven安装

1、首先要确保电脑上已经安装了JDK(要jdk 1.6+的版本)，配置好JDK的环境变量，使用如下的两个命令检查检查JDK安装的情况。

2、对apache-maven-3.2.3-bin.zip进行解压缩

 对apache-maven-3.2.3-bin.zip进行解压缩，例如解压到如下目录(解压目录最好不要有中文)

3、设置系统环境变量：MAVEN_HOME

4、设置环境变量Path，将%MAVEN_HOME%\bin加入Path中，一定要注意要用分号；与其他值隔开

5、验证Maven安装是否成功

     mvn -v

6、设置MAVEN_OPTS环境变量(可选配置)

　　由于Maven命令实际上是执行了Java命令，所以可以通过JAVA命令参数的方式来设置MAVEN运行参数。MAVEN_OPTS环境变量正是用于此用途

　　MAVEN_OPTS

　　-Xms128m -Xmx512m，分别设置JVM的最小和最大内存

　　

# 四、Maven的简单使用

## 4.1、Maven项目的目录约定

MavenProjectRoot(项目根目录)

   |----src

   |------|----main

   |------|------|----java ——存放项目的.java文件

   |------|------|----resources ——存放项目资源文件，如spring, hibernate配置文件

   |------|----test

   |------|------|----java ——存放所有测试.java文件，如JUnit测试类

   |------|------|----resources ——存放项目资源文件，如spring, hibernate配置文件

   |----target ——项目输出位置

   |----pom.xml ----用于标识该项目是一个Maven项目


## 4.2、pom.xml

          <?xml version="1.0" encoding="UTF-8"?>
          <project xmlns="http://maven.apache.org/POM/4.0.0" 
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
                   xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
                   http://maven.apache.org/xsd/maven-4.0.0.xsd">
           <!--所有的Maven项目都必须配置这四个配置项-->
           <modelVersion>4.0.0</modelVersion>
           <!--groupId指的是项目名的项目组，默认就是包名-->
           <groupId>cn.gacl.maven.hello</groupId>
           <!--artifactId指的是项目中的某一个模块，默认命名方式是"项目名-模块名"-->
           <artifactId>hello-first</artifactId>
           <!--version指的是版本，这里使用的是Maven的快照版本-->
           <version>SNAPSHOT-0.0.1</version>
          </project>
## 4.3 pom.xml文件的节点元素说明：

`<project>`　　　　　　　pom文件的顶级节点

`<modelVersion>`　　　　object model版本，对Maven2和Maven3来说，只能是4.0.0　

`<groupId>`　　　　　　　项目创建组织的标识符，一般是域名的倒写

`<artifactId>`　　　　　 定义了项目在所属组织的标识符下的唯一标识，一个组织下可以有多个项目

`<version>`　　　　　  　当前项目的版本，SNAPSHOT，表示是快照版本，在开发中

`<packaging>`　　　　    打包的方式，有jar、war、ear等

`<name>`　　　　　　　   项目的名称

`<url>`　　　　　　　　  项目的地址

`<properties>`　　　　  属性配置，比如：<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

`<dependencies>`　　    构建项目依赖的jar

# 五、修改从Maven中心仓库下载到本地的jar包的默认存储位置

从Maven中心仓库下载到本地的jar包的默认存放在”${user.home}/.m2/repository”中，${user.home}表示当前登录系统的用户目录(如"C:\Users\Administor")，

Jar包存放在这个位置不太好，我们希望能够自己定义下载下来的jar包的存放位置，因此我们可以自己设置下载到本地时的jar包的存放目录。

在“E:\”目录下创建一个“repository”文件夹

找到apache-maven-3.2.3\conf目录下的settings.xml，编辑setting.xml文件

加上下面的代码

            <localRepository>E:/repository</localRepository>

这样就可以把jar包下载到我们指定的E:/repository目录中了.

把jar包下载到本地的好处就是，当编译时，会优先从本地的jar包去找，如果本地存在，就直接拿来用，如果不存在，就从Maven的中心仓库去下载。

第一次执行"mvn compile"和"mvn clean"这两个命令时，Maven会去中央仓库下载需要的jar包，而第二次执行这两个命令时，由于所需的jar包已经在本地的仓库中存储，所以就可以直接拿来用了，这样就省去了去中央仓库下载jar包的时间。