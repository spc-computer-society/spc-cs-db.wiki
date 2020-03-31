# 4.Inheritance
When you look up object-oriented programming, you often come across this term ```inheritance```. Inheritance is a way to facilitate code reuse. No one wants to write the same code many times, and inheritance reduces repeated code by allowing classes to ```extend``` a class. By extending a class,the extending class gets all the methods and properties/fields of the class being extended. This allows code written in another related class to be reused, i.e. inherited. The class being extended is the **superclass**, and the class extending is the **subclass**.

Lets see the following code example (in Java): 
```java
public class Phone{
  public void call(int number){
    if(!PhoneNumber.isValid(number)){
      return;
    }
    Dispatch.sendCall(number);
  }
}
public class GamingPhone extends Phone{
  public void playGame(String name){
    App.tryUse(name);
  }
}
```