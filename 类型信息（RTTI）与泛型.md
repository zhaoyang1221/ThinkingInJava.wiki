## 已知的RTTI形式主要有三种
1. 传统的类型转换，如（shape）。如果执行了一个错误的类型转换，则会抛出ClassCastException。
2. 代表对象类型的Class对象。通过查询Class对象来获取运行时的类型信息。
3. 关键字instanceof，返回一个布尔值，判断对象是否是一个特定类型的实例。

## 泛型通配符
1. **extends**通配符，例如Holder<? extends Fruit>。表示Holder中可以放入Fruit或其子类，比如Apple。在Holder类中放入Apple后，如果在放入Orange，会导致运行时异常。因为此时Holder<Apple>只能处理Apple或者其子类。但是由于Orange也是一种Fruit，所以不会产生编译错误，但是会导致运行时异常。所以，在extends通配符中。set()方法是不允许的。由于知道对象至少是Fruit，get()都是允许的。可以理解为extends用来限定返回类型。
2. **super**通配符，例如Holder<? super Fruit>。它与extends相反，set()都是允许的，而不允许get()。用来限定传入类型。