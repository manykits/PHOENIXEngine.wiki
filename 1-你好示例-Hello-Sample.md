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

![](https://github.com/manykits/PHOENIXEngine/blob/master/Documentation/ShowImagesGitHub/imgwiki/samplelua.png)

`scripts/lua/play.lua`

是我们的启动脚本，当项目启动之前会调用preplay()函数，当项目启动时会调用play()函数。在play中，调用了sampleLua_Sample()函数，这里是我们所有项目功能写入的地方。

    PX2_ENGINECANVAS:SetClearColor(Float4.BLACK)
    PX2_ENGINESCENECANVAS:SetClearColor(Float4.BLACK)

设置引擎Canvas和场景Canvas的清空颜色，场景Canvas是引擎Canvas的字Canvas，所以引擎的Canvas首先清空，然后场景的Canvas会覆盖引擎的Canvas进行再一次清空。

    local musicName = "thelittleadventurer.mp3"
    PX2_RM:ReWriteFileToWriteablePath("Data/SampleLua/media/music/"..musicName, musicName)
    local dstPath = ResourceManager:GetWriteablePath()..musicName
    PX2_SS:PlayMusic(0, dstPath, true, 0.0)

将mp3文件输出到一个可写目录。mp3文件是一种流媒体文件，如果直接读入到内存，占用内存太大，通常是将其写入的一个可写目录，通过流媒体的方式进行读取。

    local scene = Scene:New()
    PX2_PROJ:SetScene(scene)

创建一个场景，设置为项目的场景。

    local box = PX2_CREATER:CreateMovable_Box()
    scene:AttachChild(box)
    box.LocalTransform:SetTranslateZ(1.0)
    box.LocalTransform:SetUniformScale(2.0)

为场景中添加一个盒子，设置位置和缩放等参数。

    local model = PX2_CREATER:CreateNode_Model("Data/SampleLua/models/actors/swk/model.px2obj")
    scene:AttachChild(model)
    model.LocalTransform:SetUniformScale(0.1)
    model.LocalTransform:SetRotateDegree(0.0, 0.0, 180.0)
    model.LocalTransform:SetTranslate(2.5, 0.0, 0.0)
    g_s_AnimCtrl = model:GetControllerByName("ModelController")
    g_s_AnimCtrl:SetSkinAnimationConfig("Data/SampleLua/models/actors/swk/anim.xml")
    local anim = g_s_AnimCtrl:GetAnimByName("show0")	
    anim:SetPlayOnce(false)
    anim:SetFrequency(1.0)
    g_s_AnimCtrl:PlayAnim(anim)

创建一个3D模型，并且加载3D资源，设置缩放和旋转相关参数，通过控制器播放一个动画。引擎蒙皮谷歌动画支持的非常强大，用户不需要将动作一个个导出来，只需要将整个模型导出来，就可以进行播放，并且通过ModelController对动画进行各种相关的操作。包含设置动画播放频率。

    local ctrlSphere = ActorCtrl:New({val = 1000, _name="Sphere"})
    ctrlSphere._val = 1000
    model:AttachController(Cast:ToSC(ctrlSphere.__object))

引擎支持面向对象的Lua编程，你可以通过创建角色控制器，操纵模型，就像UnityEngine的组件一样。	

    local mainCameraNode = scene:GetMainCameraNode()
    local cameraPlayCtrl = PX2_CREATER:CreateCameraPlayController()
    model:AttachController(cameraPlayCtrl)
    cameraPlayCtrl:SetCameraNode(mainCameraNode)
    cameraPlayCtrl:SetCameraDistance(60.0)
    cameraPlayCtrl:SetCameraDist(30.0, 60.0)
    cameraPlayCtrl:ResetPlay()

获得场景相机，并且为相机创建一个控制器，添加控制器到一个节点中。

    local rectangle = PX2_CREATER:CreateMovable_Rectangle()
    scene:AttachChild(rectangle)
    rectangle.LocalTransform:SetUniformScale(10.0)

为场景添加一个相机

    local sky = PX2_CREATER:CreateSkyBox("Data/engine/sky/skybox/thickcloudswater/")
    scene:AttachChild(sky)

创建天空

