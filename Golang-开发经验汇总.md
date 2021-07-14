### Golang 开发环境搭建

* [Golang 环境安装](https://www.runoob.com/go/go-environment.html)

* [Go语言入门分享](https://mp.weixin.qq.com/s/ojCbksSAOEhuSJOT1udiEQ)

查看全部环境变量值：go env

Golang 自动下载所有依赖包

https://www.cnblogs.com/landv/p/10948227.html

https://blog.csdn.net/weixin_30436891/article/details/95664229

禁止Golang 编译时报错

https://www.liangzl.com/get-article-detail-127928.html


### Golang 测试

* [Golang 测试命令](https://blog.csdn.net/ets9p21x/article/details/84189337)

go test -run=TestMain

go test .


### Android 开发环境搭建

* [Android sdk 下载](http://down.tech.sina.com.cn/page/45703.html)

* [Android ndk 下载](https://developer.android.google.cn/ndk/downloads/)

配置全局环境变量，然后用命令 ndk-which gcc 测试，如果正常执行就是 ndk 配置成功了


### gomobile 开发环境搭建

* [gomobile的使用-用go语言编写移动端sdk和app开发](https://blog.csdn.net/u012491783/article/details/79721098)

* [GoMobile: Library development for IOS/Android](https://medium.com/@LogPacker/gomobile-library-development-for-ios-android-8711e76817d8)

* [gomobile 下载](https://github.com/golang/mobile)

* [gomobile 环境配置总结](https://studygolang.com/articles/26994)

go env -w GO111MODULE=auto

下面的依赖，可能需要FQ

export https_proxy=http://localhost:1087

go get golang.org/x/mobile/cmd/gobind

go get golang.org/x/mobile/cmd/gomobile

/Users/xxxxx/go/bin 下需要有gomobile和gobind的文件


### gomobile 编译

在$gopath的src下建项目文件夹，然后进bin运行命令

gomobile bind -target=android hello

gomobile bind -target=ios hello

编译好的文件就在当前文件夹，有framework、jar、aar

可能的错误，“无法打开clang，因为无法验证开发者”，需要在安全性与隐私中，设置“App Store和被认可的开发人员”

* [macOS Catalina 解决阻止程序运行“macOS无法验证此App不包含恶意软件”](https://www.mobibrw.com/2019/20766)

* [Catalina升级后，由于新的安全性，无法使用旧的NDK](https://stackoom.com/question/3x02z/Catalina%E5%8D%87%E7%BA%A7%E5%90%8E-%E7%94%B1%E4%BA%8E%E6%96%B0%E7%9A%84%E5%AE%89%E5%85%A8%E6%80%A7-%E6%97%A0%E6%B3%95%E4%BD%BF%E7%94%A8%E6%97%A7%E7%9A%84NDK-android-ndk-r-c)

* [出现permission denied解决办法](https://blog.csdn.net/u011978079/article/details/89784971)


### 加密数字货币的签名与验签

* [EOS.IO Go API library](https://github.com/eoscanada/eos-go)

* [ETH与EOS地址转换与生成器](https://github.com/zerochl/chain-address)

* [ETH与EOS签名与验签方法](https://blocks.xinghai.party/article-31-1.html)


### 开源项目

简单易用的 Go 语言跨平台图形界面库

https://mp.weixin.qq.com/s/tIeH9Sc7qPdLNYEk_IrRJg

一款简洁高性能的 go-Web 开发框架

https://mp.weixin.qq.com/s/Mo2S5BxPOGYrUyr_sj0B-g

Go语言Gin框架的优秀应用案例，开源Web项目骨架了解一下

https://mp.weixin.qq.com/s/n4-tqz0iIebnRSqQBEtCig

一款基于 Git 的分布式 Bug 管理工具

https://mp.weixin.qq.com/s/s5tUgf6wQ4fPTE-bMOkdtQ

云原生用户认证和管理系统，弹性伸缩架构真香

https://mp.weixin.qq.com/s/WCfyvo9gHhEpQHo4RJFdXg

