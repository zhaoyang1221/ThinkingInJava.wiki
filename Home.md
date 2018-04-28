# 阅读笔记
## 适配器模式

**定义**  
定义一个包装类，用于包装不兼容接口的类

**解决的问题**  
原本由于接口不兼容而不能一起工作的那些类可以在一起工作

**举例**  
![](http://on-img.com/chart_image/5ae3e976e4b039625af4972e.png)

**说明**
包装类通过组合或者继承的方式包装源类（StringChanger）并实现Processor接口，使得Processor中的process方法能够调用StringChanger中的change方法。原本不能一起工作的接口和源类能够通过包装类来一起工作。