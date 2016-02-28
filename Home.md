 
**** what is class in java? ****
class is template for creating different objects which defines its properties and behavior.java class object exist the properties and behavior define by its class.a class can contain fields and method to describe the behavior of an object.

Methods are nothing but members of a class that provide a service for an object or perform some business logic. Java fields and member functions names are case sensitive. Current states of a class’s corresponding object are stored in the object’s instance variables. Methods define the operations that can be performed in java programming.

what is difference between local and class variable?
class variable created when the program start and sdertroy when program stop. local variable created when constructor is entered and destroy when exist. local variable are visible only in the method constructor in which they are declared.acces modifire canont used whit local class variable.all local variable are effectively private to the book in which they are declared. No part of the program outside of the method / block can see them. A special case is that local variables declared in the initializer part of a for statement have a scope of the for statement. Same as instance variable, but are often declared public to make constants available to users of the class. locla varible Declare before use anywhere in a method or block. class variable Declare anywhere at class level with static.

what is getter and setter?
'getters' is a term for a method that gets the value of a variable. a setter sets the value. That's really all there is to it. Of course we can write applications without them, but you may not want to. The idea is that you don't want all your variables to be public, because then anyone can update them without you knowing. getters and setters are used to control access.

what is access modifiers?
Java provides a number of access modifiers to set access levels for classes, variables, methods and constructors. The three access levels are: 1.public 2.private 3.protected explain it.

publice
A class, method, constructor, interface etc declared public can be accessed from any other class. Therefore fields, methods, blocks declared inside a public class can be accessed from any class belonging to the Java Universe.

However if the public class we are trying to access is in a different package, then the public class still need to be imported.

private
Methods, Variables and Constructors that are declared private can only be accessed within the declared class itself. Private access modifier is the most restrictive access level. Class and interfaces cannot be private. Variables that are declared private can be accessed outside the class if public getter methods are present in the class. Using the private modifier is the main way that an object encapsulates itself and hide data from the outside world.

what is constructor?
A constructor is a bit of code that allows you to create objects from a class. You call the constructor by using the keyword new, followed by the name of the class, followed by any necessary parameters. For example, if you have a Dog class, you can create new objects of this type by saying new Dog().