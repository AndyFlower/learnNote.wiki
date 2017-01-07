* JDK  java development kit  开发工具包
* JRE java runtime Enviroment  运行时环境
* JVM  java virtual machine   java虚拟机

他们三个的包含关系是 jdk包含jre,jre包含jvm。

jvm是一种规范，就是一个虚拟的用于执行bytecode字节码的计算机
安装jdk配置环境变量：我的电脑->属性->高级->环境变量->新或外部建环境变量JAVA_HOME JDK的安装目录到jdk目录即可，编辑path环境变量添加%JAVA_HOME%\bin;确定。

在command命令窗口执行java -version查看是否安装成功。如果出现java不是内部或外部命令，即表示没有安装成功，主要是检查环境变量配置是否正确。

在jdk5之后不再需要配置classpath环境变量了