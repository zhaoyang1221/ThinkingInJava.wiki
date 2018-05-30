## 已知的RTTI形式主要有三种
1. 传统的类型转换，如（shape）。如果执行了一个错误的类型转换，则会抛出ClassCastException。
2. 代表对象类型的Class对象。通过查询Class对象来获取运行时的类型信息。
3. 关键字instanceof，返回一个布尔值，判断对象是否是一个特定类型的实例。
