* public class Result<DATA_TYPE> {
*      private int code;
*     private String message;
*      private DATA_TYPE data;
* }

* 要明白什么是类型擦除？泛型只存在于代码的编译阶段，在进入jvm之前会被擦除
* 问题：当声明为泛型，对已经实例化的对象，它的类型是确定的不能更改够则编译器会报错
* 如下案例：
* public class Cache<T> {
*     T value;

*     public Object getValue() {
*         return value;
*     }

*     public void setValue(T value) {
*         this.value = value;
*     }

* }
![](http://img.blog.csdn.net/20170805221820697?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvYnJpYmx1ZQ==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

如下案例查找一下问题
* class Base{}

* class Sub extends Base{}

* Sub sub = new Sub();
* Base base = sub; 
* 上面代码显示，Base 是 Sub 的父类，它们之间是继承关系，所以 Sub 的实例可以给一个 Base 引用赋值，那么
* List<Sub> lsub = new ArrayList<>();
* List<Base> lbase = lsub;

* 最后一行代码成立吗？编译会通过吗？
* 答案是否定的。
编译器不会让它通过的。Sub 是 Base 的子类，不代表 List<Sub> 和 List<Base> 有继承关系。

* 但是，在现实编码中，确实有这样的需求，希望泛型能够处理某一范围内的数据类型，比如某个类和它的子类，对此 Java 引入了通配符这个概念。
* 所以，通配符的出现是为了指定泛型中的类型范围。
* 通配符有 3 种形式。
* <?> 被称作无限定的通配符。
* <? extends T> 被称作有上限的通配符。
* <? super T> 被称作有下限的通配符。

* 结论：类型擦除的时候，如果T没有指定的上限，那么擦除后的类型为基类Object；如果T指定的有上限，那么类型擦除后就是该上限的类型