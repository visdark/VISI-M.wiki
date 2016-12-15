# VISI移动框架2017年版本ver1.0

## 2016-12-8

2017年左右需要上线FXBTG移动端准备，基本框架遵循FXBTG的UI设计，其中，很多地方是需要细节整合的。在这边主要是针对于平板和手机端的框架，对于兼容性，由于不考虑IE，所以可以使用更高的CSS3框架结构。

对于GIT，我还并不是很熟悉，所以，这里我会尽我可能的多学习一下。之前开设的几个项目都夭折了，陆陆续续的到了现在。其实使用GIT是一个长期的过程，对于技能的提高应该也有所裨益。

###  有关于分支设置

* 查看所有分支：git branch -a
* 添加本地分支：git branch 分支名
* 转到本地分支：git checkout 分支名
* 合并本地分支：git merge 合并分支
* 发布和关联远程分支：git push origin 分支名:分支名  /如：git push origin ver1.0:ver1.0
* 删除本地分支：git branch -d 分支名( 没有合并前用大写的 D)
* 发布远程分支：git push
* 合并本地分支（不删除记录）：git merge --no-ff -m "说明文字" dev
* 提交修改 git commit -m "说明"


### 有关于标签TAG设置


* 查看所有标签：git tag
* 添加本地标签：git tag v0.1.2-light 轻标签/git tag -a v0.1.2 -m “0.1.2版本”  备注标签
* 发布远程标签：git push origin 标签名
* 删除本地标签：git tag -d 标签名
* 删除远程标签：git push origin :refs/tags/标签名


## 2016-12-9

今天的工作一直在网络卡顿的情况下进行的，即使使用了代理也一样很慢。不知道是不是GIT那边出现了什么问题。

很简单的分支和标签我都已经有点晕乎了，一个项目不同的分支，不同的标签来规划项目的进度，在这里先使用ver1.0 做为第一个版本。发现GIT开发的进度很慢，是因为自己还不适应的缘故，但是我相信，时间久了，应该会熟悉的。

标准化页面布局：
### [html5boilerplate](https://html5boilerplate.com/)

其中包括：
[normalize.css](https://necolas.github.io/normalize.css/)


