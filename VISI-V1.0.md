# VISI框架设计

## 2016-12-8

17年左右需要上线FXBTG移动端准备，基本框架遵循FXBTG的UI设计，其中，很多地方是需要细节整合的。在这边主要是针对于平板和手机端的框架，对于兼容性，由于不考虑IE，所以可以使用更高的CSS3框架结构。

对于GIT，我还并不是很熟悉，所以，这里我会尽我可能的多学习一下。之前开设的几个项目都夭折了，陆陆续续的到了现在。其实使用GIT是一个长期的过程，对于技能的提高应该也有所裨益。

###  有关于分支设置

* 查看所有分支：git branch -a
* 添加本地分支：git branch 分支名
* 转到本地分支：git checkout 分支名
* 合并本地分支：git merge 合并分支
* 发布远程分支：git push origin 分支名:分知名
* 删除本地分支：git branch -d 分支名( 没有合并前用大写的 D)
* 发布远程分支：git push


### 有关于标签TAG设置


* 查看所有标签：git tag
* 添加本地标签：git tag v0.1.2-light 轻标签/git tag -a v0.1.2 -m “0.1.2版本”  备注标签
* 发布远程标签：git push origin 标签名
* 删除本地标签：git tag -d 标签名
* 删除远程标签：git push origin :refs/tags/标签名
