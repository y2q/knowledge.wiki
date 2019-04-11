* 参考(https://wiki.jenkins.io/display/JENKINS/Installing+Jenkins+on+Red+Hat+distributions)

#### 安装jdk
<pre>yum install java -y</pre>
#### 安装jenkins
<pre>
sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat-stable/jenkins.repo
sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
sudo yum install jenkins
</pre>
#### 启动
<pre>
sudo service jenkins start/stop/restart
sudo chkconfig jenkins on
</pre>