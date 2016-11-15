###一、安装Cocoapods

####1. Cocoapods简介
CocoaPods是一个负责管理iOS项目中第三方开源库的工具。CocoaPods的项目源码在Github上管理。该项目开始于2011年8月12日，在这两年多的时间里，它持续保持活跃更新。开发iOS项目不可避免地要使用第三方开源库，CocoaPods的出现使得我们可以节省设置和更新第三方开源库的时间，在iOS开发中经常会用到第三方库如AFNetworking,ASIHttpRequest等，在使用第三方库时，你除了要导数源码外，但是，集成这些依赖库需要我们手动去配置，还有当这些第三方库发生了更新，还需要手动去更新项目。这就显得非常麻烦。有麻烦自然有解决办法，CocoaPods就是为了解决这个问题而生的。通过CocoaPods，我们可以将第三方的依赖库统一管理起来，配置和更新只需要通过简单的几行命令即可完成。

####2. 下载与安装

mac系统已经默认安装好Ruby环境，如果你不确定自己系统中是否有Ruby的，可以在终端中输入命令行：ruby -v查看当前ruby版本。

	$ruby -v

查看ruby源
	
	$gem sources -l
	
	默认显示如下：
	*** CURRENT SOURCES ***
	https://rubygems.org/
	
这个源在墙内是访问不到的，因此我们需要寻找一个可以在国内访问到的镜像。目前到的是http://rubygems-china.oss.aliyuncs.com这个阿里云的镜像，当然随着时间的推移，未来这个镜像也有可能无法访问了，到时候就只能重新寻找了。

确认镜像可用后，现在就要开始修改ruby源了。首先执行以下命令删除原来的ruby源

	$gem sources --remove https://rubygems.org/
	
执行命令后可在终端看见以下信息

	https://rubygems.org/ removed from sources
	
添加可用镜像源

	$gem sources -a http://rubygems-china.oss.aliyuncs.com
	
执行安装命令

	$sudo gem install cocoapods
	
安装指定版本：
	
	$sudo gem install cocoapods -v 0.34.4
	
安装完成！🍺🍺🍺

####3. Cocoapods使用

参考官网：<https://cocoapods.org>

####4. Cocoapods卸载

打开终端，输入命令：
	
	$which pod
	
删除执行文件（which pod路径）：
	
	$sudo rm -rf /usr/local/bin/pod 

查找 Cocoapods 安装包的位置

	$gem list 

删除命令：
	
	$sudo gem uninstall cocoapods -v 0.39.0

####5. Cocoapods升级
	
	$sudo gem install cocoapods --pre



