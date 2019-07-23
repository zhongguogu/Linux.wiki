```
Ubuntu 安装Maven
1.去官网下载,链接点此 https://maven.apache.org/download.cgi
2.移动到自己指定的位置
sudo mv apache-maven-3.6.1-bin.tar.gz /usr/local/

3.解压
sudo tar -zxvf apache-maven-3.6.1-bin.tar.gz  
sudo rm -rf apache-maven-3.6.1-bin.tar.gz 
 


4.修改全局配置文件
sudo vi /etc/profile 

export JAVA_HOME=/opt/jdk1.8.0_65
export JRE_HOME=$JAVA_HOME/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=.:${JAVA_HOME}/bin:${PATH}
export MAVEN_HOME=/usr/local/apache-maven-3.6.1
export PATH=${MAVEN_HOME}/bin:${PATH}
```