通过添加新的功能，YARN为Apache Hadoop的工作流程带来了新的组件。这些组件为用户提供了更加细粒度的控制，并且同时为Hadoop生态系统提供了更高级别的功能。

1、ResourceManager

Yarn ResourceManager是一个纯粹的调度器，他根据应用程序的资源请求严格限制系统的可用资源。在保证容量、公平性及服务等级（SLA）前提下，优化集群资源利用率，即让所有资源都被充分利用。为了适用不用的策略，ResourceManager有一个可插拔的调度器来应用不同的调度算法，例如，有些事注重容量，有些注重公平调度。

2、ApplicationMaster

YARN中一个重要的新概念是ApplicationMaster。ApplicationMaster实际上是特定框架库的一个实例，负责与ResourceManager协商资源，并和NodeManager协同工作来执行和监控Container以及他们的资源消耗。他有负责与ResourceManager协商并获取合适的资源Container，跟踪他们的状态，以及监控其进展。

ApplicationMaster的设计使Yarn可以提供以下新的重要特性。
* 可扩展性:ApplicationMaster提供了JobTracker中很多与作业相关的功能，借此系统可以显著地提升可扩展性。仿真结果表明，在没有明显问题的前提下，作业可以扩展到1000个现代硬件节点组成的集群。作为一个单纯的调度器，ResourceManager不必提供扩集群的资源容错等功能。通过将容错功能转移到ApplicationMaster中，控制就变得局部化，而不是全局的。此外，由于ApplicationMaster是与应用程序一一对应的，因此它基本不会成为集群中的瓶颈。
* 开放性：将所有应用框架相关的代码都转移到ApplicationMaster，使系统变得通用，这样就可以支持如MapReduce，MPI和图计算等多种框架。

这些特性是YARN下列几项关键设计决策的结果：
* 将所有的复杂性（尽可能的）交给到ApplicationMaster，同时提供足够的功能给应用框架的开发者，使之具有足够的灵活性和能力。
* 因为ApplicationMaster本质上还是用户端代码，因此不能信任。换言之，ApplicationMaster不是一个特权任务。
* YARN系统（ResourceManager和NodeManager）必须保护自己免受错误的后者恶意的ApplicationMaster的影响，并拥有所有的资源授权。

3、资源模型

YARN提供了非常通用的应用资源模型。一个应用（通过ApplicationMaster）可以请求非常具体的资源，如下所示：
* 资源名称（包括主机名称，机架名称，以及可能的复杂的网络拓扑）
* 内存量
* CPU（核数/类型）
* 其他资源，如disk/network I/O，GPU等资源

4、ResourceRequest和Container


