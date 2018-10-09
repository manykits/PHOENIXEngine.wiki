基础模块包含**Core，Graphics，Mathematics，Net，Unity**，5大内容，是引擎的基础主题

大部分和跨平台相关的内容都集中在这四个部分中，特别是Unity（后期名称会改成Untity）中。

Core，Graphics，Mathematics从WildMagic5发展而来，想要学习了解WildMagic可以看一本基于WildMagic4的书《3D Game Engine Design》。

**Core**包含了核心的对象序列化结构，目录结构，内存管理，智能指针，时间管理，XMLJson等。

序列化对象结构，定义了一个叫Object的对象，基本上引擎的所有类都从Object派生。

**Mathematics**包含一个数学库

**Net**从PocoLib发展而来，并且加入的一个跨平台的游戏服务器引擎，在Windows平台上使用IOCP完成端口，在Linux平台使用Epoll模型。同时还支持一个Http服务器和一个WebSocket服务器。

**Unity**则是一个包含众多功能的一个工具集Lib，包含Accout，Arduino，Bluetooth，CSV，Curl，ResourceManager，DataBase，SoundSystem，Voice等。其中语音识别是一个跨平台识别方案，包含了跨平台的录音和播放。