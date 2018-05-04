# 介绍
本章主要介绍如何使用PHOENIXEngine开发一个示例程序

# 核心概念
## Application：
应用程序，表示当前正在运行的程序，在一个项目中Application唯一，可以通过PX2_APP快速方位应用程序单例。

## Project:
工程是一个承载项目逻辑的结构，它是一个单件。他包含了Scene和UI。Scene通常表示一个当前正在运行的3D的场景，UI表示界面元素。在运行时状态，只存一个Project。

## Scene
