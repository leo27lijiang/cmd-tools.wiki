## 概述
在现实场景里经常会有需要和生产应用进行交互的场景，很类似JMX的概念，对运行中的应用进行管理。但是JMX在现实的环境里使用的很少，原因我就不知道了，JMX内部默认应该是使用RMI来进行通讯的。回归主题，开始思考cmd-tools的使用场景时我是这样想的，是否能像在shell中使用命令一样直接与生产应用交互呢，这会很方便，像很多成熟的组件都有类似的客户端(zookeeper，redis等)，然后现在的需求是要有批量操作的场景了，所以会与其他应用配合使用，也就是API的方式了，所以在设计cmd-tools时便考虑到了这两点，可以以命令行的模式执行，也可以集成至应用中进行调度。

另外，考虑到这种功能其实对性能没有太多的要求，不需要其他成熟的组件来支持功能实现，所以它的依赖很简单，只依赖JDK。

## 结构
cmd-tools的结构很简单，考虑到更广泛的使用场景，所以会支持多种协议，目前只定义了socket和JMX两种。cmd-tools由两部分组成：
* cmd-tools-client 客户端实现，包含基本的调度shell脚本，也包含API的定义
* cmd-tools-server 服务端实现，包含socket协议的服务端实现和JMX接口定义

目前JMX客户端还没有实现，只实现了socket协议的调度。

服务端的结构很简单，只是实现回调接口即可，这里主要介绍下客户端的结构：
![cmd-tools-client](https://raw.githubusercontent.com/leo27lijiang/cmd-tools/master/docs/cmd-tools.PNG)

* Execution接口定义客户端执行的主体，包含串行和并行两种实现
* CommandFactory定义命令工程，默认定义只有两种，NormalCommand代表用户自定义命令，ServerOptionList代表查看服务端提供的命令列表说明。
  这里需要说明一下，在命令行模式下，NormalCommand使用的是-Dkey=value的方式，也就是多个键值对，在API场景下就是Properties/Map，键值都是字符串。
* ConnectionFactory定义连接模型，默认定义同样只有两种，socket和jmx，socket采用BIO的模式实现。
  协议URI定义如下： 
  socket://host:port
  service:jmx:protocol:sap

## socket协议简单示例
1. 服务端实现 CmdServer 接口
  
  ```
    @Override
    public String optionList() {
        StringBuffer sb = new StringBuffer();
        sb.append("type=sayHello/saySomething\n");
        sb.append("sayHello 没有参数值，不需要设置\n");
        sb.append("saySomething=xxx 要说的话\n");
        return sb.toString();
    }
    @Override
    public String normal(Map<String, String> params) throws Exception {
        String type = params.get(“type”);
        if (type == null || "".equals(type)) {
            return "Unkown option for type";
        }
        if (type.equals("sayHello")) {
            return "Hello";
        } else if (type.equals("saySomething")) {
            String something = params.get("saySomething");
            return "you say" + something;
        } else {
            return "Unkown type " + type;
        }
    }
  ```
1. spring的配置文件片段，服务端默认监听13400端口，可以注入一个NetConfig配置来修改网络的默认配置
  
  ```
<bean id="callback" class="com.xxx.xxx">
</bean>
 
<bean id="cmdServer" class="com.lefu.cmdtools.server.net.NetServer" init-method="start" destroy-method="shutdown">
    <property name="cmdServer">
        <ref bean="callback"/>
    </property>
</bean>
  ```
1. 客户端执行查看命令 -l
  
  ```
./cmd-client.sh -s socket://127.0.0.1:13400 -l
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Host /127.0.0.1:13400 response:
type=sayHello/saySomething
sayHello 没有参数值，不需要设置
saySomething=xxx 要说的话
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
  ```
1. 调用saySomething
  
  ```
./cmd-client.sh -s socket://127.0.0.1:13400 -Dtype=saySomething -DsaySomething=HOHO
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Host /127.0.0.1:13400 response:
HOHO
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
  ```
1. 调用sayHello
  
  ```
./cmd-client.sh -s socket://127.0.0.1:13400 -Dtype=sayHello
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Host /127.0.0.1:13400 response:
Hello
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
  ```