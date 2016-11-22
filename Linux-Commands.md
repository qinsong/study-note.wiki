设置vm连接外网：桥接模式
设置安装的虚拟机模式为桥接模式，有Edit中设置VM WorkStation的Virtual Network为桥接模式
su 切换到root帐号
su [username] 切换到普通帐号
whereis java
which java java执行路径
mkdir
tar --help
tar zxvf *.tar.gz -C dstdir 解压到指定文件

vi操作：
vi进入
:w  保存；
:w  filename 另存为filename；
:wq! 保存退出；
:wq! filename 注：以filename为文件名保存后退出；
:q! 不保存退出；
:x 应该是保存并退出 ，功能和:wq!相同

echo $JAVA_HOME	输出JAVA_HOME环境变量
echo $PATH
设置环境变量：
在/etc/profile下面添加：
export JAVA_HOME=/home/username/soft/jdk1.7.0_79
export PATH=$JAVA_HOME/bin:$PATH
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
执行：source /etc/profile 使环境变量生效
注：环境变量有三种添加方式，在/etc/profile在配置，对所有用户有效
在/home/user/.bash_profile下设置对当前用户有效
在shell下设置，本次有效，过后失效

添加对文件的执行权限：
`chmod +x *.sh  `
---------------------------------------------------
常见问题：
bash: service: command not found
su或者su root 只是相当于以root用户身份来操作，实际的系统环境并没有切换到root用户的环境，而只是当前登录用户； 
su -,-l,--login都是已经完全的切换的root环境下，相当于完全用root用户登录

Tomcat防火墙设置：
当你用linux的ip在外部访问时，会发现失败，这是因为默认情况下，linux的防火墙是开启的，并且只允许系统安装好后，特别的几个端口可以外部访问，后期装的软件，如果需要通过外部端口访问，有两种解决方案：1.使用命令：sevice iptables stop 来停止防火墙服务，但是当你启动linux系统时，防火墙又会重新启动；2.最根本的解决办法，是在防火墙规则里添加需要外部访问的端口号规则，使用下面的命令来实现：  首先输入命令：/sbin/iptables -I INPUT -p tcp --dport 8080 -j ACCEPT 来编辑防火墙规则文件，  接着输入命令：/etc/rc.d/init.d/iptables save 保存到iptables这个文件  最后输入命令：service iptables restart 来重新启动防火墙服务，使刚添加的规则生效
配置完成并生效后，可以使用命令：/etc/init.d/iptables status来查看当前8080端口是否添加成功；
防火墙规则添加好了，你再用在外部的浏览器来访问tomcat，就会发现成功了