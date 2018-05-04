欢迎来到PHOENIXEngine维基百科
Welcome to the PHOENIXEngine wiki!
***
# 概述

当你决定要开发一个跨平台项目时，你可以选择PHOENIXEngine来帮助你。

When you decided to develop a project run on different platforms fast, you can choose PHOENIXEngine to help you.

## 一般开发 General Dev

PHOENIXEngine是由C++写成的，同时导出到Lua。使用脚本语言开发项目时，你不需要编译，可以快速编写和运行。使用PHOENIXEngine，支持“热加载”并且支持Wifi控制一件发布项目到"AppPlayer"获得热更新。

PHOENIXEngine was written in c++, and exported to Lua. With script language you do not need to compile the project all the 
time. Just send all the logic codes to "AppPlayer", you can see the result immediately.

## 机器人开发 Robot Dev
PHOENIXEngine内置了对2.0/4.0蓝牙的集成，同时内置对Arduino协议的原生支持。借助ORGBSlam，你可以完成对室内环境的三维重建，并且确定机器自身所在的位置完成机器人空间定位。

# 特性

* *   内置EventSystem，通过发送/广播Event，通知EventHandler进行消息相应
* *   支持Controller的控制器系统，例似Unity中的Commpont
* *   基于Node的场景图管理
* *   跨平台材质系统，xml配置不同平台材质
* *   支持多个Canvas，并且参与UI组件的排序
* *   完善的UI系统，FreeType字体绘制，包含20种UI控件；支持屏幕自适应，满足不同屏幕分辨率布局系统
* *   地形系统，支持分页地形，支持LOD地形，支持5层贴图的地表材质
* *   6面静态天空盒系统，球形昼夜交替天空系统
* *   2D序列帧动画，骨骼动画，蒙皮动画，动画融合，支持一次性，Clamp循环，Circle循环播放模式
* *   Autodesk FBX动画模型导入
* *   Autodesk 3DMax模型导出插件
* *   Autodesk Beast场景烘焙系统
* *   特效系统包含，粒子，公告板，条带，波带，模型，震动，声音；支持Curve曲线编辑
* *   和FMod良好集成的跨平台音频系统
* *   和VLC良好集成的视频系统
* *   集成Google ProtoBuf
* *   内置网络通信模块，Windows IOCP，Linux epoll/select服务器框架
* *   语音识别框架，集成Baidu语音SDK
* *   插架架构，支持从Plugin派生的第三方插件扩展
* *   内置多语言版本解决方案
* *   Linux Serial，GPIO操作
* *   蓝牙2.0，4.0通信
* *   摄像头拍摄，远程视频传输功能
* *   两款图形编程系统BlueBlock和BluePrint，满足初学者和专业级智能编程需求
* *   完备的Project项目管理系统，一键远程部署项目，免去打包等中间环节
* *   可用的，基于自身UI系统的集成开发环境 Nirvana编辑器
* *   脚本系统支持，支持面向对象的Lua开发
* *   跨平台运行于Windows，Android，IOS，Linux/LinuxARM

# 欢迎
PHOENIXEngine是一个非常年轻的引擎，它的架构犹如凤凰一般典雅别致。她几乎不适用复杂的设计模式，一切追求以最直接明白的方式呈现于你，为的是帮助更加方便的完成所需的工作。愿你在开发的过程中体会到快乐！

# 欢迎
PHOENIXEngine是一个非常年轻的引擎，它的架构犹如凤凰一般典雅别致。她几乎不适用复杂的设计模式，一切追求以最直接明白的方式呈现于你，为的是帮助更加方便的完成所需的工作。愿你在开发的过程中体会到快乐！