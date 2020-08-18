之前遇到一个客户的问题， 客户手动搭建的k8s 集群共享存储用的是cephFS 方案。 虚拟机重启后存储挂载不上来 。 最近在做k8s 其他测试方案的时候正好用到了cephFS  , 正好总结下 

ceph 存储配置cephFS 相关手册 ： 说明： 一个Ceph（CephFS）文件系统至少需要两个RADOS池，一个用于数据，另一个用于元数据，创建两个具有默认设置以供文件系统使用的池，并创建好mds，2是pg_number ，副本默认是3 

1 . ceph osd pool create cephfs_data 2 && ceph osd pool create cephfs_metadata 2 # 创建默认存储池 cephfs_data / cephfs_metadata

2. ceph-deploy mds create ceph-node1 ceph mds stat #启用mds 服务，这一步存储初始化的时候配置完毕，直接略过

3. ceph fs new cephfs cephfsmetadata cephfsdata # 创建cephFS

4. ceph fs ls

5. ceph auth get-or-create client.cephfs mon ‘allow r’ mds ‘allow r, allow rw path=/’ osd ‘allow rw pool=cephfs_data’ # 创建cephFS 用户

6. ceph auth get-key client.cephfs #获取client.cephfs用户的key , 后期挂载需要验证key 有效性

7. mount -t ceph 125.45.12.13:6789:/ /zk -o name=cephfs,secret=AQCVRjtfCGWqAhAA60p3ZNgJP/yXBMMJKnc+eQ== # 客户端挂载 

fstab 开机自动挂载 ：

125.45.12.13:6789:/  /zk     ceph noatime,_netdev 0 2   