Hadoop Yarn分为5部分：API、Common、Applications、Client和Server，他们的内容具体如下：

YARN API（hadoop-yarn-api目录）：给出了YARN内存涉及的4个主要RPC协议的Java声明和Protocol Buffers定义，这4个RPC协议分别是ApplicationClientProtocol、ApplicationMasterProtocol、ContainerManagementProtocol和ResourceManagerAdministrationProtocol。

YARN Common（hadoop-yarn-common目录）：该部分包含了YARN底层库实现，包括事件库、服务库、状态机库、Web界面库等。

YARN Applications（hadoop-yarn-applications目录）：该部分包含了两个Application编程实例，分别是distributedshell和Unmanaged AM。

YARN Client（hadoop-yarn-client目录）：该部分封装了几个与YARN RPC协议交互相关的库，方便用户开发应用程序。

YARN Server（hadoop-yarn-server目录）：该部分给出了YARN的核心实现，包括ResourceManager、NodeManager、资源管理器等核心组件的实现。