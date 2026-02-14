## SOLID Principle :
a solid principle refers to a set of five design principles that aim to make software systems more maintainable, flexible, and understandable.I have used it in my recent project

## 1.Single Responsibility Principle (SRP):
 A class should have only one reason to change, meaning it should have a single responsibility or purpose.

In my ASP.NET Core API project, I separated business logic from data access.

OrderService handled order operations.

OrderRepository handled database CRUD.

EmailNotificationService handled email sending.

✅ This kept classes focused and easy to test.
```C#
// Violation of SRP
public class order
{
    public string OrderId { get; set; }
public string Order{ get; set; }
    public void AddOrder() { /* Add order to  the database */ }
    public void EmailNotificationService () { /* Process payment */ }
}
```
//break this class into below to foll SRP
```C#
// Adhering to SRP
public class OrderService 
{
    public string OrderId { get; set; }
public string Order{ get; set; }
}

public class OrderRepository 
{
      public void AddOrder() { /* Add order to  the database */ }
//all crud operation
}
public class EmailNotificationService 
{
       public bool sendMail();
}
```
### 2.Open-Closed Principle (OCP):
 Software entities (classes, modules, functions) should be open for extension but closed for modification. This principle promotes the idea of designing code that can be easily extended without modifying existing code.
Example:
### Multiple payment methods (PayPal, Stripe, RazorPay…)

1️⃣ Create Common Interface
```c#
public interface IPaymentMethod
{
    string Name { get; }   // identify payment type
    void Pay(decimal amount);
}

```
2️⃣ Implement Different Payments
```c#
public class PayPalPayment : IPaymentMethod
{
    public string Name => "PayPal";

    public void Pay(decimal amount)
    {
        Console.WriteLine($"Paid {amount} using PayPal");
    }
}

public class StripePayment : IPaymentMethod
{
    public string Name => "Stripe";

    public void Pay(decimal amount)
    {
        Console.WriteLine($"Paid {amount} using Stripe");
    }
}

```
3️⃣ Register in Program.cs
```c#
builder.Services.AddScoped<IPaymentMethod, PayPalPayment>();
builder.Services.AddScoped<IPaymentMethod, StripePayment>();

```
4️⃣ Inject All Payments in Controller
```c#
[ApiController]
[Route("api/[controller]")]
public class PaymentController : ControllerBase
{
    private readonly IEnumerable<IPaymentMethod> _payments;

    public PaymentController(IEnumerable<IPaymentMethod> payments)
    {
        _payments = payments;
    }

    [HttpPost("paypal")]
    public IActionResult PayWithPayPal(decimal amount)
    {
        var payment = _payments.First(x => x.Name == "PayPal");
        payment.Pay(amount);
        return Ok("Paid with PayPal");
    }

    [HttpPost("stripe")]
    public IActionResult PayWithStripe(decimal amount)
    {
        var payment = _payments.First(x => x.Name == "Stripe");
        payment.Pay(amount);
        return Ok("Paid with Stripe");
    }
}

```
### 3.Liskov Substitution Principle (LSP):
This principle ensures that objects of a **base class can be replaced with objects of its derived class.** and it should not break functionality of any existing class.
We can use above multi payment method
❌ Example Where LSP Would Break

```c#
public class FreePayment : IPaymentMethod
{
  public void Pay(decimal amount)
    {
        throw new NotSupportedException();
    }
}

```
### 4. Interface Segregation Principle (ISP):
The ISP states that clients should not be forced to depend on interfaces they do not use. Here's an example:
❌ Bad Design (ISP Violation – Real Scenario)
```c#
public interface IEmployee
{
    void Work();
    void AttendMeeting();
    void GenerateReport();
}

```
```c#
public class Developer : IEmployee
{
    public void Work() { }

    public void AttendMeeting() { }

    public void GenerateReport()
    {
        throw new NotImplementedException(); // ❌ Problem
    }
}

```
### ✅ Correct Design (Follow ISP)

Break large interface into smaller ones:
```c#
public interface IWorker
{
    void Work();
}

public interface IMeetingParticipant
{
    void AttendMeeting();
}

public interface IReportGenerator
{
    void GenerateReport();
}

```
```c#
public class Developer : IWorker, IMeetingParticipant
{
    public void Work() { }

    public void AttendMeeting() { }
}

public class Manager : IWorker, IMeetingParticipant, IReportGenerator
{
    public void Work() { }

    public void AttendMeeting() { }

    public void GenerateReport() { }
}

```


5. Dependency Inversion Principle (DIP):
The DIP states that high-level modules should not depend on low-level modules. Both should depend on abstractions. Here's an example:
Example: 
❌ Bad Design (DIP Violation)
```c#
public class OrderService
{
    private EmailService _emailService = new EmailService();

    public void PlaceOrder()
    {
        _emailService.SendEmail();
    }
}

```
### ✅ Correct Design (Follow DIP)
Step 1: Create abstraction
```c#
public interface INotificationService
{
    void Send(string message);
}

```
**Step 2: Implementations**
```c#
public class EmailService : INotificationService
{
    public void Send(string message) { }
}

public class SmsService : INotificationService
{
    public void Send(string message) { }
}

```
Step 3: register in In Program.cs:
```c#
builder.Services.AddScoped<INotificationService, EmailService>();

```
Step 4: Inject dependency
```c#
public class OrderService
{
    private readonly INotificationService _notification;

    public OrderService(INotificationService notification)
    {
        _notification = notification;
    }

    public void PlaceOrder()
    {
        _notification.Send("Order placed");
    }
}

```
### 🚀 SOLID – Quick Revision Table
<html>
<body>

Principle | Full Form | Core Idea (1 Line) | Simple Project Example | Interview Keyword
-- | -- | -- | -- | --
S | Single Responsibility Principle | One class → One reason to change | OrderService handles order only, EmailService handles email only | Separation of concerns
O | Open/Closed Principle | Open for extension, closed for modification | Add RazorPayPayment without changing PaymentService | Extensibility
L | Liskov Substitution Principle | Child should replace parent without breaking behavior | StripePayment can replace IPaymentMethod | Polymorphism safety
I | Interface Segregation Principle | Don't force unused methods | Split IRepository into IReadRepository & IWriteRepository | Small interfaces
D | Dependency Inversion Principle | Depend on abstraction, not concrete class | OrderService depends on INotificationService | Loose coupling


</body>
</html>

### 30-Second Interview Version

SOLID is a set of 5 object-oriented principles that improve maintainability and scalability.
* SRP ensures one responsibility per class.
* OCP allows extension without modifying existing code.
* LSP ensures derived classes don’t break parent behavior.
* ISP promotes smaller, focused interfaces.
* DIP ensures high-level modules depend on abstractions, implemented using Dependency Injection.

### 🔥 Common Interview Trap

❓ Is DI part of SOLID?
👉 No. DI is a technique.
👉 It helps implement DIP.