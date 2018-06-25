1.git历史
1991年linus开发出linux，用手工diff方式合并代码，2002BitMover公司向linux社区提供免费BitKeeper来管理代码。2005年BitMover公司收回免费使用权限，linus花了一周时间开发出git。2008年，github网站上线。

2.git安装
   linux unix系统安装命令：
     1)sudo apt-get install git
     2)git config --global user.name ""      git config --global user.email ""

3.返回到某一个分支 git reset --hard commit id
    返回错误的话可以使用git reflog找到未来分支，然后git reset --hard退回

4.git merge当前分支生成一个新分支，用来merge分支。git rebase 重新整理当前分支的提交，已补丁的方式，重新提交分支

**# gitlab安装**
1.国内镜像安装
编辑文件：vim /etc/yum.repos.d/gitlab.repo
[gitlab-ce]
name=Gitlab CE Repository
baseurl=https://mirrors.tuna.tsinghua.edu.cn/gitlab-ce/yum/el$releasever/
gpgcheck=0
enabled=1
安装 yum install -y gitlab-ce


   