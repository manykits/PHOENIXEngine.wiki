## Git
如果使用的是树莓派官方系统，已经默认安装了Git客户端
***
## svn

安装svn

    sudo apt-get install subversion
***
### OpenGLES库

安装OpenGLES库

    sudo apt-get install libgles2-mesa-dev

### 安装Arduino

    sudo apt-get install arduino

### 安装CMake
    
    sudo apt-get install cmake

### 安装MJPEG-Streamer
    
    git clone https://github.com/manykits/MJPG-Streamer.git
    
    参照manykits/MJPG-Streamer md文件进行安装

### USB话筒驱动

    sudo modprobe snd_bcm2835

### 安装音乐播放器

    sudo apt-get install mplayer2

    sudo apt-get install mplayer-gui

### 安装视频播放器

    sudo apt-get install vlc

### 安装启动FPT服务器 vsftpd

    1.安装
    sudo apt-get install -y vsftpd

    2.启动服务
    sudo service vsftpd start

    3.配置 vsftpd
    // 打开配置文件 
    sudo vim /etc/vsftpd.conf 官方树莓派系统没有vim，也可以使用 sudo nano /etc/vsftpd.conf
    // 修改如下内容
    # 允许本地访问
    local_enable=YES
    # 允许写操作
    write_enable=YES
    # 不允许匿名登录
    anonymous_enable=NO
    # 对文件上传权限修改
    local_umask=022

    使用nano，ctrl+X退出，Y保存

    4.配置完成后重新启动vsftpd服务
    sudo service vsftpd restart

    5.连接使用FileZilla
    在树莓派上使用ifconfig查看ip，在FileZilla客户端输入ip，树莓派默认用户名为pi，密码为raspberry

