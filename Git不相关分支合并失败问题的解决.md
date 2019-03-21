### 问题：git pull失败，提示 ****"fatal: refusing to merge unrelated histories"****

#### 产生原因： 试图merge两个不相干的分支，例如在基于gitlab某个分支代码基础上创建了一个github分支，并试图把这个github分支merge到github这边的master分支。

#### 解决方案：

- 切到工程目录下
- 输入命令：
   >git pull [远端源名称] [远端分支]:[本地分支] --allow-unrelated-histories

  example：
   >git pull github_new master:dev-3.0-github --allow-unrelated-histories
- 执行完以上命令后，即可成功merge两个分支。



