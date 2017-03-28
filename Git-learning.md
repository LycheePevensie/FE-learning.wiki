[Mac下使用SSH(密钥)访问Github](http://www.cnblogs.com/peteremperor/p/6135809.html)   
[常用 Git 命令清单](http://www.ruanyifeng.com/blog/2015/12/git-cheat-sheet.html)  

### 创建版本库：  
初始化一个Git仓库，使用git init命令。  

添加文件到Git仓库，分两步：  

第一步，使用命令git add <file>，注意，可反复多次使用，添加多个文件；  

第二步，使用命令git commit，完成。  

### 状态  
git status 掌握工作区的状态  

git diff 工作区修改后可以查看修改内容。  
git diff HEAD -- readme.txt 查看工作区和版本库里面最新版本的区别

### 版本回退  

git reset --hard commit_id   
hard+版本号 
HEAD指向的版本就是当前版本，因此，Git允许我们在版本的历史之间穿梭。
上一个版本就是HEAD^，上上一个版本就是HEAD^^，当然往上100个版本写成HEAD~100  

git log 查看提交历史，以便确定要回退到哪个版本。 
--pretty=oneline参数：如果嫌输出信息太多可以加上；  
类似3628164...882e1e0的是commit id（版本号）

git reflog 查看命令历史，以便确定要回到未来的哪个版本。

### 撤销修改  
git checkout -- file可以丢弃工作区的修改  

场景1：当你改乱了工作区某个文件的内容，想直接丢弃工作区的修改时，用命令git checkout -- file。  
命令git checkout -- readme.txt意思就是，把readme.txt文件在工作区的修改全部撤销，这里有两种情况：

一种是readme.txt自修改后还没有被放到暂存区，现在，撤销修改就回到和版本库一模一样的状态；

一种是readme.txt已经添加到暂存区后，又作了修改，现在，撤销修改就回到添加到暂存区后的状态。

总之，就是让这个文件回到最近一次git commit或git add时的状态。

场景2：当你不但改乱了工作区某个文件的内容，还添加到了暂存区时，想丢弃修改，分两步，第一步用命令git reset HEAD file，就回到了场景1，第二步按场景1操作。  

### 删除文件  

git rm 删除一个文件  

### 添加远程库  

要关联一个远程库，使用命令git remote add origin git@server-name:path/repo-name.git；
（git remote add origin git@github.com:github账户名/库名.git）

关联后，使用命令git push -u origin master第一次推送master分支的所有内容；

此后，每次本地提交后，只要有必要，就可以使用命令git push origin master推送最新修改；  

### 克隆远程库  

要克隆一个仓库，首先必须知道仓库的地址，然后使用git clone命令克隆。 
 
$ git clone git@github.com:github账户名/库名.git  

Git支持多种协议，包括https，但通过ssh支持的原生git协议速度最快。  

### 创建与合并分支  

Git鼓励大量使用分支：

查看分支：git branch 
当前分支前面会标一个*号  

创建分支：git branch <name>

切换分支：git checkout <name>

创建+切换分支：git checkout -b <name>
相当于：
$ git branch <name>
$ git checkout <name>

合并某分支到当前分支：git merge <name>  
合并指定分支到当前分支

删除分支：git branch -d <name>

### 解决冲突

git log --graph ：看分支合并图。  

git status也可以告诉我们冲突的文件  

当Git无法自动合并分支时，就必须首先解决冲突。解决冲突后，再提交，合并完成。  

### 分支管理

git merge --no-ff -m "merge with no-ff" dev  

--no-ff参数，表示禁用Fast forward，Git就会在merge时生成一个新的commit，从分支历史上就可以看出分支信息  
-m参数，commit描述  