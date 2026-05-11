# C++ 游戏服务器开发学习课程

> 基于真实游戏服务器项目 (Unity客户端 + C++服务端分布式架构)

## 📚 课程概览

本课程分为 **5个阶段**，共 **30+ 章节**，带你从C++初学者成长为能够独立开发游戏服务器的专业工程师。

```
学习周期：约 3-4 个月
前置要求：C++ 基础语法
学习方式：理论 + 实践 + 项目
```

---

## 🎯 学习路径图

```
第一阶段        第二阶段        第三阶段         第四阶段         第五阶段
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│ C++基础 │───▶│ 网络编程 │───▶│ 服务器核心│───▶│ 业务逻辑 │───▶│ 性能优化 │
│  强化   │    │  基础   │    │  开发   │    │  开发   │    │  调优   │
└─────────┘    └─────────┘    └─────────┘    └─────────┘    └─────────┘
    │              │              │              │              │
    ▼              ▼              ▼              ▼              ▼
 4周            4周            4周            4周            2周
```

---

## 📖 第一阶段：C++ 基础强化 (4周)

### 第1章：C++ 核心概念回顾
**目标**：巩固C++基础知识，为服务器开发打下坚实基础

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 1.1 | C++ 内存模型（堆、栈、全局区）| 理解内存布局 |
| 1.2 | 指针与引用的深入理解 | 智能指针实现 |
| 1.3 | const 和 constexpr 的正确使用 | 编译期计算 |
| 1.4 | RAII 资源管理原则 | 文件锁封装 |

**📂 项目源码参考**：
- [GTSingleton.h](file:///workspace/Server/Client/Assets/Scripts/Frameworks/GTSingleton.cs) - Unity单例模式
- [GTSingletonObj.cpp](file:///workspace/Server/Src/ServerEngine/GTSingletonObj.h) - C++单例实现

### 第2章：面向对象设计模式
**目标**：掌握服务器开发中常用的设计模式

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 2.1 | 单例模式 (Singleton) | 全局日志管理器 |
| 2.2 | 工厂模式 (Factory) | 连接对象工厂 |
| 2.3 | 观察者模式 (Observer) | 事件系统 |
| 2.4 | 策略模式 (Strategy) | 消息处理器 |
| 2.5 | 命令模式 (Command) | GM命令系统 |

**📂 项目源码参考**：
```cpp
// ServerEngine/GTSingletonObj.h - 单例基类
class ServiceBase : public IDataHandler {
    static ServiceBase* GetInstancePtr();
    // ...
};
```

### 第3章：模板与泛型编程
**目标**：学会使用模板编写通用代码

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 3.1 | 函数模板与类模板 | 通用对象池 |
| 3.2 | 模板特化与偏特化 | 类型选择器 |
| 3.3 | 模板元编程入门 | 编译期计算 |
| 3.4 | variadic templates | 变参函数封装 |

**📂 项目源码参考**：
```cpp
// ServerEngine/LockFreeQueue.h - 模板队列
template<typename T>
class ArrayLockFreeQueue {
    T* m_pData;
    // ...
};
```

### 第4章：STL 深入理解
**目标**：熟练使用STL容器和算法

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 4.1 | vector/string 底层原理 | 内存分配优化 |
| 4.2 | map/unordered_map 对比 | 玩家对象存储 |
| 4.3 | deque/list 使用场景 | 消息队列 |
| 4.4 | 算法与迭代器 | 玩家搜索过滤 |

**📂 项目源码参考**：
```cpp
// LogicServer/PlayerManager.h
std::map<UINT64, CPlayerObject*> m_PlayerMap;
std::vector<CPlayerObject*> m_PlayerList;
```

---

## 🌐 第二阶段：网络编程基础 (4周)

### 第5章：Socket 编程入门
**目标**：理解网络通信原理，掌握TCP/UDP编程

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 5.1 | TCP/IP 协议栈详解 | 理解三次握手 |
| 5.2 | socket API 全面解析 | 简单聊天程序 |
| 5.3 | TCP 粘包与拆包问题 | 协议设计实践 |
| 5.4 | UDP 高效传输 | 实时性数据发送 |

**📂 项目源码参考**：
```cpp
// ServerEngine/CommonSocket.h - 跨平台Socket封装
class CommonSocket {
    static SOCKET CreateSocket(BOOL bReuse = FALSE);
    static BOOL SetRecvTimeout(SOCKET hSocket, UINT32 nTimeOutSec);
    static BOOL SetSendTimeout(SOCKET hSocket, UINT32 nTimeOutSec);
    // ...
};
```

### 第6章：高效I/O模型
**目标**：掌握高性能网络编程的核心技术

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 6.1 | select/poll 模型原理 | IO多路复用 |
| 6.2 | epoll 模型 (Linux) | 高并发服务器 |
| 6.3 | IOCP 模型 (Windows) | 完成端口编程 |
| 6.4 | libuv/Asio 框架对比 | 框架选型实践 |

**📂 项目源码参考**：
```cpp
// ServerEngine/NetManager.h - 网络管理器
class CNetManager {
    BOOL CreateCompletePort();              // IOCP
    BOOL CreateEventThread(UINT32 nNum);    // 事件线程
    BOOL WorkThread_ProcessEvent(UINT32 nParam);
    // ...
};

// ServerEngine/Connection.h - 连接对象
class CConnection {
    BOOL DoReceive();  // 跨平台接收
    BOOL DoSend();      // 跨平台发送
    // ...
};
```

### 第7章：消息协议设计
**目标**：设计高效、可扩展的游戏通信协议

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 7.1 | Protobuf 入门与使用 | 消息定义 |
| 7.2 | 协议头设计 | 自定义协议封装 |
| 7.3 | 消息ID规划 | 模块化消息管理 |
| 7.4 | 序列化与反序列化 | 数据打包解包 |

**📂 项目源码参考**：
```cpp
// Message/PacketHeader.h - 数据包头
struct PacketHeader {
    UINT32 dwSize;       // 包长度
    UINT32 dwMsgID;      // 消息ID
    UINT32 dwPacketNo;   // 包序号
    UINT32 CheckCode;     // 校验码
};

// Proto/Msg_ID.proto - 消息ID定义
enum MsgID {
    MSG_LOGIN_REQ = 1;
    MSG_LOGIN_ACK = 2;
    // ...
};
```

### 第8章：连接与会话管理
**目标**：实现稳定的客户端连接管理

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 8.1 | 连接池技术 | 对象复用 |
| 8.2 | 心跳检测机制 | 在线状态维护 |
| 8.3 | 断线重连处理 | 会话恢复 |
| 8.4 | 连接安全验证 | 非法连接拦截 |

**📂 项目源码参考**：
```cpp
// ServerEngine/Connection.h - 连接管理
class CConnection {
    UINT64 m_LastRecvTick;           // 最后接收时间
    ArrayLockFreeQueue<IDataBuffer*> m_SendBuffList;  // 发送队列
    BOOL CheckHeader(CHAR* m_pPacket);  // 包头校验
    // ...
};

// ServerEngine/ConnectionMgr.h - 连接管理器
class CConnectionMgr {
    std::vector<CConnection*> m_vtConnList;  // 连接列表
    CConnection* CreateConnection();
    CConnection* GetConnectionByID(UINT32 dwConnID);
};
```

---

## 🏗️ 第三阶段：游戏服务器核心 (4周)

### 第9章：服务器架构设计
**目标**：理解分布式游戏服务器架构

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 9.1 | 单服务器架构 | 最小服务器 |
| 9.2 | 分布式架构设计 | 多服务器通信 |
| 9.3 | 服务器类型划分 | 逻辑服/场景服 |
| 9.4 | 服务发现与注册 | 中心服务器 |

**📂 项目架构参考**：
```
┌──────────────────────────────────────────────────┐
│                 服务器架构                        │
├──────────────────────────────────────────────────┤
│  LoginServer    - 登录认证                        │
│  ProxyServer    - 代理转发                        │
│  LogicServer    - 逻辑服(核心业务)                │
│  GameServer     - 场景服(战斗/地图)               │
│  DBServer       - 数据库服                        │
│  CenterServer   - 中心服(协调)                   │
│  LogServer      - 日志服                          │
└──────────────────────────────────────────────────┘
```

### 第10章：消息分发系统
**目标**：实现高效的服务器消息路由

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 10.1 | 消息队列设计 | 异步消息处理 |
| 10.2 | 消息分发器 | 路由到处理函数 |
| 10.3 | 消息处理线程池 | 并发处理 |
| 10.4 | 跨服务器消息转发 | 代理转发 |

**📂 项目源码参考**：
```cpp
// ServerEngine/IBufferHandler.h - 数据处理器接口
class IDataHandler {
    virtual BOOL OnDataHandle(IDataBuffer* pDataBuffer, UINT32 nConnID) = 0;
    virtual BOOL OnCloseConnect(UINT32 nConnID) = 0;
};

// ServerEngine/ServiceBase.h - 服务基类
class ServiceBase : public IDataHandler {
    std::deque<NetPacket>* m_pRecvDataQueue;
    std::deque<NetPacket>* m_pDispathQueue;
    BOOL DispatchPacket(NetPacket* pNetPacket);
};
```

### 第11章：玩家对象管理
**目标**：设计与实现玩家对象生命周期管理

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 11.1 | 玩家对象结构设计 | 对象属性管理 |
| 11.2 | 玩家管理器 | 在线玩家追踪 |
| 11.3 | 对象池技术 | 减少分配开销 |
| 11.4 | 玩家数据持久化 | 登录/登出存档 |

**📂 项目源码参考**：
```cpp
// LogicServer/PlayerObject.h - 玩家对象
class CPlayerObject {
    UINT64 m_u64ID;                    // 玩家ID
    UINT32 m_dwProxyConnID;            // 代理连接ID
    std::vector<CModuleBase*> m_MoudleList;  // 模块列表
    
    BOOL OnLogin();                    // 登录处理
    BOOL OnLogout();                   // 登出处理
    BOOL SendMsgProtoBuf(UINT32 dwMsgID, const google::protobuf::Message& pdata);
};

// LogicServer/PlayerManager.h - 玩家管理器
class CPlayerManager {
    std::map<UINT64, CPlayerObject*> m_PlayerMap;
    CPlayerObject* GetPlayerByRoleID(UINT64 u64RoleID);
    CPlayerObject* CreatePlayer(UINT64 u64ID);
};
```

### 第12章：数据存储系统
**目标**：实现可靠的数据持久化

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 12.1 | MySQL 封装 | 数据库连接池 |
| 12.2 | SQLite 使用 | 轻量级配置存储 |
| 12.3 | 异步写入 | 批量数据更新 |
| 12.4 | 数据缓存 | Redis/Memcached |

**📂 项目源码参考**：
```cpp
// ServerEngine/DBInterface/DBConnection.h - 数据库连接
class DBConnection {
    BOOL Connect(const char* szHost, UINT16 wPort, const char* szUser, const char* szPass);
    BOOL ExecuteSQL(const char* szSQL);
    BOOL ExecuteProc(const char* szProcName);
};

// ServerEngine/DBInterface/CppMysql.h - MySQL封装
class CppMysql {
    std::vector<DBConnection*> m_vtDBConnection;
    DBConnection* GetConnection();
};
```

### 第13章：日志系统
**目标**：构建可追溯的日志系统

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 13.1 | 日志级别设计 | DEBUG/INFO/WARN/ERROR |
| 13.2 | 日志输出目标 | 文件/控制台/网络 |
| 13.3 | 异步日志写入 | 高性能日志 |
| 13.4 | 日志分析与监控 | 日志聚合 |

**📂 项目源码参考**：
```cpp
// ServerEngine/Log.h - 日志系统
class CLog {
    BOOL LogError(const CHAR* szLogFormat, ...);
    BOOL LogWarn(const CHAR* szLogFormat, ...);
    BOOL LogInfo(const CHAR* szLogFormat, ...);
    BOOL LogDebug(const CHAR* szLogFormat, ...);
};

// 使用示例
CLog::GetInstancePtr()->LogError("关闭连接，因为接收数据发生错误:%s!", 
    CommonFunc::GetLastErrorStr(nError).c_str());
```

### 第14章：定时器系统
**目标**：实现精确的时间调度

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 14.1 | 定时器原理 | 最小堆实现 |
| 14.2 | 帧同步定时器 | 固定更新频率 |
| 14.3 | 心跳定时器 | 在线状态维护 |
| 14.4 | 延迟任务调度 | 定时任务队列 |

**📂 项目源码参考**：
```cpp
// ServerEngine/TimerManager.h - 定时器管理
class CTimerManager {
    struct TimerItem {
        UINT64 uTimerID;
        UINT64 uExpireTime;
        std::function<void()> callback;
    };
    std::priority_queue<TimerItem> m_TimerQueue;
    BOOL AddTimer(UINT64 uInterval, std::function<void()> callback);
};

// ServerEngine/GTTimerManager.h - Unity定时器
class GTTimerManager : public GTObject {
    BOOL AddTimer(UINT32 nTimerID, UINT64 uDelay, 
                  GTBase::Functor_t functor, BOOL bLoop = FALSE);
};
```

---

## 🎮 第四阶段：业务逻辑开发 (4周)

### 第15章：模块化架构
**目标**：掌握游戏服务器模块化设计

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 15.1 | 模块基类设计 | 统一接口 |
| 15.2 | 背包模块 | 物品管理 |
| 15.3 | 装备模块 | 装备穿戴 |
| 15.4 | 技能模块 | 技能释放 |

**📂 项目源码参考**：
```cpp
// LogicServer/ModuleBase.h - 模块基类
class CModuleBase {
public:
    virtual BOOL OnCreate(UINT64 u64RoleID) = 0;
    virtual BOOL OnDestroy() = 0;
    virtual BOOL OnLogin() = 0;
    virtual BOOL OnLogout() = 0;
    virtual BOOL OnNewDay() = 0;
    virtual BOOL ReadFromDBLoginData(DBRoleLoginAck& Ack) = 0;
};

// 具体模块
class CBagModule : public CModuleBase { /* ... */ };
class CEquipModule : public CModuleBase { /* ... */ };
class CPetModule : public CModuleBase { /* ... */ };
```

### 第16章：消息处理系统
**目标**：实现模块化的消息处理

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 16.1 | 消息注册机制 | 宏定义简化 |
| 16.2 | 消息处理函数 | 参数解析 |
| 16.3 | 消息验证 | 参数校验 |
| 16.4 | 错误码处理 | 统一返回 |

**📂 项目源码参考**：
```cpp
// LogicServer/LogicMsgHandler.h - 消息处理器
class CLogicMsgHandler {
public:
    BOOL OnMsgRoleLoginReq(NetPacket* pNetPacket);
    BOOL OnMsgRoleLogoutReq(NetPacket* pNetPacket);
    BOOL OnMsgChatMessageReq(NetPacket* pNetPacket);
    // ...
};

// 注册消息处理
VOID CLogicMsgHandler::RegisterMessageHanler() {
    REGISTER_MESSAGE_HANDLER(MSG_ROLE_LOGIN_REQ, OnMsgRoleLoginReq);
    REGISTER_MESSAGE_HANDLER(MSG_ROLE_LOGOUT_REQ, OnMsgRoleLogoutReq);
}
```

### 第17章：场景与战斗系统
**目标**：实现游戏核心玩法

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 17.1 | 场景管理 | 地图加载 |
| 17.2 | AOI (视野管理) | 区域广播 |
| 17.3 | 寻路算法 | A*寻路实现 |
| 17.4 | 战斗计算 | 伤害公式 |

**📂 项目源码参考**：
```cpp
// GameServer/Scene.h - 场景对象
class CScene {
    std::map<UINT64, CSceneObject*> m_mapObject;
    std::map<INT32, std::vector<CSceneObject*>> m_mapGrid;
    BOOL AddObject(CSceneObject* pObject);
    BOOL RemoveObject(UINT64 u64ID);
};

// GameServer/AstarFinder.h - A*寻路
class CAstarFinder {
    BOOL FindPath(INT32 nStartX, INT32 nStartY, 
                  INT32 nEndX, INT32 nEndY,
                  std::vector<Position>& path);
};
```

### 第18章：组队与社交系统
**目标**：实现玩家交互功能

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 18.1 | 好友系统 | 好友关系管理 |
| 18.2 | 公会系统 | 帮派管理 |
| 18.3 | 组队副本 | 多人协作 |
| 18.4 | 聊天系统 | 多渠道聊天 |

**📂 项目源码参考**：
```cpp
// LogicServer/FriendModule.h - 好友模块
class CFriendModule : public CModuleBase {
    std::map<UINT64, FriendInfo> m_mapFriend;
    std::set<UINT64> m_setBlackList;
    BOOL AddFriend(UINT64 u64FriendID);
    BOOL RemoveFriend(UINT64 u64FriendID);
};

// LogicServer/Guild.h - 公会
class CGuild {
    UINT64 m_uGuildID;
    std::vector<GuildMember> m_vtMember;
    BOOL CreateGuild(UINT64 u64LeaderID, const std::string& strName);
};
```

### 第19章：任务与活动系统
**目标**：实现游戏目标系统

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 19.1 | 任务配置 | 静态数据驱动 |
| 19.2 | 任务触发 | 事件监听 |
| 19.3 | 活动管理 | 定时活动 |
| 19.4 | 奖励发放 | 物品/货币 |

**📂 项目源码参考**：
```cpp
// LogicServer/TaskModule.h - 任务模块
class CTaskModule : public CModuleBase {
    std::map<UINT32, TaskInfo> m_mapTask;
    BOOL NotifyTaskEvent(UINT32 dwEventID, UINT32 dwParam1, UINT32 dwParam2);
    BOOL CheckTaskComplete(UINT32 dwTaskID);
    BOOL GiveTaskReward(UINT32 dwTaskID);
};

// LogicServer/ActivityModule.h - 活动模块
class CActivityModule : public CModuleBase {
    std::map<UINT32, ActivityInfo> m_mapActivity;
    BOOL StartActivity(UINT32 dwActivityID);
    BOOL EndActivity(UINT32 dwActivityID);
};
```

### 第20章：商城与交易系统
**目标**：实现游戏经济系统

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 20.1 | 商城配置 | 商品管理 |
| 20.2 | 货币系统 | 多币种管理 |
| 20.3 | 购买流程 | 事务处理 |
| 20.4 | 交易限制 | 安全验证 |

**📂 项目源码参考**：
```cpp
// LogicServer/StoreModule.h - 商店模块
class CStoreModule : public CModuleBase {
    std::map<UINT32, StoreItem> m_mapStoreItem;
    BOOL BuyItem(UINT32 dwStoreID, UINT32 dwItemID, UINT32 dwCount);
    BOOL CheckCanBuy(UINT32 dwItemID, UINT32 dwCount);
};

// LogicServer/BagModule.h - 背包模块
class CBagModule : public CModuleBase {
    std::map<INT32, ItemData> m_mapItem;
    BOOL AddItem(UINT32 dwItemID, UINT32 dwCount);
    BOOL RemoveItem(UINT32 dwItemID, UINT32 dwCount);
};
```

---

## ⚡ 第五阶段：性能优化与调优 (2周)

### 第21章：内存管理优化
**目标**：减少内存分配开销

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 21.1 | 内存池原理 | 预分配机制 |
| 21.2 | 对象池实现 | 复用减少分配 |
| 21.3 | 定长内存分配 | slab分配器 |
| 21.4 | 内存泄漏检测 | 工具使用 |

**📂 项目源码参考**：
```cpp
// ServerEngine/MemObjectPool.h - 内存池
template<typename T>
class CMemObjectPool {
    std::vector<T*> m_FreeList;
    BOOL Init(UINT32 nInitCount);
    T* Alloc();
    BOOL Free(T* pObj);
};

// ServerEngine/GTObjectPool.h - Unity对象池
class GTObjectPool : public GTPoolManager {
    std::map<std::string, std::vector<GameObject*>> m_Pools;
    GameObject* GetObject(const char* szResName);
    BOOL ReleaseObject(GameObject* pObj);
};
```

### 第22章：并发编程
**目标**：充分利用多核CPU

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 22.1 | 多线程基础 | std::thread |
| 22.2 | 线程同步 | mutex/semaphore |
| 22.3 | 无锁数据结构 | Lock-free队列 |
| 22.4 | 线程池实现 | 任务调度 |

**📂 项目源码参考**：
```cpp
// ServerEngine/LockFreeQueue.h - 无锁队列
template<typename T>
class ArrayLockFreeQueue {
    std::atomic<int> m_nProduce;
    std::atomic<int> m_nConsume;
    T* m_pData;
public:
    BOOL push(T* item);
    BOOL pop(T*& item);
};

// ServerEngine/SpinLock.h - 自旋锁
class CSpinLock {
    std::atomic_flag m_Lock = ATOMIC_FLAG_INIT;
public:
    void lock();
    void unlock();
};
```

### 第23章：数据库性能优化
**目标**：提升数据访问效率

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 23.1 | 索引优化 | 查询加速 |
| 23.2 | 分表分库 | 水平分割 |
| 23.3 | 缓存策略 | 热数据缓存 |
| 23.4 | SQL优化 | 减少查询 |

### 第24章：网络性能优化
**目标**：降低网络延迟

| 课时 | 内容 | 实践项目 |
|------|------|----------|
| 24.1 | 协议压缩 | 数据精简 |
| 24.2 | 批量发送 | 减少 syscall |
| 24.3 | 连接复用 | HTTP/2 |
| 24.4 | CDN加速 | 静态资源 |

---

## 🎯 实践项目

### 项目一：最小聊天服务器 (第2阶段)
```
功能：
- TCP连接管理
- 消息广播
- 用户名管理
- 心跳检测

学习目标：
- Socket编程
- 多线程处理
- 消息协议设计
```

### 项目二：回合制战斗服务器 (第3-4阶段)
```
功能：
- 玩家登录注册
- 背包系统
- 技能系统
- 战斗计算
- 排行榜

学习目标：
- 模块化设计
- 消息分发
- 数据持久化
- 业务逻辑开发
```

### 项目三：MMO游戏服务器框架 (综合)
```
功能：
- 分布式架构
- 多服务器通信
- 场景管理
- 多人协作
- 完整业务模块

学习目标：
- 大型项目架构
- 性能优化
- 团队协作
- 工程化实践
```

---

## 📚 学习资源

### 推荐书籍
1. 《C++ Primer》- C++基础
2. 《Effective C++》- 高级特性
3. 《Unix网络编程》- 网络编程
4. 《Linux高性能服务器编程》- 服务器开发
5. 《游戏服务器架构》- 游戏特定知识

### 工具推荐
- **IDE**: CLion / Visual Studio
- **调试**: GDB / Visual Studio Debugger
- **内存检测**: Valgrind / AddressSanitizer
- **性能分析**: perf / Intel VTune
- **版本控制**: Git

---

## ⏱️ 学习时间安排

| 阶段 | 内容 | 周数 | 每天学习时间 |
|------|------|------|-------------|
| 第一阶段 | C++基础强化 | 4周 | 2-3小时 |
| 第二阶段 | 网络编程基础 | 4周 | 2-3小时 |
| 第三阶段 | 游戏服务器核心 | 4周 | 3-4小时 |
| 第四阶段 | 业务逻辑开发 | 4周 | 3-4小时 |
| 第五阶段 | 性能优化调优 | 2周 | 2-3小时 |
| **总计** | | **18周** | |

---

## ✅ 学习建议

1. **理论 + 实践**：每学一个概念，立即动手写代码
2. **阅读源码**：本项目的代码是最好的学习材料
3. **写博客**：总结学习成果，加深理解
4. **参与项目**：加入开源项目，积累经验
5. **持续学习**：技术更新快，保持学习热情

---

## 🚀 课程入口

建议从以下文件开始学习：

1. [ServerEngine/Connection.h](file:///workspace/Server/Src/ServerEngine/Connection.h) - 网络连接
2. [ServerEngine/NetManager.h](file:///workspace/Server/Src/ServerEngine/NetManager.h) - 网络管理
3. [LogicServer/PlayerObject.h](file:///workspace/Server/Src/LogicServer/PlayerObject.h) - 玩家对象
4. [LogicServer/ModuleBase.h](file:///workspace/Server/Src/LogicServer/ModuleBase.h) - 模块基类
5. [LogicServer/LogicMsgHandler.h](file:///workspace/Server/Src/LogicServer/LogicMsgHandler.h) - 消息处理

祝你学习顺利！ 🎮
