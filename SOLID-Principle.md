## SOLID Principle :
a solid principle refers to the SOLID principles, a set of five design principles that aim to make software systems more maintainable, flexible, and understandable.

## 1.Single Responsibility Principle (SRP):
 A class should have only one reason to change, meaning it should have a single responsibility or purpose.
```C#
// Violation of SRP
public class Customer
{
    public string Name { get; set; }
    public void AddCustomer() { /* Add customer to  the database */ }
    public void ProcessPayment() { /* Process payment */ }
}
```
In this example, the Customer class handles both customer data management and payment processing. To adhere to SRP, we can split it into two classes:
```C#
// Adhering to SRP
public class Customer
{
    public string Name { get; set; }
}

public class PaymentProcessor
{
    public void ProcessPayment() { /* Process payment */ }
}
```
### 2.Open-Closed Principle (OCP):
 Software entities (classes, modules, functions) should be open for extension but closed for modification. This principle promotes the idea of designing code that can be easily extended without modifying existing code.

// Violation of OCP
public class Shape
{
    public virtual double CalculateArea() { return 0; }
}

public class Circle : Shape
{
    public double Radius { get; set; }
    public override double CalculateArea() { return Math.PI * Radius * Radius; }
}

public class Rectangle : Shape
{
    public double Width { get; set; }
    public double Height { get; set; }
    public override double CalculateArea() { return Width * Height; }
}
To adhere to OCP, we can introduce an abstraction (interface) and use it for extensions:
// Adhering to OCP
public interface IShape
{
    double CalculateArea();
}

public class Circle : IShape
{
    public double Radius { get; set; }
    public double CalculateArea() { return Math.PI * Radius * Radius; }
}

public class Rectangle : IShape
{
    public double Width { get; set; }
    public double Height { get; set; }
    public double CalculateArea() { return Width * Height; }
}

### 3.Liskov Substitution Principle (LSP):
This principle ensures that objects of a base class can be replaced with objects of its derived class. and it should not break functionality of any existing class.
Why we use this: It example simply look like simple inheritance so why we use this.
=> if a class have current relationship this is not violated.** So this principle make sure that base class all functions are implemented on derived class**
Example 
if a class  taking object of base class so when we replace this object the derive class object then the function functionality should not break.
public class Bird
{
    public virtual void Fly()
    {
        Console.WriteLine("A bird can fly.");
    }
}

public class Ostrich : Bird
{
    public override void Fly()
    {
        Console.WriteLine("An ostrich cannot fly.");
    }
}
In this case, the Ostrich class violates the Liskov Substitution Principle because it doesn't behave like a typical bird. It would be better to create a separate class for flightless birds or adjust the design.

4. Interface Segregation Principle (ISP):

The ISP states that clients should not be forced to depend on interfaces they do not use. Here's an example:


// Violation of ISP
public interface IWorker
{
    void Work();
    void Eat();
}

public class Manager : IWorker
{
    public void Work() { /* Managing tasks */ }
    public void Eat() { /* Having lunch */ }
}

public class Programmer : IWorker
{
    public void Work() { /* Writing code */ }
    public void Eat() { /* Having lunch */ }
}
In this case, both Manager and Programmer are forced to implement the Eat method, even though it's not relevant to their roles. To adhere to ISP, we can split the interface:

// Adhering to ISP
public interface IWorker
{
    void Work();
}

public interface IEater
{
    void Eat();
}

public class Manager : IWorker, IEater
{
    public void Work() { /* Managing tasks */ }
    public void Eat() { /* Having lunch */ }
}

public class Programmer : IWorker
{
    public void Work() { /* Writing code */ }
}
Now, each class implements only the methods relevant to its role.

5. Dependency Inversion Principle (DIP):

The DIP states that high-level modules should not depend on low-level modules. Both should depend on abstractions. Here's an example:

// Violation of DIP
public class LightBulb
{
    public void TurnOn() { /* Turn on the light bulb */ }
}

public class Switch
{
    private LightBulb bulb = new LightBulb();
    
    public void Flip() { bulb.TurnOn(); }
}
In this case, the Switch class depends directly on the LightBulb class. To adhere to DIP, we can introduce an abstraction:

// Adhering to DIP
public interface ISwitchable
{
    void TurnOn();
}

public class LightBulb : ISwitchable
{
    public void TurnOn() { /* Turn on the light bulb */ }
}

public class Switch
{
    private ISwitchable device;

    public Switch(ISwitchable device)
    {
        this.device = device;
    }

    public void Flip()
    {
        device.TurnOn();
    }
}
