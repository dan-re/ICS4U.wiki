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