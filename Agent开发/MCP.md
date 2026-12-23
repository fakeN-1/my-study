# MCP
## 1.什么是MCP
- MCP是规则标准,是ai应用和外部工具,数据源之间的一套通讯规则.
> 插件怎么告诉ai应用(如claud gpt deepseekd等)自己有哪些tool,ai应用如何调用这些工具.
## 2.MCP的三个概念
1. MCP Host 
> ai应用本身,也是client的宿主
2. MCP Server
> 是厂家给自家产品做完的ai适配后的服务程序
3. MCP client
> 可能只是MCP Host代码的一部分,作用是链接Host和Server
### MCP格式
1.消息格式
- MCP server和client之间只能通过JSON-RPC 2.0格式进行内容的传输
<img width="884" height="375" alt="image" src="https://github.com/user-attachments/assets/ef19adba-2020-45e1-ae02-4e7aeb32d49a" />
2.传输方式
- 本地 : stdio输出(键盘,鼠标等输入)
- 远程: StreamableHTTP请求

## Streamable HTTP

## stdio
1. 标准输入(std in):终端输入
2. 标准输出(std out):正常结果
3. 标准错误(std eer):错误结果
<img width="1021" height="507" alt="image" src="https://github.com/user-attachments/assets/64e71703-fe29-4ee9-9f01-b9d866f5fffd" />
父子进程










