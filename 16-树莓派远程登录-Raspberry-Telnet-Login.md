# Windows登录树莓派方法

## 1.VNC法

vnc方法登录，无法在windows和linux之间使用复制黏贴功能

安装VNC：
	
	sudo apt-get install tightvncserver

启动VNC:

	tightvncserver

设置连接密码（例如）：
	
	123456

would you like to enter a view-only password(y/n)?

	n

查看树莓派IP：

	ifconfig

	获得ip例如：172.16.1.51


下载VNC-Viewer: https://pan.baidu.com/s/1zEqeOvPmgAluohQMscyaig
目录为MANYKIT/Raspberry

	
	使用VNC-Viewer-5.3.2-Windows-64bit.exe;在VNCServer 输入 172.16.1.51::5901或者172.16.1.51::1；在 Password 输入 “连接密码” 登录
	
![](https://github.com/manykits/PHOENIXEngine/blob/master/Documentation/ShowImagesGitHub/img/vncconnect.png)
## 2.远程登录法

需预先安装VNC（见VNC法）

安装xrdp：

	sudo apt-get install xrdp

使用windows远程桌面连接登录

## 3.Putty法

putty只有控制台命令行，没有界面。在Rapberry Pi Configuration中，启用树莓派SSH功能。

	下载putty: 

	打开putty（如果无法启动，以管理员身份启动）。输入连接ip地址，打开，在控制台中输入

	login as:pi

	password:raspberry

# Windows和树莓派文件传输

为树莓派安装ftp软件：
     
    sudo apt-get install vsftpd  

修改配置

    sudo nano /etc/vsftpd.conf
    #不允许匿名访问  
    anonymous_enable=NO  
    #允许本地用户访问  
    local_enable=YES  
    #允许写操作  
    write_enable=YES  
    #设置上传后文件默认权限local_umask
    local_umask = 022

Ctrl+X退出保存
  
存盘退出，重新启动ftp服务器：
        
    sudo service vsftpd restart  

Windows上下载FileZilla: https://pan.baidu.com/s/1zEqeOvPmgAluohQMscyaig
目录为MANYKIT/Raspberry

	在主机输入sftp + ip地址，例如：172.16.1.51
	输入树莓派用户名“pi”和密码“raspberry”登录，端口不用输入，点击快速连接
![](https://github.com/manykits/PHOENIXEngine/blob/master/Documentation/ShowImagesGitHub/img/ftpconnect.png)
