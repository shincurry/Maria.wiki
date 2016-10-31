现在 Maria 可以有两种运行方式：
* 使用内置 aria2
* 使用外部 aria2

内置 aria2 默认配置如下：

```
rpc-secret=maria.rpc.2016
rpc-listen-port=6789
// ...
```

外部 aria2 需要自行安装，可以直接参考少数派的这篇文章[《Mac 上使用百度网盘很烦躁？花点时间配置 aria2 吧》](https://sspai.com/32167)。

目前暂未测试 Maria 连接远程 aria2 rpc 的效果。

Maria 可以和浏览器插件配合使用，推荐：
[BaiduExporter](https://github.com/acgotaku/BaiduExporter) 作者：雪月秋水@acgotaku

