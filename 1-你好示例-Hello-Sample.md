## 核心概念
本章主要介绍如何使用PHOENIXEngine开发一个示例程序，首先我们需要了解应用程序中的核心概念。
### Application：
应用程序，表示当前正在运行的程序，在一个项目中Application唯一，可以通过PX2_APP快速方位应用程序单例。
### Project:
工程是一个承载项目逻辑的结构，它是一个单件。他包含了Scene和UI。Scene通常表示一个当前正在运行的3D的场景，UI表示界面元素。Project是一个单件，在运行时状态，只存一个Project。
### Scene
场景是一个容纳三维世界的容器，在这里结构你所有元素都是基于节点Node的。你可以在这里增加“树木” “车辆” “环境”等。
### UI
UI被称为用户界面，这里包含各种UI控件的集合。在UI中最基础的类为UIFrame。引擎支持自适应UI系统，可以满足不同分辨率需要。

### SampleLua
查看我们的核心项目SampleLua的项目，

`scripts/lua/play.lua`

是我们的启动脚本，当项目启动之前会调用preplay()函数，当项目启动时会调用play()函数。在play中，调用了sampleLua_Sample()函数，这里是我们所有项目功能写入的地方。
