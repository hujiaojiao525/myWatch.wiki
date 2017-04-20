### linux软件安装
> 1.安装liunx系统，不要在联网环境安装，语言选择英语
 
> 2.安装输入输入法

	 1. 打开火狐浏览器，搜索下载liunx版本的搜狗输入法（64位，后缀名为dep）
	 2. 找到Downloads，软件下载通常放置在这里，双击软件，打开后点击install
	 3. 系统设置>语言支持>将IBUS改为fcitx，更新后然后重启系统
> 3.安装谷歌

	1. 搜索下载谷歌
	2. 安装同上
	3. ctrl+alt+t打开终端（命令行），输入google-chrome-stable
	4. 左上角出现谷歌图标，选择lock to launcher
> 4.安装jdk，需在webstorm之前安装，

	why: java是webstorm的运行环境
	1.先更新整个系统： sudo apt-get update
	2.安装：sudo apt-get install default-jdk 
	3.运行命令查看是否安装成功 java -version
>  5.安装webstorm

	1.下载安装解压：Extract here
	2.在home创建一个文件夹（如app）专门放置软件，将解压后webstorm 复制到这
	3.到bin目录下： cd app/WebStorm-163.12024.17/bin/ 
	4.启动webstorm：  sudo sh webstorm.sh 
	5.lock to launcher
> 6.安装openvpn

	why: 通过证书你才有权限访问和更新服务器上的机器，
	1.sudo apt-get install openvpn
	2下载地址：http://pan.baidu.com/s/1dFL22Ud
	3.安装证书:将证书内容复制到 etc/openvpn下
> 7.git安装

	why:版本管理工具，小组分工合作
	1.apt-get install git（先安装第一步，所有安装完了继续后面的步骤）
	2.用公司邮箱注册github帐号步骤
	3.$ git config --global user.name "your_name"
	4.$ git config --global user.email your_email@caiqr.com
	5.生成ssh_key：ssh-keygen -t rsa -b 4096 -C "your_email@caiqr.com"
	6.命令行 
		1.cd  到根目录，cd .ssh,
		2. vi id_rsa.pub =>  o  =>复制内容
		3. 打开github的配置，选择SSH and GPG keys，添加新的SSH key，粘贴;
		4. 找陈健师傅拉到github彩球组织
		5. 在git clone git@github.com:caiqr/webLottery.git
	7.gitlab创建帐号后只需要添加SSH key

> 8.安装node，nvm

	why：nvm可以便捷的切换node版本和管理node和相关版本的依赖
	1.下载nvm：wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.1/install.sh | bash
	2.检查是否安装成功：command -v nvm
	3.安装node：nvm install 6.10.0（或最新稳定版）
	4.默认开机 node 是没有启动的，需要设置default：nvm alias default v6.10.0
	5.webstorm配置node路径（非必要）

> 9.安装nginx

	why:nginx可以将请求都转到本地，将项目能在本地运行起来
	1.sudo apt-get install nginx
	2.cd  /etc/nginx => 修改 sudo vi ngxin.conf
	3.了解ngxin的用法和原理，反响代理
	5.了解access.log和error.log的位置，并查看
	6.host文件的作用，127.0.0.1和localhost是一样的，在搜索栏输入url（eg:mz.caiqr.cn）时，如果路径在host文件里有，并指向了127.0.0.1，请求将会指向127.0.0.1,同时localhost也能访问mz.caiqr.cn;
	7.修改host文件：sudo vi /etc/hosts 实现访问百度指向本地;
	8.将修改host回来，修改ngxin.conf，完成访问本地跳转百度