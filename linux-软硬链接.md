* 软链接，相当于快捷方式，target是一个真实的文件，其存储了source的路径。ln -s source target
* 硬链接，相当于source的别名，target不是真实存在的另外一个文件。ln source target
* ls -i 可查看软硬链接的inode，硬链接的inode值一样，软链接对应的两个文件inode值不一样，这是本质区别
