**2.Classes**

Classes are, in essence ,a blueprint which allows something to be built. 

Take a look at the following Java example:
```java
package spc.compsoc.example;

public class Car{
  private String name;
  private String colour;
  public Car(String name,String colour){
    this.name = name;
    this.colour = colour;
  }
  public String getName(){
    return name;
  }
  public String getColour(){
    return colour;
  }
}
```
This ```Car``` class contains two things, a name and a colour. These are called the **properties** or the **attributes** of the class. The class also contains two functions which allow you to get the name and the colour respectively, and these are called the **methods** of a class.