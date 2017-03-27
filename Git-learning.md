[Mac下使用SSH(密钥)访问Github](http://www.cnblogs.com/peteremperor/p/6135809.html) . 

### 创建版本库：  
初始化一个Git仓库，使用git init命令。  

添加文件到Git仓库，分两步：  

第一步，使用命令git add <file>，注意，可反复多次使用，添加多个文件；  

第二步，使用命令git commit，完成。  

### 状态  
要随时掌握工作区的状态，使用git status命令。  

如果git status告诉你有文件被修改过，用git diff可以查看修改内容。  

### 版本回退  

HEAD指向的版本就是当前版本，因此，Git允许我们在版本的历史之间穿梭，使用命令git reset --hard commit_id。

上一个版本就是HEAD^，上上一个版本就是HEAD^^，当然往上100个版本写成HEAD~100  

穿梭前，用git log可以查看提交历史，以便确定要回退到哪个版本。 
 
如果嫌输出信息太多，看得眼花缭乱的，可以试试加上--pretty=oneline参数；  
类似3628164...882e1e0的是commit id（版本号）

要重返未来，用git reflog查看命令历史，以便确定要回到未来的哪个版本。

git reset --hard 3628164  
hard+版本号

