# 下载

* [Android Studio](http://tools.android-studio.org/index.php)
* [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

# 屏蔽向导

将下载好的Android Studio解压到想要放置的位置，修改`/bin/idea.properties`，在最末行添加`disable.android.first.run=true`，这样在初次运行时就可以避开向导。

# 设置代理

运行`/bin/studio.sh`，直接进入成功安装后的界面，但此时无法新建工程，SDK Manager也无法运行。在setting中的Proxy中设置代理，可用的代理在[这里](http://tools.android-studio.org/index.php/proxy)

# 安装依赖库

可能由于我的电脑是64位系统，如果直接安装会出现**unable to run mksdcard sdk tool**这样的错误，因此，要安装Android Studio还必须安装以下依赖库

`sudo apt-get install lib32z1 lib32ncurses5 lib32bz2-1.0 lib32stdc++6`

# 正常安装

恢复`/bin/idea.properties`，再次运行`/bin/studio.sh`，正常安装即可。

