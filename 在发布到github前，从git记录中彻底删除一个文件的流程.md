
### 在发布到github前，从git记录中彻底删除一个文件（application.conf）的流程：


1. 备份当前工程目录；（非常重要，以防万一）  
2. 下载bfg工具： https://rtyley.github.io/bfg-repo-cleaner/  ，点击下载jar， bfg-x.xx.x.jar  
3. 把下载好的jar包拷贝到你要操作的目标工程目录下；  
4. 删除当前工程的appliction.conf文件，commit一下；
4. 使用windows的cmd或者linux的shell，命令行cd到目标工程目录下
5. 执行 "java -jar ./bfg-x.xx.x.jar --delete-files application.conf"  
6. 执行 "git reflog expire --expire=now --all && git gc --prune=now --aggressive"  
7. 此时，所有分支的application.conf的文件，连同历史都被清除了；  
8. 这个时候，就可以发布工程到github上了；  
9. 把不包含敏感信息的application.conf添加回工程中，进行提交；  


参考：  
  https://help.github.com/articles/removing-sensitive-data-from-a-repository/  
  https://rtyley.github.io/bfg-repo-cleaner/  





