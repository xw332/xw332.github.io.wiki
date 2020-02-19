* [React Native错误收集汇总](https://github.com/xw332/xw332.github.io/wiki/React-Native错误收集汇总)

#### Xcode build慢的几个解决方案

https://blog.csdn.net/zhaoxy_thu/article/details/30073485

https://www.jianshu.com/p/c805949c2d33


#### 手动下载RN依赖的第三方库，解决下载卡住的问题

https://www.cnblogs.com/richard-youth/p/9718892.html

三方库目录，0.58及以上版本：

~/Library/Caches/com.facebook.ReactNativeBuild

0.58以下的版本：

~/.rncache


#### ReactNative ios.jsbundle文件生成

https://www.jianshu.com/p/ea00601dbe0f


#### 修复mockjs在React Native环境不支持的问题
```js
// mockjs-rnfix.js
window.Event = class Event {
  constructor(type) {
    this.type = type;
    return this;
  }
};
window.location = { href: '' }
// index.js
import axios from 'axios';
import './mockjs-rnfix';
import Mock from 'mockjs';
```

#### React Native加载本地Html研究

[webview和html双向通信bridge](https://github.com/alinz/react-native-webview-bridge)

https://www.jianshu.com/p/b1c7007aa6b8

https://www.jianshu.com/p/f963839fca1a


#### React Native WebView关闭缓存

核心代码: webview的source参数里设置headers中的Cache-Control

Cache-Control: no-cache或max-age=600, must-revalidate

总结：

no-cahce并不是表示无缓存，而是指使用缓存一定要先经过验证

response header的no-cache和max-age=0和request header的max-age=0的作用是一样的：都要求在使用缓存之前进行验证

request header的no-cache，则表示要重新获取请求，其作用类似于no-store


#### React Native 网络请求axios封装

https://www.jianshu.com/p/8951810b2e88


#### 用不了Xcode10模拟器解决方案

https://www.jianshu.com/p/3dec6d391169


#### Xcode的硬盘缓存占用定期清理

https://www.v2ex.com/t/397902


#### echarts图表组件

https://www.npmjs.com/package/react-native-secharts

https://www.npmjs.com/package/react-native-echarts-wrapper

https://www.npmjs.com/package/native-echarts

native-echarts 问题汇总

https://www.jianshu.com/p/941a299cc5aa

https://segmentfault.com/a/1190000015758777

native-echarts组件Android打包修改

https://blog.csdn.net/zzqwxx/article/details/80856738


#### bugly - 腾讯异常统计平台接入

https://bugly.qq.com/docs/user-guide/instruction-manual-android/?v=20200114181137


#### Flow 在 react 项目中基本使用

https://blog.csdn.net/mjzhang1993/article/details/82692674


参考链接：

https://www.cnblogs.com/jkr666666/p/10559898.html

https://segmentfault.com/a/1190000007317481

https://blog.csdn.net/polo2044/article/details/80779528

https://blog.csdn.net/eroswang/article/details/8302191

https://blog.csdn.net/lqlqlq007/article/details/79940017

https://blog.csdn.net/u012107143/article/details/100734720

