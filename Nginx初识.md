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

***
配置文件 Contexts

A few top‑level directives, referred to as contexts, group together the directives that apply to different traffic types:

* events – General connection processing
* http – HTTP traffic
* mail – Mail traffic
* stream – TCP and UDP traffic

```
user nobody; # a directive in the 'main' context

events {
    # configuration of connection processing
}

http {
    # Configuration specific to HTTP and affecting all virtual servers  

    server {
        # configuration of HTTP virtual server 1       
        location /one {
            # configuration for processing URIs starting with '/one'
        }
        location /two {
            # configuration for processing URIs starting with '/two'
        }
    } 
    
    server {
        # configuration of HTTP virtual server 2
    }
}

stream {
    # Configuration specific to TCP/UDP and affecting all virtual servers
    server {
        # configuration of TCP virtual server 1 
    }
}
```

***
反向代理 Setting Up a Simple Proxy Server
##### proxy_pass directive with the protocol, name and port of the proxied server specified in the parameter (in our case, it is http://localhost:8080)
```
server {
    listen 8080;
    root /data/up1;

    location / {
    }
}

server {
    location / {
        proxy_pass http://localhost:8080;
    }

    location ~ \.(gif|jpg|png)$ {
        root /data/images;
    }
}
```
> When nginx selects a location block to serve a request it first checks location directives that specify prefixes, remembering location with the longest prefix, and then checks regular expressions. If there is a match with a regular expression, nginx picks this location or, otherwise, it picks the one remembered earlier.

> The parameter is a regular expression matching all URIs ending with .gif, .jpg, or .png. A regular expression should be preceded with ~. The corresponding requests will be mapped to the /data/images directory.(以 ~ 打头)

***
FastCGI代理 Setting Up FastCGI Proxying

```
server {
    location / {
        fastcgi_pass  localhost:9000;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param QUERY_STRING    $query_string;
    }

    location ~ \.(gif|jpg|png)$ {
        root /data/images;
    }
}
```
> nginx can be used to route requests to FastCGI servers which run applications built with various frameworks and programming languages such as PHP.

> The most basic nginx configuration to work with a FastCGI server includes using the fastcgi_pass directive instead of the proxy_pass directive, and fastcgi_param directives to set parameters passed to a FastCGI server. Suppose the FastCGI server is accessible on localhost:9000. Taking the proxy configuration from the previous section as a basis, replace the proxy_pass directive with the fastcgi_pass directive and change the parameter to localhost:9000. In PHP, the SCRIPT_FILENAME parameter is used for determining the script name, and the QUERY_STRING parameter is used to pass request parameters. 

***
负载均衡 Load Balancing

```
http {
    upstream backend {
        server backend1.example.com weight=5;
        server backend2.example.com;
        server 192.0.0.1 backup;
    }
    
    server {
        location / {
            proxy_pass http://backend;
        }
    }
}
```
#### 负载均衡策略 load-Balancing Method
1. Round Robin (轮循, 可以加权重)
```
upstream backend {
   server backend1.example.com weight=5;
   server backend2.example.com;
}
```
2. Least Connections (最少连接)
```
upstream backend {
    least_conn;
    server backend1.example.com;
    server backend2.example.com;
}
```
3. IP Hash (IP哈希, 保证来自同一IP的请求发往同一服务器)
```
upstream backend {
    ip_hash;
    server backend1.example.com;
    server backend2.example.com down;(down表示下线)
}
```
4. Generic Hash (通用哈希, 可以是uri)
```
upstream backend {
    hash $request_uri consistent;
    server backend1.example.com;
    server backend2.example.com;
}
```

#### Passive Health Checks 被动存活检测
* max_fails 最大失败次数, 默认 1
* fail_timeout 失败后不可用时间长度, 默认10
##### 默认如果服务器不接受或不响应一次请求，NGINX会立即认为服务器不可用10秒
```
upstream backend {
    server backend1.example.com;
    server backend2.example.com max_fails=3 fail_timeout=30s;
    server backend3.example.com max_fails=2;
}
```

参考: [nginx documentation](https://nginx.org/en/docs/)