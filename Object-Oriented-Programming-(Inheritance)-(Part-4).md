# 5. Inheritance (Part 4)

If you have not, please read [the previous part](https://github.com/spc-comp-soc/spc-cs-db/wiki/Object-Oriented-Programming-(Inheritance)-(Part-3)) first.

There are several problems that may arise from inheritance, and one of the most famous is the Diamond problem. The diamond problem is a problem which arises from ambiguity. Consider the following:
```java
public class A{
  public abstract int a();
}
public class B extends A{
  @Override
  public int a(){
    return 1;
  }
}
public class C extends A{
  @Override
  public int a(){
    return 2;
  }
}
public class D extends B,C{
}
```
What does new D().a() output?

Most likely, the answer will not be the one you expect, even for different programming languages. Therefore, some languages have disabled inheriting from multiple classes, or so-called multiple inheritance. 

To replace this feature, some languages have introduced a construct call an **interface**. An interface usually only contains abstract methods