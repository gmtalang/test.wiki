* public class Result<DATA_TYPE> {
*      private int code;
*     private String message;
*      private DATA_TYPE data;
* }

* 要明白什么是类型擦除
* 问题：当声明为泛型，对已经实例化的对象，它的类型是确定的不能更改够则编译器会报错
* 如下案例：
public class Cache<T> {
    T value;

    public Object getValue() {
        return value;
    }

    public void setValue(T value) {
        this.value = value;
    }

}
![](http://img.blog.csdn.net/20170805221820697?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvYnJpYmx1ZQ==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)