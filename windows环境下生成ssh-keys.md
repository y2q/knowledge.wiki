1、首先你要安装Git工具

2、运行Git Bash here

3、输入指令，进入.ssh文件夹

cd ~/.ssh/  
如果提示 “ No such file or directory”，你可以手动的创建一个 .ssh文件夹即可

mkdir ~/.ssh  
4、配置全局的name和email，这里是的你github或者bitbucket的name和email

git config --global user.name "xkwg"  
  
git config --global user.email "xkwg@163.com"  
5、生成key

ssh-keygen -t rsa -C “email@163.com”  
连续按三次回车，这里设置的密码就为空了，并且创建了key。

最后得到了两个文件：id_rsa和id_rsa.pub

6、打开Admin目录进入.ssh文件夹，用记事本打开id_rsa.pub，复制里面的内容添加到你github或者bitbucket ssh设置里即可