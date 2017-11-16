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

## example的Server说明

# Client
## API
## 创建一个client
## 启动client服务
## 停止client服务
## example的client说明