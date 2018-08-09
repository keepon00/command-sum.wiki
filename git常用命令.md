* git init //初始化一个本地仓储
* git status //查看本地仓储的状态
* git add //可将未被跟踪的文件添加到跟踪列表， "."表示全部添加
类似于node_modules这种类型文件不应该被跟踪
* 添加本地git忽略清单文件
在根目录下添加文件.gitignore,在该文件中添加需要忽略的文件，对于文件名相同但目录层级不同的文件，要明确相对路径
* git commit -m “commit message” //将本地的变化提交到本地的仓库文件夹归档，注意在window中要使用双引号
* git diff //版本对比
* git log //展示提交日志
* git reset --hard 版本号前六位 //回归到指定版本
* git branch //查看分支
* git branch v2 //创建分支v2
* git checkout <分支> //切换分支
* git push -u origin <分支> //提交至远程仓库