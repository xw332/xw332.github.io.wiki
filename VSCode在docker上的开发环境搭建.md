使用docker的开发环境，可以简化第一次搭建环境的步骤，也可以统一团队开发环境的配置

#### 搭建步骤：

1、下载VSCode和docker

2、在VSCode中安装Remote Development插件

3、使用Remote Development的的命令：在docker中打开文件夹，第一次需要创建镜像，前端建议选择node12的环境（也可以选择团队内已经创建好的镜像）

4、第一次创建比较慢，创建成功后，运行环境已经在docker中了，安装平常用的VSCode插件到docker模式中

5、如果要上传镜像，在官网或自建的网站注册账号并登录，给镜像打tag标签，然后push上传。上传成功后，其他成员就可以下载使用了


#### 扩展链接：

https://code.visualstudio.com/docs/remote/containers

https://www.cnblogs.com/tinywan/p/11107397.html

https://www.cnblogs.com/lsgxeva/p/8746644.html

https://blog.csdn.net/weixin_43318626/article/details/89878536

https://blog.csdn.net/xuming9/article/details/78148229

[Docker + webpack 打包前端项目](https://www.cnblogs.com/binb/p/webpack-docker.html)


Docker实用技巧：容器与主机之间的端口映射

https://www.cnblogs.com/wayne-tao/p/13328658.html