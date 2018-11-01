ResourceManager类是Yarn核心组件RM的实现。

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

  private ClientRMService clientRM;

  protected ApplicationMasterService masterService;

  protected NMLivelinessMonitor nmLivelinessMonitor;

  protected NodesListManager nodesListManager;

  protected RMAppManager rmAppManager;  //管理RM应用

  protected ApplicationACLsManager applicationACLsManager;    //管理应用访问控制列表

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