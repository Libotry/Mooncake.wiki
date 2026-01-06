## 构建
> mkdir -p build/cmake_cache
> 
> cmake ../.. -DSTORE_USE_ETCD=ON
> 
> make -j8

## 跑UT测试
> mkdir -p build/cmake_cache
> 
> cmake ../..     -DBUILD_UNIT_TESTS=ON     -DSTORE_USE_ETCD=ON     -DUSE_ETCD=ON
>
> make -j8
>
> ./mooncake-store/tests/oplog_manager_test