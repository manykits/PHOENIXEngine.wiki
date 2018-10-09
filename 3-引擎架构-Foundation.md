## 概述
PHOENIXEngine从WildMagic5发展而来，继承了WM良好的设计，并且做了大量的扩展以支持智能移动平台的开发。
在基础库方面，基本上和WM保持了一致，同时引入了更多的开源工具库以支持更多的功能。
引擎可以在不同的平台进行编译，编译的方式可以参看 [https://github.com/manykits/PHOENIXEngine/blob/master/README.md](https://github.com/manykits/PHOENIXEngine/blob/master/README.md)

以下以在VisualStudio上的项目结构图，

![](https://github.com/manykits/PHOENIXEngine/blob/master/Documentation/ShowImagesGitHub/imgwiki/engine.png)

## 整个引擎包含Base, Ext, AI, Application四个层级

**Base**里面主要集中了，WildMagic5的核心功能，并且做了大量的删减与扩充。其中Net相关的内容很多来自PocoLib，Unity则包含了根据项目需要而开发的众多工具集。

**Ext**是基于Base而扩展出来的包，例如Effect特效系统，Physics物理引擎系统，Terrains地形系统，UI系统

**AI**是将游戏AI和机器人结合的一个包，其中包含了两个很重要的内容，Agent和技能系统SkillSystem

**Application**是引擎的应用程序框架，一个Application是一个单件，管理者项目Project的加载，Project管理者Scene和UI，Scene管理者Actor。其中Actor是一个特殊实现的Node,管理者Agent这样的AI对象。

**ToScript**将引擎到处给Lua，并且可以通过Lua的Pkg生产导出类及接口的信息文件，存在XML中。

