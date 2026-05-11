# 第5章：Socket 编程入门

> 本章将带你深入理解网络通信原理，掌握TCP/UDP编程基础

## 📋 章节概览

```
学习时长：4周
难度等级：⭐⭐⭐
前置知识：C++ 基础语法、网络协议基础
```

## 🎯 学习目标

- [ ] 深入理解 TCP/IP 协议栈
- [ ] 掌握 Socket API 的使用
- [ ] 理解 TCP 粘包与拆包问题
- [ ] 实现可靠的 UDP 通信
- [ ] 设计高效的游戏通信协议

---

## 5.1 TCP/IP 协议栈详解

### 5.1.1 协议栈层次结构

```
┌────────────────────────────────────────────────────────────┐
│                  TCP/IP 四层模型                            │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  应用层 (Application Layer)                                 │
│  ├── HTTP, FTP, SMTP, DNS                                 │
│  ├── 游戏自定义协议 (Protobuf, JSON, 自定义二进制)           │
│  └──────────────────────────────────────────────────────── │
│                                                            │
│  传输层 (Transport Layer)                                   │
│  ├── TCP (Transmission Control Protocol)                   │
│  │   ├── 面向连接                                           │
│  │   ├── 可靠传输                                           │
│  │   └── 流量控制                                           │
│  │                                                          │
│  └── UDP (User Datagram Protocol)                         │
│      ├── 无连接                                            │
│      ├── 不可靠传输                                        │
│      └── 高效快速                                          │
│  └──────────────────────────────────────────────────────── │
│                                                            │
│  网络层 (Internet Layer)                                    │
│  ├── IP (Internet Protocol)                               │
│  ├── ICMP (Internet Control Message Protocol)              │
│  └── ARP (Address Resolution Protocol)                     │
│  └──────────────────────────────────────────────────────── │
│                                                            │
│  数据链路层 (Link Layer)                                    │
│  ├── Ethernet                                             │
│  ├── Wi-Fi                                                │
│  └── PPP (Point-to-Point Protocol)                        │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### 5.1.2 TCP 三次握手与四次挥手

```
TCP 三次握手 (连接建立)
═══════════════════════════════════════════════════════════════

客户端                                    服务器
    │                                        │
    │ ────────── SYN (seq=x) ────────────────▶│  第一次：客户端发送SYN
    │                                        │
    │ ◀──────── SYN+ACK (seq=y, ack=x+1) ───│  第二次：服务器返回SYN+ACK
    │                                        │
    │ ────────── ACK (ack=y+1) ─────────────▶│  第三次：客户端发送ACK
    │                                        │
    │════════════ 连接建立完成 ═══════════════│
    │                                        │
    │◄══════════ 数据传输 ═══════════════════▶│
    │                                        │


TCP 四次挥手 (连接断开)
═══════════════════════════════════════════════════════════════

客户端                                    服务器
    │                                        │
    │ ────────── FIN (seq=u) ────────────────▶│  第一次：主动方发送FIN
    │                                        │
    │ ◀────────── ACK (ack=u+1) ─────────────│  第二次：被动方返回ACK
    │                                        │
    │◀══════════ 服务器准备关闭 ═════════════│
    │                                        │
    │ ◀───────── FIN (seq=w) ────────────────│  第三次：被动方发送FIN
    │                                        │
    │ ─────────── ACK (ack=w+1) ────────────▶│  第四次：主动方返回ACK
    │                                        │
    │════════════ 等待2MSL后完全关闭 ═════════│


MSL (Maximum Segment Lifetime) = 2分钟
TIME_WAIT 状态 = 等待 2MSL，确保对方收到最后的ACK
```

### 5.1.3 TCP 滑动窗口与流量控制

```cpp
/*
 * TCP 滑动窗口机制
 *
 * 发送方维护一个窗口，包含已经发送但未确认的数据
 * 接收方通过 ACK 确认收到的数据，并告知剩余接收窗口大小
 */

struct SlidingWindowDemo {
    // 发送方窗口
    UINT32 send_base;      // 最早未确认的字节序号
    UINT32 next_seq;       // 下一个要发送的序号
    UINT32 window_size;    // 窗口大小
    
    // 接收方窗口
    UINT32 recv_base;      // 期望收到的下一个字节
    UINT32 recv_window;    // 接收窗口大小（剩余缓冲区）
};
```

### 5.1.4 TCP 状态转换图

```
┌──────────┐
│ CLOSED   │◀─────────────────────┐
└────┬─────┘                      │
     │ listen()                   │
     ▼                            │ close()
┌──────────┐                      │
│  LISTEN  │                      │
└────┬─────┘                      │
     │ recv SYN, send SYN+ACK     │
     ▼                            │
┌──────────┐  send SYN            │
│ SYN_RCVD │◀─────────────────────┤
└────┬─────┘                      │
     │ recv ACK                   │
     │                            ▼
     ▼                      ┌──────────┐
┌──────────┐                │ CLOSE_   │──┐
│  ESTAB   │                │ WAIT     │  │
└────┬─────┘                └────┬─────┘  │
     │                           │       │
     │ recv FIN, send ACK        │       │
     ▼                           ▼       │
┌──────────┐                ┌──────────┐  │
│CLOSE_WAIT│                │ FIN_     │  │
└────┬─────┘                │ WAIT_1   │  │
     │ send FIN             └────┬─────┘  │
     ▼                           │       │
┌──────────┐                ┌────▼────┐  │
│ LAST_ACK │────────────────│FIN_WAIT_│  │
└──────────┘   recv ACK     │_2       │──┘
                             └─────────┘
                              recv FIN, send ACK
```

---

## 5.2 Socket API 全面解析

### 5.2.1 项目中的 Socket 封装

这个项目使用了跨平台的 Socket 封装：

```cpp
// ServerEngine/CommonSocket.h - 核心Socket封装

#pragma once

#ifdef WIN32
    #include <winsock2.h>
    #include <mswsock.h>
    #pragma comment(lib, "ws2_32.lib")
    typedef int socklen_t;
#else
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    #include <unistd.h>
    #include <fcntl.h>
    #include <errno.h>
    #define SOCKET int
    #define INVALID_SOCKET (-1)
    #define SOCKET_ERROR (-1)
#endif

class CommonSocket {
public:
    // 创建Socket
    static SOCKET CreateSocket(BOOL bReuse = FALSE) {
        int type = SOCK_STREAM;  // TCP
        int protocol = IPPROTO_TCP;
        
        SOCKET hSocket = socket(AF_INET, type, protocol);
        if (hSocket == INVALID_SOCKET) {
            return INVALID_SOCKET;
        }
        
        // 地址复用（服务器端常用）
        if (bReuse) {
            int opt = 1;
#ifdef WIN32
            setsockopt(hSocket, SOL_SOCKET, SO_REUSEADDR, (const char*)&opt, sizeof(opt));
#else
            setsockopt(hSocket, SOL_SOCKET, SO_REUSEADDR | SO_REUSEPORT, &opt, sizeof(opt));
#endif
        }
        
        return hSocket;
    }
    
    // UDP Socket创建
    static SOCKET CreateUDPSocket() {
        return socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);
    }
    
    // 绑定地址
    static BOOL Bind(SOCKET hSocket, UINT16 sPort, const char* szIP = NULL) {
        struct sockaddr_in addr;
        memset(&addr, 0, sizeof(addr));
        addr.sin_family = AF_INET;
        addr.sin_port = htons(sPort);
        
        if (szIP == NULL) {
            addr.sin_addr.s_addr = htonl(INADDR_ANY);  // 监听所有网卡
        } else {
            addr.sin_addr.s_addr = inet_addr(szIP);
        }
        
        return bind(hSocket, (struct sockaddr*)&addr, sizeof(addr)) == 0;
    }
    
    // 监听连接
    static BOOL Listen(SOCKET hSocket, INT32 nConnBacklog = 5) {
        return listen(hSocket, nConnBacklog) == 0;
    }
    
    // 接受连接
    static SOCKET Accept(SOCKET hSocket, struct sockaddr_in* pClientAddr = NULL) {
        socklen_t addrLen = sizeof(struct sockaddr_in);
        return accept(hSocket, (struct sockaddr*)pClientAddr, &addrLen);
    }
    
    // 连接到服务器
    static BOOL Connect(SOCKET hSocket, const char* szServerIP, UINT16 sPort) {
        struct sockaddr_in serverAddr;
        memset(&serverAddr, 0, sizeof(serverAddr));
        serverAddr.sin_family = AF_INET;
        serverAddr.sin_port = htons(sPort);
        serverAddr.sin_addr.s_addr = inet_addr(szServerIP);
        
        return connect(hSocket, (struct sockaddr*)&serverAddr, sizeof(serverAddr)) == 0;
    }
    
    // 发送数据
    static INT32 Send(SOCKET hSocket, const char* szBuf, INT32 nLen, INT32 nFlags = 0) {
        return send(hSocket, szBuf, nLen, nFlags);
    }
    
    // 接收数据
    static INT32 Recv(SOCKET hSocket, char* szBuf, INT32 nLen, INT32 nFlags = 0) {
        return recv(hSocket, szBuf, nLen, nFlags);
    }
    
    // 关闭Socket
    static BOOL CloseSocket(SOCKET hSocket) {
#ifdef WIN32
        return closesocket(hSocket) == 0;
#else
        return close(hSocket) == 0;
#endif
    }
    
    // 关闭接收
    static BOOL ShutDownRecv(SOCKET hSocket) {
        return shutdown(hSocket, SHUT_RD) == 0;
    }
    
    // 关闭发送
    static BOOL ShutDownSend(SOCKET hSocket) {
        return shutdown(hSocket, SHUT_WR) == 0;
    }
    
    // 设置非阻塞模式
    static BOOL SetNonBlocking(SOCKET hSocket, BOOL bNonBlock = TRUE) {
#ifdef WIN32
        u_long mode = bNonBlock ? 1 : 0;
        return ioctlsocket(hSocket, FIONBIO, &mode) == 0;
#else
        int flags = fcntl(hSocket, F_GETFL, 0);
        if (bNonBlock) {
            return fcntl(hSocket, F_SETFL, flags | O_NONBLOCK) >= 0;
        } else {
            return fcntl(hSocket, F_SETFL, flags & ~O_NONBLOCK) >= 0;
        }
#endif
    }
    
    // 设置发送超时
    static BOOL SetSendTimeout(SOCKET hSocket, UINT32 nTimeOutSec) {
#ifdef WIN32
        return setsockopt(hSocket, SOL_SOCKET, SO_SNDTIMEO, 
                         (const char*)&nTimeOutSec, sizeof(nTimeOutSec)) == 0;
#else
        struct timeval timeout;
        timeout.tv_sec = nTimeOutSec;
        timeout.tv_usec = 0;
        return setsockopt(hSocket, SOL_SOCKET, SO_SNDTIMEO, &timeout, sizeof(timeout)) == 0;
#endif
    }
    
    // 设置接收超时
    static BOOL SetRecvTimeout(SOCKET hSocket, UINT32 nTimeOutSec) {
#ifdef WIN32
        return setsockopt(hSocket, SOL_SOCKET, SO_RCVTIMEO,
                         (const char*)&nTimeOutSec, sizeof(nTimeOutSec)) == 0;
#else
        struct timeval timeout;
        timeout.tv_sec = nTimeOutSec;
        timeout.tv_usec = 0;
        return setsockopt(hSocket, SOL_SOCKET, SO_RCVTIMEO, &timeout, sizeof(timeout)) == 0;
#endif
    }
    
    // 字节序转换
    static UINT32 HostToNet(UINT32 nValue) {
        return htonl(nValue);
    }
    
    static UINT32 NetToHost(UINT32 nValue) {
        return ntohl(nValue);
    }
    
    static UINT16 HostToNet16(UINT16 nValue) {
        return htons(nValue);
    }
    
    static UINT16 NetToHost16(UINT16 nValue) {
        return ntohs(nValue);
    }
    
    // 获取错误码
    static INT32 GetSocketLastError() {
#ifdef WIN32
        return WSAGetLastError();
#else
        return errno;
#endif
    }
    
    // 获取错误描述
    static std::string GetLastErrorStr(INT32 errCode) {
        char buf[256];
#ifdef WIN32
        FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM, NULL, errCode,
                      MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT),
                      buf, sizeof(buf), NULL);
#else
        strerror_r(errCode, buf, sizeof(buf));
#endif
        return std::string(buf);
    }
    
    // 初始化网络库 (Windows)
    static BOOL InitNetwork() {
#ifdef WIN32
        WSADATA wsaData;
        WORD wVersion = MAKEWORD(2, 2);
        return WSAStartup(wVersion, &wsaData) == 0;
#else
        return TRUE;
#endif
    }
    
    // 清理网络库 (Windows)
    static BOOL UninitNetwork() {
#ifdef WIN32
        return WSACleanup() == 0;
#else
        return TRUE;
#endif
    }
};
```

### 5.2.2 简单 TCP 服务器示例

```cpp
// SimpleTCPServer.cpp - 简单的TCP服务器

#include <iostream>
#include <string>
#include <thread>
#include <vector>
#include "CommonSocket.h"  // 使用项目中的封装

class SimpleTCPServer {
private:
    SOCKET m_listenSocket;
    BOOL m_running;
    std::vector<std::thread> m_clientThreads;
    
public:
    SimpleTCPServer() : m_listenSocket(INVALID_SOCKET), m_running(FALSE) {}
    
    BOOL Start(UINT16 port, INT32 maxClients = 100) {
        // 创建监听Socket
        m_listenSocket = CommonSocket::CreateSocket(TRUE);
        if (m_listenSocket == INVALID_SOCKET) {
            std::cerr << "Failed to create socket" << std::endl;
            return FALSE;
        }
        
        // 绑定端口
        if (!CommonSocket::Bind(m_listenSocket, port)) {
            std::cerr << "Failed to bind port " << port << std::endl;
            CommonSocket::CloseSocket(m_listenSocket);
            return FALSE;
        }
        
        // 开始监听
        if (!CommonSocket::Listen(m_listenSocket, maxClients)) {
            std::cerr << "Failed to listen" << std::endl;
            CommonSocket::CloseSocket(m_listenSocket);
            return FALSE;
        }
        
        // 设置非阻塞
        CommonSocket::SetNonBlocking(m_listenSocket, TRUE);
        
        m_running = TRUE;
        std::cout << "Server started on port " << port << std::endl;
        
        // 接受连接的线程
        std::thread acceptThread(&SimpleTCPServer::AcceptThread, this);
        acceptThread.detach();
        
        return TRUE;
    }
    
    void Stop() {
        m_running = FALSE;
        CommonSocket::CloseSocket(m_listenSocket);
        std::cout << "Server stopped" << std::endl;
    }
    
private:
    void AcceptThread() {
        while (m_running) {
            struct sockaddr_in clientAddr;
            SOCKET clientSocket = CommonSocket::Accept(m_listenSocket, &clientAddr);
            
            if (clientSocket != INVALID_SOCKET) {
                char* clientIP = inet_ntoa(clientAddr.sin_addr);
                UINT16 clientPort = ntohs(clientAddr.sin_port);
                
                std::cout << "New connection from " << clientIP << ":" << clientPort << std::endl;
                
                // 为每个客户端创建处理线程
                std::thread clientThread(&SimpleTCPServer::HandleClient, this, clientSocket);
                clientThread.detach();
            }
            
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
        }
    }
    
    void HandleClient(SOCKET clientSocket) {
        char buffer[1024];
        
        while (m_running) {
            // 接收数据
            INT32 bytesRead = CommonSocket::Recv(clientSocket, buffer, sizeof(buffer), 0);
            
            if (bytesRead > 0) {
                std::cout << "Received: " << std::string(buffer, bytesRead) << std::endl;
                
                // 处理数据（这里简单回显）
                std::string response = "Server received: " + std::string(buffer, bytesRead);
                CommonSocket::Send(clientSocket, response.c_str(), response.length(), 0);
            } else if (bytesRead == 0) {
                // 客户端关闭连接
                std::cout << "Client closed connection" << std::endl;
                break;
            } else {
                // 错误
                INT32 error = CommonSocket::GetSocketLastError();
#ifdef WIN32
                if (error != WSAEWOULDBLOCK) {
#else
                if (error != EAGAIN && error != EWOULDBLOCK) {
#endif
                    std::cerr << "Recv error: " << error << std::endl;
                    break;
                }
            }
        }
        
        CommonSocket::CloseSocket(clientSocket);
    }
};

int main() {
    // 初始化网络库
    if (!CommonSocket::InitNetwork()) {
        std::cerr << "Failed to initialize network" << std::endl;
        return 1;
    }
    
    SimpleTCPServer server;
    server.Start(8888);
    
    std::cout << "Press Enter to stop server..." << std::endl;
    std::getchar();
    
    server.Stop();
    CommonSocket::UninitNetwork();
    
    return 0;
}
```

### 5.2.3 简单 TCP 客户端示例

```cpp
// SimpleTCPClient.cpp - 简单的TCP客户端

#include <iostream>
#include <string>
#include <thread>
#include "CommonSocket.h"

class SimpleTCPClient {
private:
    SOCKET m_socket;
    std::string m_serverIP;
    UINT16 m_serverPort;
    BOOL m_connected;
    
public:
    SimpleTCPClient(const std::string& serverIP, UINT16 serverPort)
        : m_socket(INVALID_SOCKET),
          m_serverIP(serverIP),
          m_serverPort(serverPort),
          m_connected(FALSE) {}
    
    BOOL Connect() {
        m_socket = CommonSocket::CreateSocket();
        if (m_socket == INVALID_SOCKET) {
            std::cerr << "Failed to create socket" << std::endl;
            return FALSE;
        }
        
        if (!CommonSocket::Connect(m_socket, m_serverIP.c_str(), m_serverPort)) {
            std::cerr << "Failed to connect to " << m_serverIP << ":" << m_serverPort << std::endl;
            CommonSocket::CloseSocket(m_socket);
            return FALSE;
        }
        
        // 设置非阻塞
        CommonSocket::SetNonBlocking(m_socket, TRUE);
        
        m_connected = TRUE;
        std::cout << "Connected to " << m_serverIP << ":" << m_serverPort << std::endl;
        
        return TRUE;
    }
    
    BOOL Send(const std::string& data) {
        if (!m_connected) return FALSE;
        
        INT32 bytesSent = CommonSocket::Send(m_socket, data.c_str(), data.length(), 0);
        if (bytesSent == SOCKET_ERROR) {
            INT32 error = CommonSocket::GetSocketLastError();
            std::cerr << "Send error: " << error << std::endl;
            return FALSE;
        }
        
        return TRUE;
    }
    
    BOOL Receive(std::string& outData) {
        if (!m_connected) return FALSE;
        
        char buffer[1024];
        INT32 bytesRead = CommonSocket::Recv(m_socket, buffer, sizeof(buffer), 0);
        
        if (bytesRead > 0) {
            outData.assign(buffer, bytesRead);
            return TRUE;
        } else if (bytesRead == 0) {
            std::cout << "Server closed connection" << std::endl;
            Disconnect();
            return FALSE;
        } else {
            INT32 error = CommonSocket::GetSocketLastError();
#ifdef WIN32
            if (error == WSAEWOULDBLOCK) {
#else
            if (error == EAGAIN || error == EWOULDBLOCK) {
#endif
                return FALSE;  // 没有数据，继续等待
            }
            std::cerr << "Recv error: " << error << std::endl;
            Disconnect();
            return FALSE;
        }
    }
    
    void Disconnect() {
        if (m_socket != INVALID_SOCKET) {
            CommonSocket::CloseSocket(m_socket);
            m_socket = INVALID_SOCKET;
        }
        m_connected = FALSE;
    }
    
    BOOL IsConnected() const { return m_connected; }
    
    ~SimpleTCPClient() {
        Disconnect();
    }
};

int main() {
    if (!CommonSocket::InitNetwork()) {
        std::cerr << "Failed to initialize network" << std::endl;
        return 1;
    }
    
    SimpleTCPClient client("127.0.0.1", 8888);
    
    if (client.Connect()) {
        // 发送数据
        std::string message = "Hello, Server!";
        if (client.Send(message)) {
            std::cout << "Sent: " << message << std::endl;
            
            // 接收响应
            std::string response;
            if (client.Receive(response)) {
                std::cout << "Received: " << response << std::endl;
            }
        }
        
        std::this_thread::sleep_for(std::chrono::seconds(1));
    }
    
    CommonSocket::UninitNetwork();
    
    return 0;
}
```

### 5.2.4 UDP 通信示例

```cpp
// SimpleUDPServer.cpp - 简单的UDP服务器

#include <iostream>
#include <string>
#include <cstring>
#include "CommonSocket.h"

class SimpleUDPServer {
private:
    SOCKET m_socket;
    UINT16 m_port;
    BOOL m_running;
    
public:
    SimpleUDPServer(UINT16 port) : m_socket(INVALID_SOCKET), m_port(port), m_running(FALSE) {}
    
    BOOL Start() {
        m_socket = CommonSocket::CreateUDPSocket();
        if (m_socket == INVALID_SOCKET) {
            std::cerr << "Failed to create UDP socket" << std::endl;
            return FALSE;
        }
        
        // 设置广播选项（可选）
        int broadcast = 1;
        setsockopt(m_socket, SOL_SOCKET, SO_BROADCAST, (const char*)&broadcast, sizeof(broadcast));
        
        if (!CommonSocket::Bind(m_socket, m_port)) {
            std::cerr << "Failed to bind port " << m_port << std::endl;
            CommonSocket::CloseSocket(m_socket);
            return FALSE;
        }
        
        CommonSocket::SetNonBlocking(m_socket, TRUE);
        
        m_running = TRUE;
        std::cout << "UDP Server started on port " << m_port << std::endl;
        
        return TRUE;
    }
    
    void Stop() {
        m_running = FALSE;
        CommonSocket::CloseSocket(m_socket);
    }
    
    void Run() {
        char buffer[1024];
        struct sockaddr_in clientAddr;
        
        while (m_running) {
            socklen_t addrLen = sizeof(clientAddr);
            INT32 bytesRead = recvfrom(m_socket, buffer, sizeof(buffer), 0,
                                       (struct sockaddr*)&clientAddr, &addrLen);
            
            if (bytesRead > 0) {
                char* clientIP = inet_ntoa(clientAddr.sin_addr);
                UINT16 clientPort = ntohs(clientAddr.sin_port);
                
                std::cout << "Received from " << clientIP << ":" << clientPort
                         << " - " << std::string(buffer, bytesRead) << std::endl;
                
                // 回复客户端
                std::string response = "UDP Server received: " + std::string(buffer, bytesRead);
                sendto(m_socket, response.c_str(), response.length(), 0,
                      (struct sockaddr*)&clientAddr, sizeof(clientAddr));
            }
            
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
        }
    }
    
    ~SimpleUDPServer() {
        Stop();
    }
};

int main() {
    if (!CommonSocket::InitNetwork()) {
        return 1;
    }
    
    SimpleUDPServer server(8889);
    if (server.Start()) {
        std::cout << "Press Enter to stop..." << std::endl;
        std::getchar();
        server.Stop();
    }
    
    CommonSocket::UninitNetwork();
    
    return 0;
}
```

---

## 5.3 TCP 粘包与拆包问题

### 5.3.1 问题产生原因

```
粘包与拆包问题
═══════════════════════════════════════════════════════════════════════

原因1：发送端数据粘连
┌─────────────────────────────────────────────────────────────────────┐
│  应用层发送    │ Message1 │ Message2 │ Message3 │                   │
│                ├──────────┴──────────┴──────────┤                   │
│  TCP层发送     │        Message1Message2Message3      │           │
│                ├─────────────────────────────────────────┤           │
│  网络传输       │        Message1Message2Message3        │           │
└─────────────────────────────────────────────────────────────────────┘

原因2：接收端缓冲区限制
┌─────────────────────────────────────────────────────────────────────┐
│  发送端发送     │        LongMessage1        │                     │
│                ├────────────────────────────┤                     │
│  接收缓冲区     │      LongM │ ← 缓冲区剩余空间不足                   │
│                ├────────────┼────────────────┤                    │
│  接收端读取     │   LongMessage1   │ LongM │                        │
│                │        第一包      │  第二包│                       │
└─────────────────────────────────────────────────────────────────────┘

原因3：Nagle算法（TCP_NODELAY选项可以关闭）
┌─────────────────────────────────────────────────────────────────────┐
│  发送端：每次发送一个字节                                            │
│  ┌──┐┌──┐┌──┐┌──┐┌──┐                                             │
│  │ 1││ 2││ 3││ 4││ 5│  → 合并 →  │12345│                          │
└─────────────────────────────────────────────────────────────────────┘
```

### 5.3.2 解决方案：自定义应用层协议

**方案1：固定长度**

```cpp
// 协议设计1：固定长度消息
// 适用场景：消息长度固定的场景

constexpr size_t FIXED_MSG_SIZE = 256;

struct FixedLengthPacket {
    char data[FIXED_MSG_SIZE];
};

// 问题：空间浪费，消息长度不固定时无法使用
```

**方案2：固定头部 + 数据长度**

```cpp
// 协议设计2：TLV (Tag-Length-Value) 格式
// 最常用的游戏协议设计

#pragma pack(push, 1)

// 数据包头
struct PacketHeader {
    UINT32 dwSize;       // 整个包的大小（包含头部）
    UINT32 dwMsgID;      // 消息ID
    UINT32 dwPacketNo;   // 包序号（用于校验和断线重连）
    UINT32 CheckCode;    // 校验码
};

// 登录请求消息
struct LoginRequest {
    PacketHeader header;  // 4 + 4 + 4 + 4 = 16字节
    char username[32];   // 用户名
    char password[32];   // 密码
};

#pragma pack(pop)

// 使用示例
void SendLoginRequest(SOCKET sock, const std::string& username, const std::string& password) {
    LoginRequest req;
    memset(&req, 0, sizeof(req));
    
    // 填充头部
    req.header.dwSize = sizeof(LoginRequest);
    req.header.dwMsgID = 1001;  // 登录消息ID
    req.header.dwPacketNo = 1;
    req.header.CheckCode = 0x12345678;  // 简单校验
    
    // 填充数据
    strncpy(req.username, username.c_str(), sizeof(req.username) - 1);
    strncpy(req.password, password.c_str(), sizeof(req.password) - 1);
    
    // 发送
    CommonSocket::Send(sock, (const char*)&req, sizeof(req), 0);
}
```

**方案3：分隔符协议**

```cpp
// 协议设计3：分隔符协议
// 适用场景：文本协议如 HTTP、Redis协议

class DelimiterProtocol {
private:
    static const char DELIMITER = '\n';
    std::string m_buffer;
    
public:
    void ProcessReceivedData(const char* data, size_t len) {
        m_buffer.append(data, len);
        
        // 查找分隔符
        size_t pos;
        while ((pos = m_buffer.find(DELIMITER)) != std::string::npos) {
            std::string message = m_buffer.substr(0, pos);
            m_buffer.erase(0, pos + 1);
            
            HandleMessage(message);
        }
    }
    
    void HandleMessage(const std::string& message) {
        std::cout << "Received: " << message << std::endl;
    }
};
```

### 5.3.3 项目中的协议实现

```cpp
// ServerEngine/PacketHeader.h - 项目中的数据包头定义

#pragma once

#include "ServerDefine.h"

constexpr UINT32 CODE_VALUE = 0x12345678;

struct PacketHeader {
    UINT32 dwSize;       // 包长度
    UINT32 dwMsgID;      // 消息ID
    UINT32 dwPacketNo;   // 包序号
    UINT32 CheckCode;    // 校验码
    
    // 构造函数
    PacketHeader() : dwSize(0), dwMsgID(0), dwPacketNo(0), CheckCode(CODE_VALUE) {}
    
    // 序列化到缓冲区
    void Serialize(char* buffer) const {
        memcpy(buffer, this, sizeof(PacketHeader));
    }
    
    // 从缓冲区反序列化
    void Deserialize(const char* buffer) {
        memcpy(this, buffer, sizeof(PacketHeader));
    }
};

// ServerEngine/Connection.cpp - 粘包处理逻辑

BOOL CConnection::ExtractBuffer() {
    if (m_dwDataLen == 0) {
        return TRUE;  // 没有数据
    }
    
    while (TRUE) {
        // 情况1：正在接收一个不完整的包
        if (m_pCurRecvBuffer != NULL) {
            // 检查已接收数据 + 剩余数据是否足够
            if ((m_pCurRecvBuffer->GetTotalLenth() + m_dwDataLen) < m_pCurBufferSize) {
                // 数据还不够，继续接收
                memcpy(m_pCurRecvBuffer->GetBuffer() + m_pCurRecvBuffer->GetTotalLenth(), 
                       m_pBufPos, m_dwDataLen);
                m_pCurRecvBuffer->SetTotalLenth(m_pCurRecvBuffer->GetTotalLenth() + m_dwDataLen);
                m_dwDataLen = 0;
                break;
            } else {
                // 数据够了，复制剩余部分
                size_t copyLen = m_pCurBufferSize - m_pCurRecvBuffer->GetTotalLenth();
                memcpy(m_pCurRecvBuffer->GetBuffer() + m_pCurRecvBuffer->GetTotalLenth(),
                       m_pBufPos, copyLen);
                m_dwDataLen -= copyLen;
                m_pBufPos += copyLen;
                m_pCurRecvBuffer->SetTotalLenth(m_pCurBufferSize);
                
                // 分发完整包
                m_pDataHandler->OnDataHandle(m_pCurRecvBuffer, GetConnectionID());
                m_pCurRecvBuffer = NULL;
            }
        }
        
        // 情况2：接收缓冲区数据不足一个头部
        if (m_dwDataLen < sizeof(PacketHeader)) {
            break;
        }
        
        // 读取包头
        PacketHeader* pHeader = (PacketHeader*)m_pBufPos;
        
        // 验证包头合法性
        if (!CheckHeader(m_pBufPos)) {
            return FALSE;  // 非法包，关闭连接
        }
        
        UINT32 dwPacketSize = pHeader->dwSize;
        
        // 情况3：数据不完整，等待更多数据
        if (dwPacketSize > m_dwDataLen && dwPacketSize < RECV_BUF_SIZE) {
            // 分配新缓冲区保存不完整的数据
            IDataBuffer* pDataBuffer = CBufferAllocator::GetInstancePtr()->AllocDataBuff(dwPacketSize);
            memcpy(pDataBuffer->GetBuffer(), m_pBufPos, m_dwDataLen);
            pDataBuffer->SetTotalLenth(m_dwDataLen);
            m_pCurRecvBuffer = pDataBuffer;
            m_pCurBufferSize = dwPacketSize;
            m_dwDataLen = 0;
            m_pBufPos = m_pRecvBuf;
            break;
        }
        
        // 情况4：数据完整，直接处理
        if (dwPacketSize <= m_dwDataLen) {
            IDataBuffer* pDataBuffer = CBufferAllocator::GetInstancePtr()->AllocDataBuff(dwPacketSize);
            memcpy(pDataBuffer->GetBuffer(), m_pBufPos, dwPacketSize);
            m_dwDataLen -= dwPacketSize;
            m_pBufPos += dwPacketSize;
            pDataBuffer->SetTotalLenth(dwPacketSize);
            
            // 分发完整包
            m_pDataHandler->OnDataHandle(pDataBuffer, GetConnectionID());
        }
    }
    
    // 整理缓冲区，将剩余数据移到开头
    if (m_dwDataLen > 0) {
        memmove(m_pRecvBuf, m_pBufPos, m_dwDataLen);
    }
    m_pBufPos = m_pRecvBuf;
    
    return TRUE;
}
```

### 5.3.4 包头校验实现

```cpp
// ServerEngine/Connection.cpp - 包头校验

BOOL CConnection::CheckHeader(CHAR* m_pPacket) {
    /*
     * 校验规则：
     * 1. 校验码是否正确
     * 2. 包长度是否合理（不超过1MB，不小于等于0）
     * 3. 消息ID是否有效
     * 4. 包序号是否连续（防止重放攻击）
     */
    
    PacketHeader* pHeader = (PacketHeader*)m_pBufPos;
    
    // 1. 校验码检查
    if (pHeader->CheckCode != CODE_VALUE) {
        CLog::GetInstancePtr()->LogError("校验码错误!");
        return FALSE;
    }
    
    // 2. 包长度检查
    if (pHeader->dwSize > 1024 * 1024) {  // 最大1MB
        CLog::GetInstancePtr()->LogError("包长度过大: %d", pHeader->dwSize);
        return FALSE;
    }
    
    if (pHeader->dwSize <= 0) {
        CLog::GetInstancePtr()->LogError("包长度无效: %d", pHeader->dwSize);
        return FALSE;
    }
    
    // 3. 消息ID检查
    if (pHeader->dwMsgID > 399999 || pHeader->dwMsgID == 0) {
        CLog::GetInstancePtr()->LogError("消息ID无效: %d", pHeader->dwMsgID);
        return FALSE;
    }
    
    // 4. 包序号检查（简单的防重放）
    UINT32 dwPktChkNo = pHeader->dwPacketNo - (pHeader->dwMsgID ^ pHeader->dwSize);
    
    if (dwPktChkNo <= 0) {
        CLog::GetInstancePtr()->LogError("包序号无效");
        return FALSE;
    }
    
    // 检查序号是否连续
    if (m_nCheckNo == 0) {
        // 第一个包，记录序号
        m_nCheckNo = dwPktChkNo + 1;
        return TRUE;
    }
    
    if (m_nCheckNo == dwPktChkNo) {
        m_nCheckNo += 1;
        return TRUE;
    }
    
    return FALSE;
}
```

---

## 5.4 UDP 高效传输

### 5.4.1 UDP vs TCP 选择

```
┌────────────────────────────────────────────────────────────────────────┐
│                         TCP vs UDP 选择指南                            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  选择 TCP 的场景：                      选择 UDP 的场景：               │
│  ─────────────────                      ──────────────                  │
│  ✓ 可靠性要求高                        ✓ 实时性要求高                   │
│  ✓ 数据完整性重要                      ✓ 可以容忍少量丢包               │
│  ✓ 消息量不大                          ✓ 高速数据传输                   │
│  ✓ 消息有序性重要                      ✓ 广播/多播                      │
│  ✓ 建立可靠连接                        ✓ 简单请求-响应                  │
│                                                                        │
│  游戏中的典型应用：                    游戏中的典型应用：               │
│  ───────────────────                   ───────────────────            │
│  • 登录认证                            • 位置同步（高频）               │
│  • 背包操作                            • 移动同步                      │
│  • 交易系统                            • 语音聊天                      │
│  • 邮件系统                            • 技能释放                      │
│  • 聊天消息                            • 弹幕系统                      │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

### 5.4.2 UDP 可靠传输实现

```cpp
// UDPReliableConnection.h - UDP可靠传输封装

#pragma once

#include "CommonSocket.h"
#include <map>
#include <list>

// 数据包
struct UDPPacket {
    UINT32 seq;           // 序号
    UINT32 ack;           // 确认序号
    UINT32 timestamp;    // 发送时间
    char data[1024];      // 数据
    size_t dataLen;       // 数据长度
    BOOL acked;           // 是否已确认
};

// ACK信息
struct ACKInfo {
    UINT32 ack;           // 确认序号
    UINT32 rtt;           // 往返时间
    BOOL received;        // 是否收到
};

class UDPReliableConnection {
private:
    SOCKET m_socket;
    struct sockaddr_in m_serverAddr;
    
    UINT32 m_localSeq;    // 本地序号
    UINT32 m_remoteSeq;    // 远端序号
    UINT32 m_lastAck;      // 最后确认的序号
    
    std::map<UINT32, UDPPacket*> m_unackedPackets;  // 未确认的包
    std::list<UDPPacket*> m_pendingPackets;         // 待发送的包
    
    INT32 m_retryTimeout;  // 重试超时(ms)
    INT32 m_maxRetries;    // 最大重试次数
    
public:
    UDPReliableConnection();
    ~UDPReliableConnection();
    
    BOOL Connect(const std::string& serverIP, UINT16 serverPort);
    void Disconnect();
    
    BOOL Send(const void* data, size_t len);
    BOOL Receive(void* buffer, size_t* len);
    
    void Update();  // 处理超时重传和ACK
    
private:
    UINT32 GenerateSeq();
    BOOL SendPacket(UDPPacket* packet);
    BOOL ResendPackets();
    BOOL ProcessACK(UINT32 ack);
};

UDPReliableConnection::UDPReliableConnection()
    : m_socket(INVALID_SOCKET), 
      m_localSeq(0),
      m_remoteSeq(0),
      m_lastAck(0),
      m_retryTimeout(500),
      m_maxRetries(5) {
}

BOOL UDPReliableConnection::Connect(const std::string& serverIP, UINT16 serverPort) {
    m_socket = CommonSocket::CreateUDPSocket();
    if (m_socket == INVALID_SOCKET) {
        return FALSE;
    }
    
    memset(&m_serverAddr, 0, sizeof(m_serverAddr));
    m_serverAddr.sin_family = AF_INET;
    m_serverAddr.sin_port = htons(serverPort);
    m_serverAddr.sin_addr.s_addr = inet_addr(serverIP.c_str());
    
    return TRUE;
}

UINT32 UDPReliableConnection::GenerateSeq() {
    return ++m_localSeq;
}

BOOL UDPReliableConnection::SendPacket(UDPPacket* packet) {
    return sendto(m_socket, (const char*)packet, 
                  sizeof(UDPPacket) - sizeof(packet->data) + packet->dataLen,
                  0, (struct sockaddr*)&m_serverAddr, sizeof(m_serverAddr)) > 0;
}

BOOL UDPReliableConnection::Send(const void* data, size_t len) {
    // 分片发送
    size_t offset = 0;
    while (offset < len) {
        UDPPacket* packet = new UDPPacket();
        memset(packet, 0, sizeof(UDPPacket));
        
        packet->seq = GenerateSeq();
        packet->timestamp = GetTickCount();
        packet->dataLen = std::min(len - offset, sizeof(packet->data));
        memcpy(packet->data, (const char*)data + offset, packet->dataLen);
        packet->acked = FALSE;
        
        m_unackedPackets[packet->seq] = packet;
        
        if (!SendPacket(packet)) {
            delete packet;
            return FALSE;
        }
        
        offset += packet->dataLen;
    }
    
    return TRUE;
}

BOOL UDPReliableConnection::ProcessACK(UINT32 ack) {
    auto it = m_unackedPackets.begin();
    while (it != m_unackedPackets.end()) {
        if (it->first <= ack) {
            delete it->second;
            it = m_unackedPackets.erase(it);
        } else {
            ++it;
        }
    }
    m_lastAck = ack;
    return TRUE;
}

void UDPReliableConnection::Update() {
    UINT64 currentTime = GetTickCount();
    
    // 重发超时包
    for (auto& pair : m_unackedPackets) {
        UDPPacket* packet = pair.second;
        if (!packet->acked && 
            (currentTime - packet->timestamp) > (UINT64)m_retryTimeout) {
            
            // 超过最大重试次数，放弃
            if (packet->timestamp == 0) {
                // 已经重试过
            } else {
                // 重发
                SendPacket(packet);
                packet->timestamp = currentTime;
            }
        }
    }
}
```

---

## 5.5 实践项目：实现聊天服务器

### 5.5.1 项目需求

```
功能需求：
1. 支持多客户端连接
2. 客户端之间可以互相聊天
3. 支持公聊和私聊
4. 心跳检测客户端在线状态
5. 支持广播消息

技术要求：
1. TCP连接
2. 自定义应用层协议
3. 简单的消息路由
```

### 5.5.2 协议设计

```cpp
// Protocol.h - 聊天协议定义

#pragma pack(push, 1)

enum ChatMsgID {
    MSG_CHAT_LOGIN = 1,           // 登录
    MSG_CHAT_LOGOUT = 2,         // 登出
    MSG_CHAT_PUBLIC = 3,          // 公聊
    MSG_CHAT_PRIVATE = 4,        // 私聊
    MSG_CHAT_LIST = 5,            // 获取在线用户列表
    MSG_CHAT_LOGIN_ACK = 101,    // 登录响应
    MSG_CHAT_ERROR = 102,         // 错误消息
};

// 协议头
struct ChatHeader {
    UINT32 size;      // 整个包大小
    UINT32 msgID;     // 消息ID
    UINT32 seq;       // 序号
    UINT32 code;      // 校验码
};

// 登录请求
struct LoginRequest {
    ChatHeader header;
    char username[32];
};

// 登录响应
struct LoginResponse {
    ChatHeader header;
    UINT32 result;     // 0:成功, 其他:错误码
    UINT32 userID;     // 服务器分配的用户ID
    char message[128];
};

// 公聊消息
struct PublicChatMessage {
    ChatHeader header;
    char username[32];
    char content[256];
};

// 私聊消息
struct PrivateChatMessage {
    ChatHeader header;
    char fromUsername[32];
    char toUsername[32];
    char content[256];
};

#pragma pack(pop)
```

### 5.5.3 完整实现

```cpp
// ChatServer.cpp - 聊天服务器完整实现

#include <iostream>
#include <map>
#include <set>
#include <queue>
#include <thread>
#include <mutex>
#include <chrono>
#include <cstring>
#include "CommonSocket.h"

// ============== 协议定义 ==============
#pragma pack(push, 1)

enum ChatMsgID {
    MSG_LOGIN = 1,
    MSG_LOGOUT = 2,
    MSG_PUBLIC_CHAT = 3,
    MSG_PRIVATE_CHAT = 4,
    MSG_LIST_USERS = 5,
    MSG_LOGIN_ACK = 101,
    MSG_ERROR = 102,
    MSG_USER_JOINED = 103,
    MSG_USER_LEFT = 104,
    MSG_CHAT_BROADCAST = 105,
    MSG_PRIVATE_BROADCAST = 106,
};

constexpr UINT32 CHAT_CODE = 0x12345678;

struct ChatHeader {
    UINT32 size;
    UINT32 msgID;
    UINT32 seq;
    UINT32 code;
    
    ChatHeader(UINT32 msg = 0) : size(sizeof(ChatHeader)), msgID(msg), seq(0), code(CHAT_CODE) {}
};

struct LoginReq {
    ChatHeader header;
    char username[32];
};

struct LoginAck {
    ChatHeader header;
    UINT32 result;
    UINT32 userID;
    
    LoginAck(UINT32 res, UINT32 uid) : result(res), userID(uid) {
        header.size = sizeof(LoginAck);
        header.msgID = MSG_LOGIN_ACK;
        header.seq = 0;
        header.code = CHAT_CODE;
    }
};

struct PublicChat {
    ChatHeader header;
    char username[32];
    char message[256];
    
    PublicChat(const std::string& name, const std::string& msg) {
        header.size = sizeof(PublicChat);
        header.msgID = MSG_CHAT_BROADCAST;
        strncpy(username, name.c_str(), sizeof(username) - 1);
        strncpy(message, msg.c_str(), sizeof(message) - 1);
    }
};

struct PrivateChat {
    ChatHeader header;
    char from[32];
    char to[32];
    char message[256];
    
    PrivateChat(const std::string& f, const std::string& t, const std::string& msg) {
        header.size = sizeof(PrivateChat);
        header.msgID = MSG_PRIVATE_BROADCAST;
        strncpy(from, f.c_str(), sizeof(from) - 1);
        strncpy(to, t.c_str(), sizeof(to) - 1);
        strncpy(message, msg.c_str(), sizeof(message) - 1);
    }
};

#pragma pack(pop)

// ============== 客户端连接 ==============
struct ClientConnection {
    SOCKET socket;
    UINT32 userID;
    std::string username;
    char recvBuffer[8192];
    size_t recvLen;
    UINT64 lastHeartbeat;
    BOOL authenticated;
    
    ClientConnection(SOCKET s) : socket(s), userID(0), recvLen(0), 
                                   lastHeartbeat(0), authenticated(FALSE) {
        memset(recvBuffer, 0, sizeof(recvBuffer));
    }
};

// ============== 聊天服务器 ==============
class ChatServer {
private:
    SOCKET m_listenSocket;
    BOOL m_running;
    UINT32 m_nextUserID;
    
    std::map<UINT32, ClientConnection*> m_users;        // userID -> Connection
    std::map<std::string, UINT32> m_usernameToID;     // username -> userID
    std::map<SOCKET, ClientConnection*> m_socketToUser; // socket -> Connection
    
    std::mutex m_mutex;
    std::vector<std::thread> m_workerThreads;
    
public:
    ChatServer() : m_listenSocket(INVALID_SOCKET), m_running(FALSE), m_nextUserID(1) {}
    
    BOOL Start(UINT16 port) {
        m_listenSocket = CommonSocket::CreateSocket(TRUE);
        if (m_listenSocket == INVALID_SOCKET) {
            std::cerr << "Failed to create socket" << std::endl;
            return FALSE;
        }
        
        if (!CommonSocket::Bind(m_listenSocket, port)) {
            std::cerr << "Failed to bind port" << std::endl;
            return FALSE;
        }
        
        if (!CommonSocket::Listen(m_listenSocket, 100)) {
            std::cerr << "Failed to listen" << std::endl;
            return FALSE;
        }
        
        CommonSocket::SetNonBlocking(m_listenSocket, TRUE);
        
        m_running = TRUE;
        std::cout << "Chat server started on port " << port << std::endl;
        
        // 启动工作线程
        for (int i = 0; i < 4; i++) {
            m_workerThreads.emplace_back(&ChatServer::WorkerThread, this);
        }
        
        // 启动心跳线程
        std::thread heartbeatThread(&ChatServer::HeartbeatThread, this);
        heartbeatThread.detach();
        
        return TRUE;
    }
    
    void Stop() {
        m_running = FALSE;
        
        // 关闭所有连接
        {
            std::lock_guard<std::mutex> lock(m_mutex);
            for (auto& pair : m_users) {
                CommonSocket::CloseSocket(pair.second->socket);
                delete pair.second;
            }
            m_users.clear();
            m_usernameToID.clear();
            m_socketToUser.clear();
        }
        
        CommonSocket::CloseSocket(m_listenSocket);
        std::cout << "Chat server stopped" << std::endl;
    }
    
    void Run() {
        while (m_running) {
            struct sockaddr_in clientAddr;
            SOCKET clientSocket = CommonSocket::Accept(m_listenSocket, &clientAddr);
            
            if (clientSocket != INVALID_SOCKET) {
                std::lock_guard<std::mutex> lock(m_mutex);
                ClientConnection* client = new ClientConnection(clientSocket);
                m_socketToUser[clientSocket] = client;
                
                char* ip = inet_ntoa(clientAddr.sin_addr);
                UINT16 port = ntohs(clientAddr.sin_port);
                std::cout << "New connection from " << ip << ":" << port << std::endl;
            }
            
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
        }
    }
    
private:
    void WorkerThread() {
        while (m_running) {
            std::vector<ClientConnection*> clientsToProcess;
            
            // 收集需要处理的客户端
            {
                std::lock_guard<std::mutex> lock(m_mutex);
                for (auto& pair : m_socketToUser) {
                    clientsToProcess.push_back(pair.second);
                }
            }
            
            for (ClientConnection* client : clientsToProcess) {
                ProcessClient(client);
            }
            
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
        }
    }
    
    void ProcessClient(ClientConnection* client) {
        char buffer[4096];
        INT32 bytesRead = CommonSocket::Recv(client->socket, buffer, sizeof(buffer), 0);
        
        if (bytesRead > 0) {
            // 保存到缓冲区
            if (client->recvLen + bytesRead < sizeof(client->recvBuffer)) {
                memcpy(client->recvBuffer + client->recvLen, buffer, bytesRead);
                client->recvLen += bytesRead;
                client->lastHeartbeat = GetTickCount();
                
                // 处理粘包
                ProcessPackets(client);
            }
        } else if (bytesRead == 0) {
            // 客户端关闭
            HandleDisconnect(client);
        }
    }
    
    void ProcessPackets(ClientConnection* client) {
        while (client->recvLen >= sizeof(ChatHeader)) {
            ChatHeader* header = (ChatHeader*)client->recvBuffer;
            
            // 验证包头
            if (header->code != CHAT_CODE || header->size > 8192) {
                // 跳过这个字节尝试同步
                memmove(client->recvBuffer, client->recvBuffer + 1, --client->recvLen);
                continue;
            }
            
            // 检查是否收齐
            if (client->recvLen < header->size) {
                break;
            }
            
            // 处理消息
            HandleMessage(client, client->recvBuffer, header->size);
            
            // 移除已处理的数据
            client->recvLen -= header->size;
            memmove(client->recvBuffer, client->recvBuffer + header->size, client->recvLen);
        }
    }
    
    void HandleMessage(ClientConnection* client, const char* data, size_t len) {
        ChatHeader* header = (ChatHeader*)data;
        
        switch (header->msgID) {
            case MSG_LOGIN:
                HandleLogin(client, data);
                break;
            case MSG_LOGOUT:
                HandleLogout(client);
                break;
            case MSG_PUBLIC_CHAT:
                HandlePublicChat(client, data);
                break;
            case MSG_PRIVATE_CHAT:
                HandlePrivateChat(client, data);
                break;
            case MSG_LIST_USERS:
                HandleListUsers(client);
                break;
        }
    }
    
    void HandleLogin(ClientConnection* client, const char* data) {
        const LoginReq* req = (const LoginReq*)data;
        std::string username = req->username;
        
        std::lock_guard<std::mutex> lock(m_mutex);
        
        // 检查用户名是否已存在
        if (m_usernameToID.find(username) != m_usernameToID.end()) {
            LoginAck ack(1, 0);  // 用户名已存在
            strncpy(ack.message, "Username already exists", sizeof(ack.message) - 1);
            CommonSocket::Send(client->socket, (const char*)&ack, sizeof(ack), 0);
            return;
        }
        
        // 创建用户
        UINT32 userID = m_nextUserID++;
        client->userID = userID;
        client->username = username;
        client->authenticated = TRUE;
        
        m_users[userID] = client;
        m_usernameToID[username] = userID;
        
        // 发送成功响应
        LoginAck ack(0, userID);
        strncpy(ack.message, "Login successful", sizeof(ack.message) - 1);
        CommonSocket::Send(client->socket, (const char*)&ack, sizeof(ack), 0);
        
        // 广播用户加入
        BroadcastUserJoin(username);
        
        std::cout << "User logged in: " << username << " (ID: " << userID << ")" << std::endl;
    }
    
    void HandleLogout(ClientConnection* client) {
        HandleDisconnect(client);
    }
    
    void HandleDisconnect(ClientConnection* client) {
        std::lock_guard<std::mutex> lock(m_mutex);
        
        if (client->authenticated) {
            std::cout << "User disconnected: " << client->username << std::endl;
            BroadcastUserLeft(client->username);
            
            m_users.erase(client->userID);
            m_usernameToID.erase(client->username);
        }
        
        m_socketToUser.erase(client->socket);
        CommonSocket::CloseSocket(client->socket);
        delete client;
    }
    
    void HandlePublicChat(ClientConnection* client, const char* data) {
        if (!client->authenticated) return;
        
        struct TempMsg {
            ChatHeader header;
            char message[256];
        };
        
        const TempMsg* msg = (const TempMsg*)data;
        
        // 广播消息
        PublicChat broadcast(client->username, msg->message);
        
        std::lock_guard<std::mutex> lock(m_mutex);
        for (auto& pair : m_users) {
            CommonSocket::Send(pair.second->socket, (const char*)&broadcast, sizeof(broadcast), 0);
        }
    }
    
    void HandlePrivateChat(ClientConnection* client, const char* data) {
        if (!client->authenticated) return;
        
        const PrivateChat* msg = (const PrivateChat*)data;
        
        std::lock_guard<std::mutex> lock(m_mutex);
        
        auto it = m_usernameToID.find(msg->to);
        if (it != m_usernameToID.end()) {
            ClientConnection* target = m_users[it->second];
            CommonSocket::Send(target->socket, data, sizeof(PrivateChat), 0);
        }
    }
    
    void HandleListUsers(ClientConnection* client) {
        std::lock_guard<std::mutex> lock(m_mutex);
        
        std::string userList;
        for (auto& pair : m_users) {
            userList += pair.second->username + "\n";
        }
        
        // 发送用户列表
        // 简化实现，实际应该定义专门的协议
    }
    
    void BroadcastUserJoin(const std::string& username) {
        char buffer[256];
        ChatHeader* header = (ChatHeader*)buffer;
        header->size = 256;
        header->msgID = MSG_USER_JOINED;
        strncpy(buffer + sizeof(ChatHeader), username.c_str(), 200);
        
        for (auto& pair : m_users) {
            CommonSocket::Send(pair.second->socket, buffer, 256, 0);
        }
    }
    
    void BroadcastUserLeft(const std::string& username) {
        char buffer[256];
        ChatHeader* header = (ChatHeader*)buffer;
        header->size = 256;
        header->msgID = MSG_USER_LEFT;
        strncpy(buffer + sizeof(ChatHeader), username.c_str(), 200);
        
        for (auto& pair : m_users) {
            CommonSocket::Send(pair.second->socket, buffer, 256, 0);
        }
    }
    
    void HeartbeatThread() {
        while (m_running) {
            std::this_thread::sleep_for(std::chrono::seconds(30));
            
            std::lock_guard<std::mutex> lock(m_mutex);
            UINT64 now = GetTickCount();
            
            for (auto it = m_users.begin(); it != m_users.end(); ) {
                ClientConnection* client = it->second;
                
                // 60秒没心跳认为离线
                if (now - client->lastHeartbeat > 60000) {
                    std::cout << "User timeout: " << client->username << std::endl;
                    BroadcastUserLeft(client->username);
                    
                    CommonSocket::CloseSocket(client->socket);
                    m_socketToUser.erase(client->socket);
                    m_usernameToID.erase(client->username);
                    delete client;
                    
                    it = m_users.erase(it);
                } else {
                    ++it;
                }
            }
        }
    }
};

// ============== 主函数 ==============
int main() {
    if (!CommonSocket::InitNetwork()) {
        std::cerr << "Failed to init network" << std::endl;
        return 1;
    }
    
    ChatServer server;
    if (!server.Start(8888)) {
        CommonSocket::UninitNetwork();
        return 1;
    }
    
    std::cout << "Press Enter to stop..." << std::endl;
    std::getchar();
    
    server.Stop();
    CommonSocket::UninitNetwork();
    
    return 0;
}
```

---

## 📚 本章总结

### 核心要点

1. **TCP/IP 协议**：
   - 理解三次握手建立连接，四次挥手断开连接
   - 滑动窗口实现流量控制
   - TCP状态转换图

2. **Socket API**：
   - `socket()` 创建套接字
   - `bind()` 绑定地址
   - `listen()` 监听连接
   - `accept()` 接受连接
   - `connect()` 发起连接
   - `send()/recv()` 发送接收数据

3. **粘包处理**：
   - 固定长度协议
   - 变长协议（TLV格式）
   - 分隔符协议

4. **包头设计**：
   - 包含长度、ID、序号、校验码
   - 完整的校验机制
   - 序号用于防重放

### 下章预告

下一章我们将学习 **高效I/O模型**：
- select/poll 模型
- epoll 模型（Linux）
- IOCP 模型（Windows）
- libuv/Asio 框架对比

---

## 📂 相关源码参考

- [CommonSocket.h](file:///workspace/Server/Src/ServerEngine/CommonSocket.h) - Socket封装
- [Connection.h](file:///workspace/Server/Src/ServerEngine/Connection.h) - 连接类
- [Connection.cpp](file:///workspace/Server/Src/ServerEngine/Connection.cpp) - 连接实现
- [PacketHeader.h](file:///workspace/Server/Src/Message/PacketHeader.h) - 协议头

---

*祝学习愉快！如有问题，欢迎随时提问。*
