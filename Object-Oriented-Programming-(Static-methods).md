**3.Static Methods**

Sometimes, some code just doesn't being to an object. Perhaps you want to track something independent of an object (like statistics) or write some utilities that speed up your coding. For that, you need **static methods**.

Static methods allow you to put code which is distinct from the objects you create. Instead, the code or variables which are static are part of the class itself. 

Take the following Java code as an example:
```java
import java.util.concurrent.atomic.AtomicInteger;
public class StaticTest{
  public static void main(String[] args){
  System.out.println(Factory.nextId());
  }
}
public class Factory{
  private static AtomicInteger ai = new AtomicInteger(0);
  public static int nextId(){
    return ai.getAndIncrement();
  }
}
```