# 下载Gradle

切换到项目的根目录，执行

`./gradlew -v`

查看所使用的Gradle的版本，如果是第一次执行，则会下载所需版本。

# 下载依赖项

执行

`./gradlew clean`

下载所需依赖项，这步遇到较多问题：

- **SDK Location not found**：执行`export ANDROID_HOME=<sdk dir>`配置环境变量
- **failed to find Build Tools revision**：修改build.gradle文件

# 编译APK

执行

`./gradlew build`

编译生成APK文件
