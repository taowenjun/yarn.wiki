ResourceManager类是Yarn核心组件RM的实现。

首先看一下main方法：如果-format-state-store，删除RMStateStore，否则正常启动

   public static void main(String argv[]) {

      Configuration conf = new YarnConfiguration();
      GenericOptionsParser hParser = new GenericOptionsParser(conf, argv);
      argv = hParser.getRemainingArgs();
      // If -format-state-store, then delete RMStateStore; else startup normally
      if (argv.length >= 1) {
        if (argv[0].equals("-format-state-store")) {
          deleteRMStateStore(conf);
        } else if (argv[0].equals("-remove-application-from-state-store")
            && argv.length == 2) {
          removeApplication(conf, argv[1]);
        } else {
          printUsage(System.err);
        }
      } else {
        ResourceManager resourceManager = new ResourceManager();
        ShutdownHookManager.get().addShutdownHook(
          new CompositeServiceShutdownHook(resourceManager),
          SHUTDOWN_HOOK_PRIORITY);
        resourceManager.init(conf);
        resourceManager.start();
      }

  }

ResourceManager有如下属性：

  public static final int SHUTDOWN_HOOK_PRIORITY = 30;    //ResourceManager shutdown hook的优先级

  public static final int EPOCH_BIT_SHIFT = 40;     //Used for generation of various ids.

  private static long clusterTimeStamp = System.currentTimeMillis();   //集群时间戳

  public static final String UI2_WEBAPP_NAME = "/ui2";    //ui2 webapp名称

  // "Always On" services. 不考虑HA状态
 
  protected RMContextImpl rmContext;  

  private Dispatcher rmDispatcher;

  protected AdminService adminService;

  /**
   * "Active" services. Services that need to run only on the Active RM.
   * These services are managed (initialized, started, stopped) by the
   * {@link CompositeService} RMActiveServices.
   *
   * RM is active when (1) HA is disabled, or (2) HA is enabled and the RM is
   * in Active state.
   */

  protected RMActiveServices activeServices;

  protected RMSecretManagerService rmSecretManagerService;

  protected ResourceScheduler scheduler;  

  protected ReservationSystem reservationSystem;

  private ClientRMService clientRM;//这个服务实现了基本的客户端到ResourceManager的接口ApplicationClientProtocol。该组件处理所有来自客户端到ResourceManager的远程过程调用（RPC）通信，包括如下的操作：
* 应用程序的提交
* 应用程序的终止
* 获取应用程序，队列，集群统计，用户ACL及更多的信息

  protected ApplicationMasterService masterService;

  protected NMLivelinessMonitor nmLivelinessMonitor;

  protected NodesListManager nodesListManager;  //在ResourceManager内存中的一个集合，包括有效的节点和被排除的节点。他通过读
yarn.resourcemanager.nodes.include-path和yarn.resourcemanager.nodes.exclude-path说明的主机配置文件的属性，根据这些文件初始化节点的列表。他也跟踪由管理员明确进行退役的节点。

  protected RMAppManager rmAppManager;  //管理RM应用

  protected ApplicationACLsManager applicationACLsManager;    //类似客户端和管理员的请求这样面向用户的API，ResourceManager需要进行控制，这样只有认证过的用户可以访问。这个组件管理了每个应用程序的ACL，确保他们得到实施。ResourceManager可以通过设置配置属性yarn.acl.enable为true来启用应用程序的ACL。有两种类型的应用程序访问：查看和修改应用程序。查看访问的ACL决定哪些用户可以通过RPC接口查看一些或者所有应用程序的相关细节，Web UI及Web服务。修改的ACL决定哪些用户可以“修改”应用程序（杀死应用程序等）。

  protected QueueACLsManager queueACLsManager;        //管理队列访问控制列表

  private FederationStateStoreService federationStateStoreService;    //提供加入联邦服务

  private WebApp webApp;

  private AppReportFetcher fetcher = null;        

  protected ResourceTrackerService resourceTracker;

  private JvmMetrics jvmMetrics;    //JVM相关的度量

  private boolean curatorEnabled = false;

  private ZKCuratorManager zkManager;     //操作ZK

  private final String zkRootNodePassword = Long.toString(new SecureRandom().nextLong());

  private boolean recoveryEnabled;

  protected String webAppAddress;

  private ConfigurationProvider configurationProvider = null;

  /** End of Active services */

  private Configuration conf;    //配置文件

  private UserGroupInformation rmLoginUGI;   //用户组信息