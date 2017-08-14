### Java 部分
1. SparseArray 取代 HashMap。
2. 迭代中减少创建对象，递归算法优化。
3. 减少类型转换，尽量使用单一类型，保持类型一致。也有转换类型后带来性能提升的情况，见机行事。
4. Java 内存模型见[参考1]

### 从 UI 出发
1. ReleativeLayout 取代 LinearLayout。
2. manifest 里指定 Activity 的configChanges属性。
3. 用 ViewStub 推迟对象创建，详见[参考2]
4. 尽可能让布局“扁平”，用 merge 标签取代新的父 layout。
5. 两个分析布局的工具：Hierarchy Viewer 和 layoutopt。

### 线程改善
1. UI 线程不做文件和网络访问。
2. 开发时使用 strictMode 类检测。 
3. 一般来说，避免从不同的线程访问同一个对象。
4. 假设在 Activity 中创建一个新线程，线程内有该 Activity 的引用，一旦 Activity 被销毁且线程还在运行时，可能造成内存外泄，可在 Activity 的 onStop 或 onDestory 状态时调用线程的 cancel()。
5. 线程间通信见[参考3]

### SQLite 优化
1. 用 DatabaseUtils 类提升效能。
2. 减少 I/O 操作，一次访问大量数据取代多次访问少量数据。

### NDK 

### CPU 缓存
1. 处理大量数据时，尽可能用小的数据类型，比如 short 取代 int， 用 float 取代 double。
2. 顺序访问而不是随机访问，最大限度重用已在缓存重的数据。


### 其它
1. 把运算代价高的结果缓存。
2. 减少内存是大原则。
3. 用 DDMS 视图查看线程。
4. 用 TraceView 

[参考1]:<https://www.ibm.com/developerworks/cn/java/java-lo-concurrenthashmap/index.html>
[参考2]:<http://www.androidchina.net/2485.html>
[参考3]:<https://www.safaribooksonline.com/library/view/efficient-android-threading/9781449364120/ch04.html>