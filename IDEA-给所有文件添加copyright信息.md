### 批量添加copyright信息

0. 新建一个临时分支，用于操作；
1. 在工程目录中，添加License文件，比如： 这个：https://github.com/seekloud/carnie/blob/master/LICENSE
2. 将License文件最后一段内容，添加到所有代码的开头部分，具体操作见后
3. 进入IDEA的copyright编辑界面，File -> Settings -> Editor -> Copyright -> Copyright Profiles
4. 新建copyright，并添加copyright内容，内容中不需要包含注释符号；
5. 在项目树形视图中，鼠标右键点击需要添加copyright信息的目录（比如 src），选择update copyright菜单，然后就可以操作了；
6. 将这个临时分支合并回工作分支；

