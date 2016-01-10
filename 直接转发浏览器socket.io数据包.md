基本思路
-----------

```
                                          
browser(socket.io client)  ->   node.js(socket.io server)  ---->  oracle
                                                             ^
                                                      ( noradle-ndbc)
```

创建 noradle.ndbc dbc 对象，绑定好连接哪个数据库、哪个dbu，

客户端发送给 socket.io 服务侧的 JSON 数据，加上 session 数据和dbc默认数据，
一起发送到 oracle 侧执行。

使用这种方式，相当于浏览器可以直接和oracle通信，非常的方便，overhead 开销也非常小。

服务端瘦身
----------

提供客户端 javascript 库，可以直接将 js 数据转换成 oracle 侧直接解析并打入到请求数据缓存的格式，
这样服务器端基本上就不用做任何的请求解析操作，原样转发数据即可，性能更高。