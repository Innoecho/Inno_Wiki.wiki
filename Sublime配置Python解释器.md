# 配置
* 在Terminal中输入which python3.5确定python安装位置
* 在Sublime中选择：Tools -> Bulid System -> New Build System
* 将弹出的配置文件修改为：
```
    {
        "cmd": ["python安装位置","-u","$file"],
        "file_regex": "^[ ]*File \"(...*?)\", line ([0-9]*)",
        "selector": "source.python",
        "encoding": "cp936",
    }
```
* 配置文件保存为：Packages -> User -> Python.sublime-build

# 测试
print(1)，crtl+B运行