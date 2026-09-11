1. snapshot后删除过期oplog：
[图片]
[图片]
2. 切主后能完全恢复snapshot及oplog：
[图片]

[图片]
切主后，备升主，且恢复了snapshot和oplog后，备升主后的主依然能够定时snapshot及清理过期oplog:
[图片]
3. 联调记录：
3.1 新standby上线后，能按照预期恢复snapshot和应用snapshot后的oplog:
[图片]
3.2 多snapshot共存情况下，即etcd中保留了最近10个时间点的snapshot,新standby恢复metadata正常：
[图片]
[图片]
