## Observer Design Pattern

1.The Observer Design Pattern in which an object maintains a list of its dependents and notifies them automatically whenever any state changes by calling one of their methods.

2.The Observer Design Pattern defines a one-to-many dependency between objects so that when one objects state changes, all its dependents are notified and updated automatically.

### Diagram of Observer Pattern

![alt text](https://gitlab.com/vr.srinidhi/retailplusrota/-/wikis/uploads/49e1fca1bd898c7784d2b20732ad0fb9/image.png)

1.`Subject` They are the publishers. When a change occurs to a subject it should notify all of its subscribers.

2.`Observers` They are the subscribers. They simply listen to the changes in the subjects.

### Example code

**Creating the Subject interface**

```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace ObserverPattern
{
        public interface ISubject
        {
            string RegisterObserver(IObserver observer);
            string RemoveObserver(IObserver observer);
            void NotifyObservers();
        }
}

```
**Creating Concrete Subject**
```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace ObserverPattern
{
        public class Subject : ISubject
        {
            private List<IObserver> observers = new List<IObserver>();
            private string Month { get; set; }
            private int SalaryInRs { get; set; }
            private string SalaryStatus { get; set; }

            public Subject(string month, int salaryInrs, string salarystatus)
            {
                   Month = month;
                  SalaryInRs = salaryInrs;
                  SalaryStatus = salarystatus;
            }

            public string getSalaryStatus()
            {
                return SalaryStatus;
            }

            public string setSalaryStatus(string salarystatus)
            {
                   this.SalaryStatus = salarystatus;
                    NotifyObservers();
                   return "Salary status changed";
            }

            public string RegisterObserver(IObserver observer)
            {
                Console.WriteLine("Employee Added : " + ((User)observer).UserName);
                observers.Add(observer);
            return "employee add successfuly";
            }

            public void AddObservers(IObserver observer)
            {
                observers.Add(observer);
            }

            public string RemoveObserver(IObserver observer)
            {
                observers.Remove(observer);
                return "Removed successfully"; 
            }

            public void NotifyObservers()
            {
                Console.WriteLine("\n Month: "+Month+"\n Rs: "+ SalaryInRs + "\n Salary Status:"+SalaryStatus +" \n So notifying all employees ");

                foreach (IObserver observer in observers)
                {
                    observer.update(SalaryStatus);
                }
            }
        }
}
```
**Creating Observer Interface**
```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace ObserverPattern
{

        public interface IObserver
        {
            string update(string availability);
        }
    
}
```

**Creating Concrete Observer**
```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace ObserverPattern
{ 
        public class User : IObserver
        {
            public string UserName { get; set; }

            public User(string userName, ISubject subject)
            {
                UserName = userName;
                subject.RegisterObserver(this);
            }

            public string update(string status)
            {
                Console.WriteLine("Hello " + UserName + ",your salary is " + status + " enjoy.");
                return "Updated sucess";
            }
        }
    
}
```
**Client code**

```csharp
using System;

namespace ObserverPattern
{

        class Program
        {
            static void Main(string[] args)
            {
                Subject april = new Subject("April", 10000, "Not Done");
                User user1 = new User("Lavanya", april);

                User user2 = new User("Tereena", april);

                User user3 = new User("Raju", april);

                Console.WriteLine("April Month current Salary status : " + april.getSalaryStatus());
                Console.WriteLine();

            
            april.setSalaryStatus("Done");

                Console.Read();
            }
        }
}

```
**Output**
![alt text](https://gitlab.com/vr.srinidhi/retailplusrota/-/wikis/uploads/835e6d3e3b0f644dfd127287e49601a6/image.png)
