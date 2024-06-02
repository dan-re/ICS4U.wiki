# Subclasses and Inheritance

## Definition
A class can inherit every field and method that is written in another class. This type of class is called subclass, and the class that it inherits from is called super class. 

Example:

    // Super class
    public class Block {

      // Fields that are going to be inherited
      protected int temperature;
      protected int wind;
      protected String description;

      // Constructor of the super class
      Block (int t, int w, String s) {
        this.temperature = t;
        this.wind = w;
        this.description = s;
      }

      // Method that is going to be inherited
      public int getTemp() {
        return this.temperature;
      }
    }

    // Subclass
    public class WaterBlock extends Block {

      // Additional field of the subclass
      protected int humidity;

      // Constructor of the subclass
      WaterBlock(int t, int w, String s, int h) {
        super(t, w, s);
        this.humidity = h;
      }
    }

## Notice
To create a subclass:
* The “extends” keyword must accompany the subclass’s class definition
* The “super” keyword must be used to call any methods from the super class. 