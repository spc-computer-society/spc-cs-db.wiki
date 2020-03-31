# 8. Inheritance (Part 5)
If you have not, please read [the previous part](https://github.com/spc-comp-soc/spc-cs-db/wiki/Object-Oriented-Programming-(Inheritance)-(Part-4)) first.

Although inheritance as a technique is good for code reuse, using inheritance too much or without thinking through does lead to problems. Consider the following:
```java
public class Pot{
  public void heat(Liquid l,double temperature,double time){
    l.increaseTemp(temperature,time);
  }
  public void cookFood(List<Food> f){
    Cooking.cook(this,f);
  }
}
public class MilkWarmer extends Pot{
  //Snip other methods that MilkWarmer has
}
```
This may seem reasonable at first, but it has problems. What happens when we try to do a ```new MilkWarmer().cook(Collections.of(new Food("Squid")))``` ? Clearly, a milk warmer cannot cook squid. As a MilkWarmer **is not a** pot, we should not use inheritance for this.


