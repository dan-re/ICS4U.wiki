# Abstract Data Classes

## Definition
An abstract data class is used to define a new datatype which can be used in a program. Its function is to abstract the code of a program, so that only relevant information is shown to the user, and this class is only interacted with programmer’s defined methods. 

Here is an example of an abstract class.

    Abstract class Bike {
      abstract void run();  
    }

    Class Honda4 extends Bike {
      void run() {
        System.out.println("running safely");
      }

      public static void main(String args[]) {
        Bike obj = new Honda4();
        obj.run();
      }
    }

Notice that the abstract class Bike and its method both have the keyword “abstract” before them. The abstract method is also redefined when being called in another class. 

## Encapsulation
Encapsulation is used to restrict access to fields and methods to only what the programmer allows. In Java, there are three levels of access as follow:

* public - visible to the world
* protected - visible within the class and its derived classes
* private - visible within the class only

If the access level is omitted, the field or variable is public by default.

## Fields
A field contain data, either it is primitive or abstract. By encapsulation, fields are always private and protected.

Example:

    Public class Bus {
      // Fields
      Private int numberOfWheels;
      Private int age;
      Private String color;
    }

## Accessor and Mutator Methods
Referred to as “getter” and “setter” methods, these methods provide access to the fields. The programmer may use these methods to see or change the value of the fields.

* Getter methods return a copy of the value in the desired fields.
* Setter methods do not return anything, but update the fields with new parameters passed to them.

Example:

    public class Student{
      // Field
      String name;

      // Constructor
      Student (String n) {
        this.name = n;
      }

      // Getter method
      public String getName() {
        return this.name;
      }

      // Setter method
      public void setName(String newName) {
        this.name = newName;
      }
    }

## Other Method
Multiple objects may interact with each other. To achieve this, a method is required to pass objects from other classes as parameters.

Here is an example from a code snippet.

    // Passing another class’s instances as parameters.
    public void createSnow(Block a, Block b, Block c) {
      a.description += " and snow";
      b.description += " and snow";
      c.description += " and snow";
    }

## Static Method
Static method can be called by referencing a class, rather than by an instance of a class. It is mainly used as utility methods, like the swap method we see on our bubble sort, selection sort,… pages.

Example:

    public class SwitchPos {

      // Static method
      private static void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
      }
    }

    public class Main {
      public static void main(String[] args) {
        int[] data = {1, 2, 3};
        SwitchPos.swap(data, 1, 2);  // The static method is called by referencing a class, not an instance or object.
      }
    }