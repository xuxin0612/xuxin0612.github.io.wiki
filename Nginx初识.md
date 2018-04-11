##### nginx有一个主进程(master process) 和 几个工作进程 (worker process)

##### 主进程的 读取和评估配置，并维护工作进程。工作流程对请求进行实际处理。
##### nginx使用基于事件的模型和基于os的机制来有效地分配工作进程中的请求。在配置文件中定义了工作进程的数量，并且可以对给定的配置进行固定，或者自动调整到可用CPU内核的数量(参见worker_process)。

##### 默认配置文件 : nginx.conf 
##### 所在路径: /usr/local/nginx/conf, /etc/nginx, or /usr/local/etc/nginx.

***
基本命令 Starting, Stopping, and Reloading Configuration
##### To start nginx, run the executable file. 
```bash
nginx
```
##### Once nginx is started, it can be controlled by invoking the executable with the -s parameter. 
##### Use the following syntax:
```bash
nginx -s signal
```
##### Where signal may be one of the following: (推荐 quit 和 reload)
* stop — fast shutdown
* quit — graceful shutdown 
> waiting for the worker processes to finish serving current requests (等待工作进程处理完当前请求)
* reload — reloading the configuration file
> it checks the syntax validity of the new configuration file and tries to apply the configuration provided in it.
(检验 新配置 是否 有效, 类似 nginx -t, 并 应用新配置)

> If this is a success, the master process starts new worker processes and sends messages to old worker processes, requesting them to shut down. Otherwise, the master process rolls back the changes and continues to work with the old configuration. (更新配置成功的话, 主进程 新建 工作进程 并 发消息 让关闭 旧的 工作进程; 否则 回滚配置 并 继续 用老配置)

> Old worker processes, receiving a command to shut down, stop accepting new connections and continue to service current requests until all such requests are serviced. After that, the old worker processes exit.(旧的工作进程 收到关闭命令后, 不在接受新连接并继续处理完所有当前请求, 然后退出)
* reopen — reopening the log files