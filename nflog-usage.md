# API  
`func Init(infoHandle io.Writer, errHandle io.Writer, debugHandle io.Writer, fatalHandle io.Writer, name string)`  
初始化  
参数：
xxxHandle 各级log的输出目的  
name： 模块名  

`func Info(format string, v ...interface{})`  
Info日志输出  

`func Err(format string, v ...interface{}) `  
Err日志输出  

`func Debug(format string, v ...interface{})`  
Debug日志输出  

`func Fatal(format string, v ...interface{})` 
Fatal日志输出  

# Format example  
`[Info][gbus]2017/11/16 11:29:03 Info log test.`  
`[Error][gbus]2017/11/16 11:29:03 Err log test.`  
Info和Err日志输出，前缀为级别+模块名+时间    
`[Debug][gbus]2017/11/16 11:29:03 logger.go:32: Debug log test.`  
`[Fatal][gbus]2017/11/16 11:29:03 logger.go:36: Fatal log test.`  
Debug和Fatal日志输出，前缀为级别+模块名+时间+文件行号    

# About Fatal
Fatal日志输出后，会调用os.Exit(1)