官方的通用方案，除了代码的问题，先跑下总没错
```
watchman watch-del-all
npm start -- --reset-cache
rm -rf /tem/haste-map-react-native-packager-*
重启模拟器
重启xcode
```


问题：Cannot read property 'bind' of undefined / undefined is not an object evaluating _this._setComponentRef.bind

解决：https://github.com/facebook/react-native/issues/20588

和babel配置有关


问题：react-native No bundle URL present

解决：https://blog.csdn.net/c_kite/article/details/79215023


问题：mergeFast.js文件找不到

解决：https://github.com/facebook/react-native/blob/0.55-stable/Libraries/Utilities/mergeFast.js

0.56已经删掉了这个文件


问题：.overrides is not allowed in preset options

解决：https://stackoverflow.com/questions/51668553/babel-preset-react-native-and-higher-order-components

和babel版本有关


问题：Module `crypto` does not exist in the Haste module map

解决：https://www.jianshu.com/p/dee734041a90


问题：No bundle URL present Make sure you’re running a packager server or have included a .jsbundle file

解决：https://www.jianshu.com/p/4fc74ebf7865


问题：

解决：

