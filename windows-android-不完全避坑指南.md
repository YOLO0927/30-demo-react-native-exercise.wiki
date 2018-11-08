1. 安卓模拟器可以安装 Genymotion，系统如果没自带虚拟机配置，可以下载个 VirtualBox，分发的内存给本机内存的一半即可。

2. 按照官网搭建后启动项目 react-native run-android 可能出现某些 api 异常或不存在的情况，这时将 babel 降级到 4.0 即可"babel-preset-react-native": "4.0.0"。

3. 当在项目内 install 了第三方插件后(我是装的 icon 包)，可能需要修改 android 或 ios 配置方可编译成功，此时一般我们不会手动添加配置，会直接使用react-native link [package name] 去自动修改配置，但是修改完后会出现找不到包内 buildscript 中 repositories google()，即构建配置仓库配置中的谷歌函数，此时去将 gradle 升级到 4.0 以上版本，并在这之后修改相关 gradle 的以下构建配置，否则会报错 
facebook.react-native 包的依赖问题，以下为升级后的配置修改<br>
https://github.com/react-native-community/react-native-camera/issues/1490（高赞即是答案）<br><br>
如果途中出现了创建这个目录下的文件出错的情况 app\build\intermediates\res\merged\debug\，则请查看并将 /android/build.gradle 下 android {...} 中的 compileSdkVersion 与 defaultConfig['targetSdkVersion'] 修改为一致，统一按照 compileSdk 版本修改，然后将dependencies['compile'] 中的 "com.android.support:appcompat-v7:26.0.1" 这个包的版本也修改为一致，比如我都为 26，此处若不懂可查看https://blog.csdn.net/sinat_34693148/article/details/78212947 这个的处理情况类似，如图中出现系统用户权限不足导致的无法删除文件，请以管理员省份运行 bash 再次 run<br><br>
至此我的 react-native-vector-icons icon包问题解决了，你的应该也解决了吧？

4. 当组件作为一个路由页面时，不能不定义类名就默认 export ，这样会导致使用 navagation 切换路由时无故闪退，解决方法只需要在写组件时定义组件名后再输出即可（react-navigation 坑）

5. react-native@0.57 使用 TouchableHighlight 组件在 debug 模式下频繁点击可能会导致报长按事件错误 `RESPONDER_INACTIVE_PRESS_IN` to `RESPONDER_ACTIVE_LONG_PRESS_IN`，此时可关闭 debug 模式解决或使用 TouchableOpacity 组件替代即可（day1 计时器应用坑）

6. 计时器应用中定时器的循环周期时间会严重影响性能，因为会频繁重渲染 watch 组件视图，使用模拟器调试会比真机性能更好，安卓真机后台跑了很多无法退出的内置工具，所以内存反而不如模拟器的实际情况，比如我安卓模拟器给予的内存为 2G ，却比 3G 的安卓机流畅，此应用建议定时器周期为 50ms（即 20 帧以下） 以上可流畅运行，否则各按钮会因重渲染次数过多产生延迟，对计时器来说 20 帧也并不会产生时间跳跃的视觉差，属于可接受范围内（day1 计时器应用坑）

7. react-native 基础组件如 View 不会自动适应宽高，此时可给予 flex: 1 来使其自适应为全屏宽与高自适应，否则其不会默认自适应，View 中填写文本必须使用 Text 包裹，否则会报错需要你用 Text 声明，切记的是所有组件都不会有默认自适应概念（day2 天气应用坑）

8. 打包android目录下： 
先./gradlew clean(清除上次构建的缓存)， 
后：./gradlew assembleRelease

9. 报错：error: uncompiled PNG file passed as argument. Must be compiled first into .flat file 
解：加入android.enableAapt2=false到 gradle.properties

10. 修改APP名称:android/app/src/main/res/valuse/strings.xml目录下

11. 修改图标 :android/app/src/main/res/AndroidManifest.mxl 下修改 icon 读取的目录文件

