### 问题：git pull失败，提示 ****"fatal: refusing to merge unrelated histories"****

#### 背景：
github上代码的最终发布，是需要合并到master分支的，所以当前开发分支，不可避免会面临与master分支合并的问题。

#### 产生原因： 
试图merge两个不相干的分支，例如在基于gitlab某个分支代码基础上创建了一个github分支，并试图把这个github分支merge到github这边的master分支。

#### 解决方案：

- 切到工程目录下
- 输入命令：
   >git pull [远端源名称] [远端分支]:[本地分支] --allow-unrelated-histories

  示例：
   >git pull github_new master:dev-3.0-github --allow-unrelated-histories

  示例说明：
   - github_new：远端源github的名称
   - master：github的master分支，merge的目标分支。
   - dev-3.0-github：本地开发分支，需要把该分支代码merge到github的master分支
- 执行完以上命令后，即可成功merge两个分支。



