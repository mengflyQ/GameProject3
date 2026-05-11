# 第一章：C++ 核心概念回顾

> 本章将带你深入理解C++的核心概念，为服务器开发打下坚实基础

## 📋 章节概览

```
学习时长：4周
难度等级：⭐⭐
前置知识：C++ 基础语法
```

## 🎯 学习目标

- [ ] 深入理解C++内存模型
- [ ] 掌握指针与引用的区别和使用场景
- [ ] 理解const和constexpr的正确使用
- [ ] 掌握RAII资源管理原则
- [ ] 能够编写高效的C++代码

---

## 1.1 C++ 内存模型

### 1.1.1 内存区域划分

C++程序在内存中分为以下几个区域：

```
┌────────────────────────────────────────────────────────┐
│                    进程内存布局                          │
├────────────────────────────────────────────────────────┤
│                                                        │
│  代码段 (Code Segment)     - 只读，存放程序指令         │
│  ├─────────────────────────────────────────────────┤   │
│                                                        │
│  全局/静态区 (Data Segment)  - 已初始化的全局变量       │
│  ├─────────────────────────────────────────────────┤   │
│                                                        │
│  BSS段 (BSS Segment)       - 未初始化的全局/静态变量   │
│  ├─────────────────────────────────────────────────┤   │
│                                                        │
│  堆 (Heap)                 - 动态分配，new/delete     │
│  ├─────────────────────────────────────────────────┤   │
│                                                        │
│  栈 (Stack)                - 函数调用，局部变量         │
│  ├─────────────────────────────────────────────────┤   │
│                                                        │
│  保留区域                      其他用途                 │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### 1.1.2 各种变量的存储位置

```cpp
#include <iostream>

// 全局变量 - 存储在 Data Segment
int g_globalVar = 100;

// 未初始化全局变量 - 存储在 BSS 段
int g_uninitVar;

// 静态变量 - 存储在 Data Segment
static int g_staticVar = 200;

class Player {
public:
    // 静态成员变量 - 存储在 Data Segment
    static int s_playerCount;
    
    // 成员变量 - 存储在堆或栈（取决于对象创建方式）
    int m_level;
    std::string m_name;
    
    Player() : m_level(1) {}
};

int Player::s_playerCount = 0;

void FunctionExample() {
    // 局部变量 - 存储在 Stack
    int localVar = 10;
    
    // 动态分配 - 存储在 Heap
    int* dynamicVar = new int(20);
    
    // 使用 dynamicVar...
    
    delete dynamicVar;  // 必须手动释放
}

int main() {
    // 局部变量
    int stackVar = 30;
    
    // 动态分配
    Player* player = new Player();
    
    std::cout << "全局变量地址: " << &g_globalVar << std::endl;
    std::cout << "静态变量地址: " << &g_staticVar << std::endl;
    std::cout << "局部变量地址: " << &stackVar << std::endl;
    std::cout << "堆变量地址: " << player << std::endl;
    
    delete player;
    
    return 0;
}
```

### 1.1.3 服务器开发中的内存注意事项

```cpp
// 服务器开发中的内存管理原则

class ServerConfig {
private:
    char* m_serverName;      // 指针成员
    int* m_serverPorts;      // 动态数组指针
    size_t m_portCount;      // 数组大小
    
public:
    ServerConfig() : m_serverName(nullptr), m_serverPorts(nullptr), m_portCount(0) {}
    
    // 正确：初始化列表
    void Init(const char* name, size_t portCount) {
        // 分配内存
        m_serverName = new char[strlen(name) + 1];
        strcpy(m_serverName, name);
        
        m_serverPorts = new int[portCount];
        m_portCount = portCount;
    }
    
    // 正确：析构函数释放资源
    ~ServerConfig() {
        if (m_serverName) {
            delete[] m_serverName;
            m_serverName = nullptr;
        }
        
        if (m_serverPorts) {
            delete[] m_serverPorts;
            m_serverPorts = nullptr;
        }
    }
    
    // 正确：使用智能指针更安全
    void InitSmart(const std::string& name, size_t portCount) {
        // 使用智能指针自动管理内存
        // std::unique_ptr<char[]> namePtr(new char[name.length() + 1]);
    }
};
```

### 1.1.4 内存对齐

```cpp
#include <iostream>
#include <cstddef>

struct PacketHeader {
    UINT32 dwSize;       // 4字节
    UINT32 dwMsgID;      // 4字节
    UINT64 u64UserID;    // 8字节
    
    // 编译器可能会插入padding
};

// #pragma pack 指定1字节对齐，消除padding
#pragma pack(push, 1)
struct TightPacketHeader {
    UINT32 dwSize;
    UINT32 dwMsgID;
    UINT64 u64UserID;
};
#pragma pack(pop)

int main() {
    std::cout << "普通结构体大小: " << sizeof(PacketHeader) << std::endl;
    std::cout << "对齐后大小: " << sizeof(TightPacketHeader) << std::endl;
    
    std::cout << "PacketHeader 对齐要求: " << alignof(PacketHeader) << std::endl;
    std::cout << "TightPacketHeader 对齐要求: " << alignof(TightPacketHeader) << std::endl;
    
    return 0;
}
```

**输出示例**：
```
普通结构体大小: 16  // 可能因为对齐变成16字节
对齐后大小: 12      // 实际数据大小
```

### 1.1.5 实践项目：内存布局观察器

```cpp
#include <iostream>
#include <string>
#include <vector>

class MemoryLayoutObserver {
public:
    static void PrintAddress(const std::string& name, void* ptr) {
        std::cout << name << " @ " << ptr 
                  << " (大小: " << sizeof(ptr) << "字节)"
                  << std::endl;
    }
    
    static void PrintSize(const std::string& name, size_t size) {
        std::cout << name << " size = " << size << " 字节" << std::endl;
    }
};

// 全局变量
int g_int = 42;
int g_int_arr[100];
const int g_const_int = 100;
std::string g_string = "Global String";

int main() {
    std::cout << "=== C++ 内存布局观察 ===" << std::endl;
    std::cout << std::endl;
    
    // 全局/静态区域
    std::cout << "--- 全局/静态区域 ---" << std::endl;
    MemoryLayoutObserver::PrintAddress("全局变量 g_int", &g_int);
    MemoryLayoutObserver::PrintAddress("全局常量 g_const_int", const_cast<int*>(&g_const_int));
    MemoryLayoutObserver::PrintAddress("全局字符串 g_string", (void*)g_string.c_str());
    std::cout << std::endl;
    
    // 栈区域
    std::cout << "--- 栈区域 ---" << std::endl;
    int stack_var = 1;
    int stack_arr[10];
    struct LocalStruct {
        int a;
        double b;
        char c;
    } local_struct;
    
    MemoryLayoutObserver::PrintAddress("栈变量 stack_var", &stack_var);
    MemoryLayoutObserver::PrintAddress("栈数组 stack_arr", stack_arr);
    MemoryLayoutObserver::PrintAddress("栈结构体 local_struct", &local_struct);
    std::cout << std::endl;
    
    // 堆区域
    std::cout << "--- 堆区域 ---" << std::endl;
    int* heap_int = new int(100);
    int* heap_arr = new int[100];
    std::string* heap_string = new std::string("Heap String");
    
    MemoryLayoutObserver::PrintAddress("堆整数 heap_int", heap_int);
    MemoryLayoutObserver::PrintAddress("堆数组 heap_arr", heap_arr);
    MemoryLayoutObserver::PrintAddress("堆字符串 heap_string", heap_string);
    std::cout << std::endl;
    
    // 打印大小
    std::cout << "--- 大小比较 ---" << std::endl;
    MemoryLayoutObserver::PrintSize("int", sizeof(int));
    MemoryLayoutObserver::PrintSize("int*", sizeof(int*));
    MemoryLayoutObserver::PrintSize("double", sizeof(double));
    MemoryLayoutObserver::PrintSize("std::string (小字符串)", sizeof(std::string));
    
    // 释放堆内存
    delete heap_int;
    delete[] heap_arr;
    delete heap_string;
    
    return 0;
}
```

### 1.1.6 课后练习

1. **思考题**：为什么服务器程序中要避免频繁的 `new/delete`？
2. **实践题**：编写程序验证不同数据类型的内存对齐
3. **进阶题**：实现一个简单的内存池类

---

## 1.2 指针与引用的深入理解

### 1.2.1 指针 vs 引用 对比

```cpp
#include <iostream>

void PointerVsReferenceDemo() {
    int value = 42;
    
    // 指针
    int* ptr = &value;
    *ptr = 100;  // 通过指针修改值
    ptr = nullptr;  // 指针可以重新赋值
    
    // 引用
    int& ref = value;
    ref = 200;  // 通过引用修改值
    // ref = nullptr;  // 错误！引用必须在创建时绑定，之后不能改变
    
    std::cout << "value = " << value << std::endl;  // 输出: 200
}

int main() {
    PointerVsReferenceDemo();
    return 0;
}
```

**核心区别**：

| 特性 | 指针 | 引用 |
|------|------|------|
| 创建时必须初始化 | ❌ | ✅ |
| 可以重新赋值 | ✅ | ❌ |
| 可以为nullptr | ✅ | ❌ |
| 可以有多级 | ✅ (`int**`) | ❌ |
| 语法简洁 | ❌ (`*ptr`) | ✅ |

### 1.2.2 服务器开发中的使用场景

```cpp
// 场景1：函数参数 - 使用引用避免NULL检查
class PlayerManager {
public:
    // 好习惯：使用引用，参数不能为NULL
    BOOL GetPlayerByID(UINT64 u64ID, Player*& pPlayer) {
        auto it = m_PlayerMap.find(u64ID);
        if (it == m_PlayerMap.end()) {
            return FALSE;
        }
        pPlayer = it->second;
        return TRUE;
    }
    
    // 更现代的方式：使用指针但明确表示可为NULL
    Player* FindPlayer(UINT64 u64ID) {
        auto it = m_PlayerMap.find(u64ID);
        if (it != m_PlayerMap.end()) {
            return it->second;
        }
        return nullptr;
    }
    
private:
    std::map<UINT64, Player*> m_PlayerMap;
};

// 场景2：性能敏感的数据传递
void SendPlayerData(Player& player) {
    // 使用引用避免复制
    // 如果Player很大，复制会很慢
    SendBuffer(&player, sizeof(Player));
}

// 场景3：可选参数使用指针
BOOL CreateModule(Player* pPlayer /* 可选 */) {
    if (pPlayer != nullptr) {
        pPlayer->AddModule();
    }
    return TRUE;
}

// 场景4：避免垂悬指针 - 使用智能指针
#include <memory>

class Connection {
public:
    static std::shared_ptr<Connection> Create() {
        return std::make_shared<Connection>();
    }
    
private:
    Connection() = default;
};

void SmartPointerDemo() {
    // 自动内存管理，避免内存泄漏
    auto conn = Connection::Create();
    
    // 引用计数为0时自动释放
    // 不需要手动delete
}
```

### 1.2.3 指针运算与数组

```cpp
#include <cstring>

class PacketBuffer {
private:
    char m_buffer[8192];
    size_t m_writePos;
    size_t m_readPos;
    
public:
    PacketBuffer() : m_writePos(0), m_readPos(0) {}
    
    // 指针运算：写入数据
    BOOL Write(const void* data, size_t size) {
        if (m_writePos + size > sizeof(m_buffer)) {
            return FALSE;
        }
        
        // 指针运算：memcpy使用指针
        memcpy(m_buffer + m_writePos, data, size);
        m_writePos += size;
        return TRUE;
    }
    
    // 指针运算：读取数据
    BOOL Read(void* data, size_t size) {
        if (m_readPos + size > m_writePos) {
            return FALSE;
        }
        
        memcpy(data, m_buffer + m_readPos, size);
        m_readPos += size;
        return TRUE;
    }
};
```

### 1.2.4 this指针

```cpp
class Player {
private:
    UINT64 m_u64ID;
    INT32  m_level;
    
public:
    // 隐式this指针
    void SetLevel(INT32 level) {
        this->m_level = level;  // 显式使用this
    }
    
    // 返回自身引用用于链式调用
    Player& SetID(UINT64 id) {
        m_u64ID = id;
        return *this;  // 返回自身
    }
    
    Player& SetLevel2(INT32 level) {
        m_level = level;
        return *this;  // 链式调用支持
    }
    
    // 比较地址
    BOOL IsSamePlayer(const Player* other) const {
        return this == other;  // 比较指针地址
    }
};
```

### 1.2.5 智能指针详解

```cpp
#include <memory>

// ==================== unique_ptr ====================
class UniquePtrDemo {
public:
    static void Demo() {
        // 独占所有权 - 不能复制，只能移动
        std::unique_ptr<Player> player1 = std::make_unique<Player>();
        
        // 移动语义
        std::unique_ptr<Player> player2 = std::move(player1);
        // player1 现在为空
        
        // 自定义删除器
        auto deleter = [](Player* p) {
            std::cout << "Custom delete Player" << std::endl;
            delete p;
        };
        std::unique_ptr<Player, decltype(deleter)> player3(new Player(), deleter);
    }
};

// ==================== shared_ptr ====================
class SharedPtrDemo {
public:
    static void Demo() {
        // 引用计数共享
        auto player1 = std::make_shared<Player>();
        {
            auto player2 = player1;  // 引用计数增加到2
            std::cout << "Ref count: " << player1.use_count() << std::endl;
        }  // player2 销毁，引用计数回到1
        
        // 循环引用问题
        // class A { shared_ptr<B> b; };
        // class B { shared_ptr<A> a; };
        // 需要 weak_ptr 解决
    }
};

// ==================== weak_ptr ====================
class WeakPtrDemo {
public:
    static void Demo() {
        auto player = std::make_shared<Player>();
        std::weak_ptr<Player> weakPlayer = player;
        
        // 检查是否有效
        if (auto sp = weakPlayer.lock()) {
            // sp 有效，可以使用
        }
        
        player.reset();  // 释放
        
        if (weakPlayer.expired()) {
            // 已过期
        }
    }
};
```

### 1.2.6 服务器开发中的指针使用规范

```cpp
// 服务器开发最佳实践

class Connection {
private:
    UINT32 m_dwConnID;
    
public:
    UINT32 GetConnID() const { return m_dwConnID; }
};

class ConnectionManager {
private:
    std::map<UINT32, Connection*> m_Connections;
    
public:
    // 好习惯1：使用引用代替指针表示"必须存在"
    Connection& GetConnection(UINT32 connID) {
        auto it = m_Connections.find(connID);
        if (it == m_Connections.end()) {
            throw std::runtime_error("Connection not found");
        }
        return *it->second;
    }
    
    // 好习惯2：使用指针表示"可能不存在"
    Connection* FindConnection(UINT32 connID) {
        auto it = m_Connections.find(connID);
        if (it != m_Connections.end()) {
            return it->second;
        }
        return nullptr;
    }
    
    // 好习惯3：使用智能指针管理生命周期
    std::shared_ptr<Connection> CreateConnection() {
        auto conn = std::make_shared<Connection>();
        m_Connections[conn->GetConnID()] = conn.get();
        return conn;
    }
    
    // 好习惯4：清除垂悬指针
    void OnConnectionClose(UINT32 connID) {
        m_Connections.erase(connID);
    }
};
```

### 1.2.7 实践项目：实现安全的对象管理器

```cpp
#include <iostream>
#include <map>
#include <memory>
#include <vector>

template<typename T>
class ObjectManager {
private:
    std::map<UINT64, std::shared_ptr<T>> m_objects;
    std::vector<std::weak_ptr<T>> m_trackingList;  // 弱引用追踪
    
public:
    template<typename... Args>
    std::shared_ptr<T> Create(UINT64 id, Args&&... args) {
        auto obj = std::make_shared<T>(std::forward<Args>(args)...);
        m_objects[id] = obj;
        m_trackingList.emplace_back(obj);  // 添加追踪
        return obj;
    }
    
    std::shared_ptr<T> Get(UINT64 id) {
        auto it = m_objects.find(id);
        if (it != m_objects.end()) {
            return it->second;
        }
        return nullptr;
    }
    
    BOOL Destroy(UINT64 id) {
        auto it = m_objects.find(id);
        if (it != m_objects.end()) {
            m_objects.erase(it);
            return TRUE;
        }
        return FALSE;
    }
    
    void CleanupExpired() {
        m_trackingList.erase(
            std::remove_if(m_trackingList.begin(), m_trackingList.end(),
                [](const std::weak_ptr<T>& wp) { return wp.expired(); }),
            m_trackingList.end()
        );
    }
    
    size_t GetCount() const { return m_objects.size(); }
};

// 测试
class TestObject {
public:
    int value;
    TestObject(int v = 0) : value(v) {}
};

int main() {
    ObjectManager<TestObject> manager;
    
    auto obj1 = manager.Create(1, 100);
    auto obj2 = manager.Create(2, 200);
    
    std::cout << "对象数量: " << manager.GetCount() << std::endl;
    
    // 获取对象
    if (auto obj = manager.Get(1)) {
        std::cout << "Obj1 value: " << obj->value << std::endl;
    }
    
    // 销毁对象
    manager.Destroy(1);
    std::cout << "销毁后数量: " << manager.GetCount() << std::endl;
    
    return 0;
}
```

### 1.2.8 课后练习

1. **思考题**：在什么场景下必须使用指针而不是引用？
2. **实践题**：将下列代码改为使用智能指针
3. **进阶题**：实现一个循环引用检测器

```cpp
// 待改写代码
class Node {
public:
    Node* next;
    Node* prev;
    int data;
};
```

---

## 1.3 const 和 constexpr 的正确使用

### 1.3.1 const 基础

```cpp
// 1. const 变量
const int MAX_PLAYERS = 10000;
int const MAX_BUFFER = 8192;  // 与上面等价

// 2. const 指针
int value = 10;
int* ptr1 = &value;         // 普通指针
const int* ptr2 = &value;   // 指向const的指针，不能通过ptr2修改value
int* const ptr3 = &value;   // const指针，指针本身不能改变
const int* const ptr4 = &value;  // 两者都是const

// 3. const 引用
const int& ref = value;  // 不能通过ref修改value

// 4. const 成员函数
class Player {
    INT32 m_level;
public:
    INT32 GetLevel() const {  // 不能修改成员变量
        return m_level;
        // m_level = 10;  // 错误！
    }
    
    const char* GetName() const { return "Player"; }
};
```

### 1.3.2 const 在服务器开发中的应用

```cpp
// 应用1：保护配置数据
class ServerConfig {
private:
    const UINT16 m_port;  // 初始化列表中初始化
    const std::string m_serverName;
    const size_t m_maxConnections;
    
public:
    ServerConfig(UINT16 port, const std::string& name, size_t maxConn)
        : m_port(port), m_serverName(name), m_maxConnections(maxConn) {}
    
    UINT16 GetPort() const { return m_port; }
    const std::string& GetName() const { return m_serverName; }
    size_t GetMaxConnections() const { return m_maxConnections; }
};

// 应用2：const引用参数 - 避免不必要的复制
class Packet {
public:
    // 好习惯：不需要修改的参数用const引用
    static BOOL BuildLoginPacket(const std::string& username, 
                                 const std::string& password,
                                 std::vector<char>& outBuffer) {
        // username和password不会被修改
        // outBuffer用于输出
        return TRUE;
    }
};

// 应用3：const方法重载
class Player {
private:
    INT32 m_level;
    
public:
    // 普通版本
    INT32 GetLevel() { return m_level; }
    
    // const版本 - 重载
    INT32 GetLevel() const { return m_level; }
};

void Demo() {
    Player player;
    const Player& constRef = player;
    
    player.GetLevel();      // 调用普通版本
    constRef.GetLevel();    // 调用const版本
}

// 应用4：mutable - 某些成员可以在const方法中修改
class Cache {
private:
    mutable std::map<std::string, std::vector<char>> m_cache;
    mutable time_t m_lastCacheTime;
    
public:
    const std::vector<char>& GetCachedData(const std::string& key) const {
        // 可以在const方法中修改mutable成员
        if (m_cache.find(key) == m_cache.end()) {
            // 加载数据...
            m_lastCacheTime = time(nullptr);
        }
        return m_cache[key];
    }
};
```

### 1.3.3 constexpr 编译期计算

```cpp
// C++11 constexpr
constexpr int MAX_BUFFER_SIZE = 8192;
constexpr int CalculateBufferSize(int players) {
    return players * sizeof(Player);
}

// C++14 constexpr - 可以在函数中使用更多语句
constexpr int Fib(int n) {
    if (n <= 1) return n;
    return Fib(n - 1) + Fib(n - 2);
}

// C++17 constexpr - 更加灵活
constexpr auto MAX_MSG_ID = 400000;

// 使用场景：数组大小
class MessageHandler {
    // 编译期确定大小
    std::array<void(*)(NetPacket*), MAX_MSG_ID> m_handlers;
};

// constexpr 类
class ConstExprPoint {
public:
    int x, y;
    
    constexpr ConstExprPoint(int x = 0, int y = 0) : x(x), y(y) {}
    
    constexpr int GetX() const { return x; }
    constexpr int GetY() const { return y; }
};

constexpr ConstExprPoint operator+(const ConstExprPoint& a, const ConstExprPoint& b) {
    return ConstExprPoint(a.GetX() + b.GetX(), a.GetY() + b.GetY());
}

// 编译期计算
constexpr ConstExprPoint pos1(1, 2);
constexpr ConstExprPoint pos2(3, 4);
constexpr ConstExprPoint pos3 = pos1 + pos2;  // 编译期完成加法
```

### 1.3.4 const vs constexpr 选择

```cpp
// 选择指南

// 1. 运行时常量 - const
const int MaxPlayers = 10000;           // 需要动态值时用const
const std::string ConfigPath = "/etc/server.conf";  // 字符串常量

// 2. 编译期常量 - constexpr
constexpr int MaxPacketSize = 32768;    // 编译期确定
constexpr int HashSeed = 0x12345678;     // 编译期确定
constexpr size_t BufferCount = 16;      // 数组大小

// 3. C++17 inline constexpr
class MessageID {
public:
    static inline constexpr UINT32 LOGIN = 1;
    static inline constexpr UINT32 LOGOUT = 2;
    static inline constexpr UINT32 CHAT = 3;
};

// 4. enum class (另一种常量定义方式)
enum class MsgID : UINT32 {
    LOGIN = 1,
    LOGOUT = 2,
    CHAT = 3,
    MAX_MSG_ID = 400000
};

// 使用
if (msgID == static_cast<UINT32>(MsgID::LOGIN)) {
    // 处理登录消息
}
```

### 1.3.5 const 和性能优化

```cpp
#include <vector>

class DataProcessor {
private:
    // const引用参数 - 避免复制，提高性能
    void ProcessData(const std::vector<int>& input, 
                     std::vector<int>& output) {
        output.reserve(input.size());
        for (const auto& val : input) {  // const引用遍历
            if (val > 0) {
                output.push_back(val);
            }
        }
    }
    
public:
    // const方法 - 允许多线程同时调用
    INT32 CalculateChecksum() const {
        // 这个方法可以同时被多个线程调用
        // 因为const保证不修改状态
        return 0;
    }
};
```

### 1.3.6 实践项目：配置系统

```cpp
#include <iostream>
#include <string>
#include <map>

class ConfigValue {
private:
    std::string m_value;
    
public:
    ConfigValue(const char* value) : m_value(value) {}
    ConfigValue(int value) : m_value(std::to_string(value)) {}
    
    template<typename T>
    T As() const {
        if constexpr (std::is_same_v<T, int>) {
            return std::stoi(m_value);
        } else if constexpr (std::is_same_v<T, double>) {
            return std::stod(m_value);
        } else if constexpr (std::is_same_v<T, std::string>) {
            return m_value;
        }
    }
};

class ServerConfig {
private:
    // 所有配置都是const，运行期间不可修改
    const UINT16 m_port;
    const INT32 m_maxPlayers;
    const INT64 m_startTime;
    const bool m_enableDebug;
    const std::string m_serverName;
    
    std::map<std::string, ConfigValue> m_customConfig;
    
public:
    ServerConfig()
        : m_port(8888),
          m_maxPlayers(10000),
          m_startTime(0),
          m_enableDebug(false),
          m_serverName("GameServer") {
        m_customConfig["log_level"] = "INFO";
        m_customConfig["max_retry"] = 3;
    }
    
    // 所有getter都是const方法
    UINT16 GetPort() const { return m_port; }
    INT32 GetMaxPlayers() const { return m_maxPlayers; }
    bool IsDebugEnabled() const { return m_enableDebug; }
    const std::string& GetServerName() const { return m_serverName; }
    
    // 模板化的配置获取
    template<typename T>
    T GetConfig(const std::string& key, T defaultValue) const {
        auto it = m_customConfig.find(key);
        if (it != m_customConfig.end()) {
            return it->second.As<T>();
        }
        return defaultValue;
    }
};

int main() {
    const ServerConfig config;  // const对象
    
    std::cout << "Port: " << config.GetPort() << std::endl;
    std::cout << "Max Players: " << config.GetMaxPlayers() << std::endl;
    std::cout << "Server Name: " << config.GetServerName() << std::endl;
    
    return 0;
}
```

### 1.3.7 课后练习

1. **思考题**：为什么成员函数参数使用const引用比值传递更好？
2. **实践题**：将以下类改为完全const-correct的实现
3. **进阶题**：实现一个编译期计算的校验和问题

---

## 1.4 RAII 资源管理原则

### 1.4.1 RAII 概念

```
RAII = Resource Acquisition Is Initialization
     = 资源获取即初始化

核心思想：
1. 资源的获取放在构造函数中
2. 资源的释放放在析构函数中
3. 利用对象的生命周期自动管理资源
```

### 1.4.2 RAII 的优势

```cpp
// 不用RAII - 容易出错
class BadExample {
    FILE* m_file;
    
public:
    BadExample(const char* path) {
        m_file = fopen(path, "r");
        // 如果这里出错，析构函数不会调用
    }
    
    ~BadExample() {
        if (m_file) {
            fclose(m_file);  // 需要记得关闭
        }
    }
    
    BOOL Read(char* buffer, size_t size) {
        if (!m_file) return FALSE;  // 处处需要检查
        // ...
        return TRUE;
    }
};

// 使用RAII - 自动管理
class GoodExample {
    std::ifstream m_file;  // RAII：构造时打开，析构时关闭
    
public:
    GoodExample(const char* path) : m_file(path) {
        // 如果文件打开失败，异常处理更安全
        if (!m_file.is_open()) {
            throw std::runtime_error("Cannot open file");
        }
    }
    
    // 不需要显式关闭文件！析构函数自动处理
    BOOL Read(std::string& out) {
        std::getline(m_file, out);  // 简单使用
        return !m_file.fail();
    }
};
```

### 1.4.3 服务器开发中的RAII应用

```cpp
// 应用1：文件锁
#include <fstream>
#include <thread>
#include <chrono>

class FileLock {
private:
    std::fstream m_lockFile;
    std::string m_lockPath;
    
public:
    explicit FileLock(const std::string& path) : m_lockPath(path) {
        m_lockFile.open(path, std::ios::out);
        if (!m_lockFile) {
            throw std::runtime_error("Cannot create lock file");
        }
    }
    
    // 析构时自动释放锁
    ~FileLock() {
        if (m_lockFile.is_open()) {
            m_lockFile.close();
            std::remove(m_lockPath.c_str());  // 删除锁文件
        }
    }
    
    // 禁用复制
    FileLock(const FileLock&) = delete;
    FileLock& operator=(const FileLock&) = delete;
};

// 使用
void ServerMain() {
    FileLock lock("/tmp/server.lock");  // 自动管理
    
    // 服务器逻辑...
    
}  // 函数结束时自动释放锁
```

```cpp
// 应用2：数据库连接
class DBConnection {
public:
    static std::shared_ptr<DBConnection> Create(const std::string& connStr) {
        return std::shared_ptr<DBConnection>(new DBConnection(connStr));
    }
    
private:
    void* m_connection;
    
    DBConnection(const std::string& connStr) {
        // 获取连接
        m_connection = Connect(connStr);
    }
    
    // RAII：析构函数自动关闭连接
    ~DBConnection() {
        if (m_connection) {
            Disconnect(m_connection);
        }
    }
    
public:
    // 移动语义支持
    DBConnection(DBConnection&& other) noexcept {
        m_connection = other.m_connection;
        other.m_connection = nullptr;
    }
    
    DBConnection& operator=(DBConnection&& other) noexcept {
        if (this != &other) {
            if (m_connection) Disconnect(m_connection);
            m_connection = other.m_connection;
            other.m_connection = nullptr;
        }
        return *this;
    }
};

// 使用 - 自动连接管理
void QueryData() {
    auto conn = DBConnection::Create("Server=localhost;Database=game");
    conn->Execute("SELECT * FROM players");
}  // 离开作用域，自动关闭连接
```

```cpp
// 应用3：线程锁
#include <mutex>

class ScopedLock {
private:
    std::mutex& m_mutex;
    
public:
    explicit ScopedLock(std::mutex& mutex) : m_mutex(mutex) {
        m_mutex.lock();
    }
    
    ~ScopedLock() {
        m_mutex.unlock();
    }
    
    // 禁用复制和移动
    ScopedLock(const ScopedLock&) = delete;
    ScopedLock& operator=(const ScopedLock&) = delete;
};

class PlayerManager {
private:
    std::mutex m_mutex;
    std::map<UINT64, Player*> m_players;
    
public:
    void AddPlayer(Player* player) {
        ScopedLock lock(m_mutex);  // RAII：自动加锁和解锁
        m_players[player->GetID()] = player;
    }  // 析构时自动解锁
    
    Player* FindPlayer(UINT64 id) {
        ScopedLock lock(m_mutex);  // RAII
        auto it = m_players.find(id);
        if (it != m_players.end()) {
            return it->second;
        }
        return nullptr;
    }  // 离开作用域，自动解锁
};

// C++11 更好的方式：std::lock_guard
class ModernPlayerManager {
private:
    std::mutex m_mutex;
    
public:
    void AddPlayer(Player* player) {
        std::lock_guard<std::mutex> lock(m_mutex);  // 推荐用法
        // ...
    }
};

// C++17 更好的方式：std::scoped_lock
class BestPlayerManager {
private:
    std::mutex m_mutex1;
    std::mutex m_mutex2;
    
public:
    void ComplexOperation() {
        std::scoped_lock lock(m_mutex1, m_mutex2);  // 自动处理多个锁
        // ...
    }
};
```

### 1.4.4 实现自己的RAII类

```cpp
// 实现1：Timer - 作用域计时器
class ScopedTimer {
private:
    std::chrono::high_resolution_clock::time_point m_start;
    std::string m_name;
    
public:
    explicit ScopedTimer(const std::string& name)
        : m_start(std::chrono::high_resolution_clock::now()), m_name(name) {}
    
    ~ScopedTimer() {
        auto end = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(end - m_start);
        std::cout << m_name << " took " << duration.count() << "ms" << std::endl;
    }
};

#define SCOPED_TIMER(name) ScopedTimer __timer__(name)

// 使用
void HeavyFunction() {
    SCOPED_TIMER("HeavyFunction");
    // ...
}  // 自动输出执行时间

// 实现2：日志作用域
class LogScope {
private:
    std::string m_functionName;
    std::chrono::high_resolution_clock::time_point m_start;
    
public:
    explicit LogScope(const char* funcName)
        : m_functionName(funcName), m_start(std::chrono::high_resolution_clock::now()) {
        std::cout << ">>> Entering " << m_functionName << std::endl;
    }
    
    ~LogScope() {
        auto end = std::chrono::high_resolution_clock::now();
        auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(end - m_start).count();
        std::cout << "<<< Exiting " << m_functionName 
                  << " (took " << ms << "ms)" << std::endl;
    }
};

#define LOG_SCOPE() LogScope __log_scope__(__FUNCTION__)

void MyFunction() {
    LOG_SCOPE();
    // ...
}

// 实现3：缓冲区刷新
class BufferedWriter {
private:
    FILE* m_file;
    std::vector<char> m_buffer;
    size_t m_flushThreshold;
    
public:
    BufferedWriter(const char* path, size_t threshold = 4096)
        : m_file(nullptr), m_flushThreshold(threshold) {
        m_file = fopen(path, "wb");
        if (!m_file) throw std::runtime_error("Cannot open file");
    }
    
    ~BufferedWriter() {
        Flush();  // 析构时确保数据写入
        if (m_file) fclose(m_file);
    }
    
    void Write(const void* data, size_t size) {
        const char* cdata = static_cast<const char*>(data);
        m_buffer.insert(m_buffer.end(), cdata, cdata + size);
        if (m_buffer.size() >= m_flushThreshold) {
            Flush();
        }
    }
    
    void Flush() {
        if (!m_buffer.empty() && m_file) {
            fwrite(m_buffer.data(), 1, m_buffer.size(), m_file);
            m_buffer.clear();
        }
    }
};
```

### 1.4.5 智能指针作为RAII的实现

```cpp
#include <memory>

// 智能指针的删除器
class CustomDeleter {
public:
    void operator()(Player* p) {
        std::cout << "Custom deleting Player " << p->GetID() << std::endl;
        delete p;
    }
};

// unique_ptr - 独占所有权
void UniquePtrDemo() {
    // 基本用法
    auto player1 = std::make_unique<Player>(1);
    
    // 自定义删除器
    std::unique_ptr<Player, CustomDeleter> player2(new Player(2), CustomDeleter());
    
    // 数组版本
    std::unique_ptr<Player[]> players(new Player[10]);
    
    // 移动语义
    auto player3 = std::move(player1);
}

// shared_ptr - 共享所有权
void SharedPtrDemo() {
    // 基本用法
    auto player1 = std::make_shared<Player>(1);
    
    // 共享
    std::shared_ptr<Player> player2 = player1;
    
    // 自定义删除器
    auto deleter = [](Player* p) {
        std::cout << "Custom shared delete" << std::endl;
        delete p;
    };
    std::shared_ptr<Player> player3(new Player(3), deleter);
    
    // weak_ptr - 观察但不拥有
    std::weak_ptr<Player> weak = player1;
    if (auto p = weak.lock()) {
        // 使用p
    }
}
```

### 1.4.6 实践项目：连接管理

```cpp
#include <iostream>
#include <memory>
#include <vector>
#include <queue>
#include <mutex>

class Connection {
private:
    UINT32 m_connID;
    bool m_isValid;
    
public:
    Connection(UINT32 id) : m_connID(id), m_isValid(true) {
        std::cout << "Connection " << m_connID << " created" << std::endl;
    }
    
    ~Connection() {
        std::cout << "Connection " << m_connID << " destroyed" << std::endl;
    }
    
    UINT32 GetID() const { return m_connID; }
    bool IsValid() const { return m_isValid; }
    void Invalidate() { m_isValid = false; }
    
    void Send(const std::string& data) {
        std::cout << "Connection " << m_connID << " sending: " << data << std::endl;
    }
};

class ConnectionPool {
private:
    std::queue<std::shared_ptr<Connection>> m_available;
    std::vector<std::shared_ptr<Connection>> m_allConnections;
    std::mutex m_mutex;
    size_t m_maxSize;
    UINT32 m_nextID;
    
public:
    ConnectionPool(size_t maxSize = 10) 
        : m_maxSize(maxSize), m_nextID(1) {}
    
    ~ConnectionPool() {
        std::lock_guard<std::mutex> lock(m_mutex);
        m_allConnections.clear();
        m_available = {};
    }
    
    std::shared_ptr<Connection> Acquire() {
        std::lock_guard<std::mutex> lock(m_mutex);
        
        std::shared_ptr<Connection> conn;
        
        if (!m_available.empty()) {
            conn = m_available.front();
            m_available.pop();
        } else if (m_allConnections.size() < m_maxSize) {
            conn = std::make_shared<Connection>(m_nextID++);
            m_allConnections.push_back(conn);
        } else {
            std::cout << "Connection pool exhausted!" << std::endl;
            return nullptr;
        }
        
        return conn;
    }
    
    void Release(std::shared_ptr<Connection> conn) {
        if (!conn || !conn->IsValid()) return;
        
        std::lock_guard<std::mutex> lock(m_mutex);
        m_available.push(conn);
    }
};

// RAII包装器 - 自动获取和释放
class ConnectionGuard {
private:
    ConnectionPool& m_pool;
    std::shared_ptr<Connection> m_conn;
    
public:
    ConnectionGuard(ConnectionPool& pool) : m_pool(pool) {
        m_conn = m_pool.Acquire();
    }
    
    ~ConnectionGuard() {
        if (m_conn) {
            m_pool.Release(m_conn);
        }
    }
    
    Connection* operator->() { return m_conn.get(); }
    Connection* get() { return m_conn.get(); }
    explicit operator bool() const { return m_conn != nullptr; }
};

// 使用
int main() {
    ConnectionPool pool(5);
    
    // RAII方式使用连接
    {
        ConnectionGuard conn(pool);
        if (conn) {
            conn->Send("Hello");
        }
    }  // 自动释放连接
    
    std::cout << "=== End of scope ===" << std::endl;
    
    return 0;
}
```

### 1.4.7 课后练习

1. **思考题**：RAII和异常安全有什么关系？
2. **实践题**：实现一个作用域计数器（ScopedCounter）
3. **进阶题**：实现一个支持超时自动关闭的资源管理类

---

## 📚 本章总结

### 核心要点

1. **内存模型**：
   - 代码段、全局/静态区、堆、栈
   - 内存对齐影响数据结构大小
   - 服务器开发中避免频繁的 `new/delete`

2. **指针与引用**：
   - 引用用于不需要为空的参数
   - 指针用于可选参数或需要重新赋值
   - 智能指针是现代C++的主流选择

3. **const 和 constexpr**：
   - const 用于运行时常量
   - constexpr 用于编译期计算
   - const方法支持多线程安全访问

4. **RAII 原则**：
   - 资源获取放在构造函数
   - 资源释放放在析构函数
   - 利用对象生命周期自动管理资源

### 下章预告

下一章我们将学习 **C++ 面向对象设计模式**，包括：
- 单例模式的多种实现
- 工厂模式在游戏服务器中的应用
- 观察者模式实现事件系统
- 命令模式实现GM命令系统

---

## 📂 相关源码参考

- [GTSingletonObj.h](file:///workspace/Server/Src/ServerEngine/GTSingletonObj.h) - 单例基类
- [GTSingleton.cs](file:///workspace/Server/Client/Assets/Scripts/Frameworks/GTSingleton.cs) - Unity单例
- [ServiceBase.h](file:///workspace/Server/Src/ServerEngine/ServiceBase.h) - 服务基类
- [LockFreeQueue.h](file:///workspace/Server/Src/ServerEngine/LockFreeQueue.h) - 无锁队列模板

---

*祝学习愉快！如有问题，欢迎随时提问。*
