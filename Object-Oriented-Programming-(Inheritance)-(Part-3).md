# 5.Inheritance (Part 3)
If you have not, please read [the previous part](https://github.com/spc-comp-soc/spc-cs-db/wiki/Object-Oriented-Programming-(Inheritance)-(Part-2)) first.

Sometimes, it may not make sense to have a block of code in the superclass. Take for example:
```java
public class Shape{
  public void draw(){
  }
}
```
There is no possible reasonable code to handle a call to new Shape().draw(), as we don't know what the shape the subclass is going to be!
To solve this, the ```abstract``` keyword is introduced. It marks a method as abstract and needs to be overriden by subclasses. To prevent people from making ```Shape```s that have no actual draw method, the class can be marked abstract as well.
So, we have the following:
```java
public abstract class Shape{
  public abstract void draw();
}
public class Circle extends Shape{
  @Override
  public void draw(){
    Window.drawLine(0,0);
    //etc...
  }
}
```
Circle extends Shape, and Circle objects can be drawn.

You may ask, what is the use of this? It merely adds some more complexity...

If you have this question, read [this](https://github.com/spc-comp-soc/spc-cs-db/wiki/Object-Oriented-Programming-(Polymorphism)).