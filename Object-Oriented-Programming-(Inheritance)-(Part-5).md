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

How about a Car? Should it extend ```Wheel```, ```Accelerator``` and ```FuelTank```? Since it is none of the above, we cannot use inheritance. To solve this problem, we must instead use a technique known as **composition**. Composition sets the classes you want to extend initially as the properties of that class. You can then use these properties to do what you want to do.
```java
public class Car{
  private Wheel wheel;
  private Accelerator accel;
  private FuelTank ft;
  public void refill(int amount){
    ft.refill(amounr);
  }
  //snip remaining...
}
```
Unlike inheritance, composition shows a **has-a** relationship. A car **has a** wheel (probably more than one, but oh well), a fuel Tank and many other components, but a car **is not a** wheel, or a fuel tank.