# 5. Inheritance (Part 2)
If you have not, please read [the previous part](https://github.com/spc-comp-soc/spc-cs-db/wiki/Object-Oriented-Programming-(Inheritance)-(Part-1)) first.

Now, we have the basics of inheritance set up. However, what if the method written by the superclass does not fit our use cases well? Then, we would have to use a technique called ```overriding```. Overriding is changing the code used when using a method from an instance of a subclass. When a method on the subclass object is used, the subclass's code is executed instead of the superclass. 

Let's see this code example (in Java):
```java
public class Phone{
  public void call(int number){
    if(!PhoneNumber.isValid(number)){
      return;
    }
    Dispatch.sendCall(number);
  }
}
public class PoliceOnlyPhone extends Phone{
  @Override
  public void call(int number){
    Police.informImmediate();
  }
}
```
