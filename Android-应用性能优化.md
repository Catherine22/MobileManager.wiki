### Java 部分
1. SparseArray 取代 HashMap。
2. 迭代中减少创建对象，递归算法优化。
3. 减少类型转换，尽量使用单一类型，保持类型一致。也有转换类型后带来性能提升的情况，见机行事。

### 从 UI 出发
1. ReleativeLayout 取代 LinearLayout。
2. manifest 里指定 Activity 的configChanges属性。
3. 用 ViewStub 推迟对象创建。 [参考1]

### 线程改善
1. UI 线程不做文件和网络访问。
2. 开发时使用 strictMode 类检测。 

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

[参考1]:<http://www.androidchina.net/2485.html>