### 线下安装(centos7)
1. 选择安装源（[清华镜像下载](https://mirrors.tuna.tsinghua.edu.cn/)）,选择gitlab-ce社区版`/gitlab-ce/yum/el7/gitlab-ce-11.9.7-ce.0.el7.x86_64.rpm`
2. 用终端登录服务器，cd到`/data/gitlab/`目录下，下载安装源用wget
3. 新建文档`setup-gitlab.sh`并编辑
<pre>
rpm -ivh /data/gitlab/gitlab-ce-11.1.4-ce.0.el6.x86_64.rpm
yum install -y curl policycoreutils-python openssh-server cronie
lokkit -s http -s ssh
yum install postfix
service postfix start
chkconfig postfix on
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash
EXTERNAL_URL="http://gitlab.example.com" yum -y install gitlab-ce
</pre>
4. 运行脚本`bash setup-gitlab.sh`
5. 使用`gitlab-ctl reconfigure`进行初始化
6. 启动服务`gitlab-ctl start`,访问ip即可。
7. 第一次登录时，需要初始化密码，账号是`root`