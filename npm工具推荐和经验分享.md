#### npm的基本用法

* [npm的基本用法学习](https://blog.csdn.net/hbiao68/article/details/104111534)

* [npm 依赖包版本号~和^的区别](https://blog.csdn.net/zdhanunity/article/details/94590014)

* [npm 发布组件（插件）](https://blog.csdn.net/hbiao68/article/details/104111641)

* [你不一定知道的npm那些知识](https://mp.weixin.qq.com/s/UMSswnw_ESWwBh9RFOGcow)


#### npm install 下载很慢的解决办法

* [npm包源管理工具：cgr](https://segmentfault.com/a/1190000018927382)

推荐使用taobao源，而且最好把https改成http，平均速度能在60-100ms之间


#### cocoapods下载很慢的解决办法

https://www.jianshu.com/p/dfa893db2190


#### npm包本地调试

假设npm包名为xxx

在npm包的本地目录运行：npm link，会自动把当前目录映射到本机全局

在业务项目的文件夹运行：npm link xxx，会把全局的xxx包映射到当前目录

这样就能在业务项目里，使用npm包里，并且支持动态更新


#### 依赖包版本

* [更新依赖包版本：npm outdated](https://segmentfault.com/a/1190000020644636)

* [同步最新版本到package.json](https://blog.csdn.net/wkl305268748/article/details/76641323)

* [锁定依赖包版本：--save-exact](https://blog.csdn.net/weixin_43621379/article/details/94396652)


#### crypto依赖报错

npm包已经废弃了

https://www.npmjs.com/package/crypto

https://github.com/tradle/rn-nodeify


与项目相关的 NPM 知识总结

https://mp.weixin.qq.com/s/3MqbsxKTn3jB-1Xs6vXRug