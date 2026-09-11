# oplog验证记录

## 1. snapshot后删除过期oplog

![snapshot后删除过期oplog](images/01-snapshot-oplog-cleanup.png)

![etcdctl查询oplog keys](images/02-etcdctl-oplog-keys.png)

## 2. 切主后能完全恢复snapshot及oplog

![Master Metrics](images/03-master-metrics.png)

![get_all_keys查询结果](images/04-get-all-keys.png)

切主后，备升主，且恢复了snapshot和oplog后，备升主后的主依然能够定时snapshot及清理过期oplog:

![切主后备升主的oplog列表](images/05-etcdctl-oplog-after-failover.jpg)

## 3. 联调记录

### 3.1 新standby上线后，能按照预期恢复snapshot和应用snapshot后的oplog

![新standby上线日志](images/06-new-standby-online.png)

### 3.2 多snapshot共存情况下，即etcd中保留了最近10个时间点的snapshot,新standby恢复metadata正常

![master_snapshot相关keys](images/07-master-snapshot-keys.png)

![新standby恢复snapshot并应用oplog](images/08-standby-restore-oplog.png)
