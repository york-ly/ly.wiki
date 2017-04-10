1、服务器端下载对应的版本，https://www.visualsvn.com/downloads/

下载完毕，（后缀.msi），点击安装，一直点击下一步即可

2、客户端下载对应的版本，（小乌龟）https://tortoisesvn.net/downloads.html

下载完毕，（后缀.msi），点击安装，安装过程需要注意的是，默认安装没有选择”command line client tools”，需要选上。 

3、服务端配置，网络资料很多。不详述  1、 新建Repositories 2、新建users  3、新建groups ，并把用户加入到组

4、在服务端Repositories下的repositories下新建文件夹，右键可以复制路径信息，这个信息很重要

5、在本地电脑，选择一个磁盘，可以新建空文件夹 也可以是已有的项目文件夹  右键Svn-checkout 将上一步复制的路径粘贴到URL下，文件夹路径选择自己指定的项目所在的位置，ok，在文件夹下生成一个隐藏文件.svn表示成功

6、右键上一步的文件夹，TORtioseSVN，选择add，加入列表，然后选择SVN-commit添加到服务器文件夹

7、可以进行操作，如使用Diff查看版本改变的内容，updata to Reversion回溯之前版本(需要选择版本) 项目进行时 先Updata。然后commit