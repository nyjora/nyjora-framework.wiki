# Server
## API
`func NewTcpServer(opt ServerOption, d ServerDelegate) *TcpServer`  
创建一个TcpServer
参数：
opt是服务器启动配置
d是上层封装类

`func (ts *TcpServer) Run(wg *sync.WaitGroup) `  
启动服务器  
参数：  
wg为服务器运行控制waitGroup  

`func (ts *TcpServer) BroadCast(id uint32, fromType uint32, fromId uint32, toType uint32, toId uint32, data []byte)`  
广播消息  

`func (ts *TcpServer) SendProto(sid nfcommon.SessionId, id uint32, fromType uint32, fromId uint32, toType uint32, toId uint32, data []byte) `  
发送消息  

`func (ts *TcpServer) Close(wg *sync.WaitGroup)`  
关闭服务器  

`func (ts *TcpServer) StopSession(sid nfcommon.SessionId)`  
关闭某条连接  

## example的Server说明创建服务器的流程
1 创建delegate  
以`example/gbus`为例  
首先创建一个类，作为TcpServer的代理类（delegate）,  
例子中为`example/service/busserver.go`的BusServerDelegate， 继承自TcpServer  
此类需要实现OnAddSession和OnDelSession两个接口  
在文件中添加var BusServer *BusServerDelegate 此变量即为全局的delegate对象  
添加InitBusServer函数， 初始化delegate和TcpServer  

2 main  
package main中需要声明一个`*sync.WaitGroup`， 用作多服务器/客户端代理的调度队列
初始化`*sync.WaitGroup ` 
调用`InitBusServer`函数初始化服务器  
启动一个协程来运行`Run`函数，参数传入`*sync.WaitGroup`  
关闭时调用`Stop`函数，参数传入`*sync.WaitGroup`    


# Client
## API  
`func NewTcpClient(opt ClientOption, d ClientDelegate) *TcpClient`  
创建一个client  
参数：  
opt：客户端启动配置  
d：客户端上层封装  

`func (tc *TcpClient) Run(wg *sync.WaitGroup)`  
启动一个客户端（自动重连）  

`func (tc *TcpClient) SendProto(id uint32, fromType uint32, fromId uint32, toType uint32, toId uint32, data []byte)`  
发送消息  

`func (tc *TcpClient) IsValid() bool`  
客户端是否已连接  

`func (tc *TcpClient) Stop(wg *sync.WaitGroup)`  
关闭客户端  

## example的Client说明创建客户端的流程  
1 创建delegate  
以`example/gbus`为例  
首先创建一个类， 作为TcpClient的代理类（delegate），     
例子中为`example/service/dbclient.go`的DBClientDelegate，继承自TcpClient    
此类需要实现OnAddSession和OnDelSession的接口    
在文件中添加var DBClient *DBClientDelegate， 此变量为全局的delegate对象    
添加InitDBClient函数， 初始化delegate和TcpClient  

2 main  
package main中需要声明一个`*sync.WaitGroup`， 用作多服务器/客户端代理的调度队列    
初始化`*sync.WaitGroup `    
调用`InitDBClient`函数初始化客户端      
启动一个协程来运行`Run`函数，参数传入`*sync.WaitGroup`      
关闭时调用`Stop`函数，参数传入`*sync.WaitGroup`        

# TODO  
服务器的delegate类之后会自动生成