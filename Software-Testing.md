# Software Testing

## Definition
Software testing is a process to check if a program is being written correctly and whether it will product the correct outputs or not. It can help identify and fix bugs quickly, speed up the process of making a program, and ensure that errors will not make it to the final product. 

## JUnit
JUnit is a tool that is used to check if a method of a class is functioning properly when writing a program. “Assertion” methods are used in this process to compare the output of a method with an expected result.

Example:

    public class Validator {
      protected int num;
      Validator (int n){
	this.num = n;
      }

      public boolean isEven (){
	return this.num % 2 == 0;
      }

      public boolean isDivisible (int x){
	return this.num % x == 0;
      }
    }

    // JUnit test class
    public class ValidatorTest {

      Validator v;

      @Before public void setUp() {
        this.v = new Validator(330);             // Set the tested value to be 330
      }

      @Test 
      public void evenTest() {
        Assert.assertTrue(v.isEven());           // Check if the isEven() method actually works properly
      }
   
      @Test 
      public void divisibilityTest() {
        Assert.assertTrue(v.isDivisible(30));    // Check if the isDivisible() method actually works properly
      }
    }

## Assertions
Assertions are statements that evaluate true or false based on the comparison between the output of the method that is being tested, and the expected result. Click [here](https://junit.org/junit4/javadoc/4.8/org/junit/Assert.html) to find many different types of assertions that can be made