1. 如果出现第三方包(./node_modules/third-party/...)报错，请查看这个 issue 解决<br>https://github.com/facebook/react-native/issues/19774

2. 日常报错缺失头文件 'config.h' <br>
cd node_modules/react-native/third-party/glog-0.3.4<br>../../scripts/ios-configure-glog.sh<br>删除 ios 目录下构建的 build 目录包，重新 run-ios 去构建