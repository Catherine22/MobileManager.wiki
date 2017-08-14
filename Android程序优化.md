### Java 部分
1. SparseArray 取代 HashMap。
2. 减少创建对象，递归算法优化。

### 从 UI 出发
1. ReleativeLayout 取代 LinearLayout。
2. manifest 里指定 Activity 的configChanges属性。
3. 用 viewStub 推迟对象创建。

### 线程改善
1. UI 线程不做文件和网络访问。
2. 开发时使用 strictMode 类检测。