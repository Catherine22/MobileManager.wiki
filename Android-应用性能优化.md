### Java 部分
1. SparseArray 取代 HashMap。
2. 迭代中减少创建对象，递归算法优化。

### 从 UI 出发
1. ReleativeLayout 取代 LinearLayout。
2. manifest 里指定 Activity 的configChanges属性。
3. 用 viewStub 推迟对象创建。

### 线程改善
1. UI 线程不做文件和网络访问。
2. 开发时使用 strictMode 类检测。

### SQLite 优化
1. 用 DatabaseUtils 类提升效能。
2. 减少 I/O 操作，一次访问大量数据取代多次访问少量数据。

### 其它
1. 把运算代价高的结果缓存。