# log
main函数需要首先初始化log模块， 之后的模块均会使用到log模块  
如：`nflog.Init(os.Stdout, os.Stdout, os.Stdout, os.Stdout, "gbus")`  

# conf
log初始化完成之后，需要初始化conf， 保证之后的模块能使用配置数据
```
func InitConf() {
	if len(os.Args) < 2 {
		nflog.Fatal("Args too short %v\n", len(os.Args))
	}
	filepath := os.Args[1]
	nflog.Info("Read Json file : " + filepath)
	err := nfconf.Init(filepath)
	if err != nil {
		nflog.Fatal("conf init err : %v\n", err)
	}
}
```  
# waitgroup  
如果有多个服务器/客户端模块， 则需要声明一个*sync.WaitGroup  
用于调度个服务器/客户端的运行  
并在启动服务器/客户端， 关闭服务器/客户端时作为参数传入  

# signal  
为保证优雅关闭， 需要启动信号监听协程  
```
	c := make(chan os.Signal)
	signal.Notify(c, syscall.SIGHUP, syscall.SIGINT, syscall.SIGTERM, syscall.SIGQUIT, syscall.SIGUSR1, syscall.SIGUSR2)
	go func() {
		for s := range c {
			switch s {
			case syscall.SIGHUP, syscall.SIGINT, syscall.SIGTERM, syscall.SIGQUIT:
				nflog.Debug("Exit...")
				gbus.BusServer.Stop(wg)
				gbus.DBClient.Stop(wg)
				Exit()
			default:
				nflog.Err("unknown signal.")
			}
		}
	}()
```

# for  
main函数需要有一个死循环或者阻塞来防止主线程的退出