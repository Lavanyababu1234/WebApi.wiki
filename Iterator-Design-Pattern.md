## Iterator Design Pattern
 1.The Iterator Design Pattern falls under the category of Behavioral Design Pattern.Iterator Design Pattern allows sequential access of elements without exposing the inside logic.
 
 2.In this Pattern will traverse a container and access the elements of the container.
 
 3.The main use of the Iterator design pattern is to access the elements of a collection in a sequential   manner.
 
 4.We use iterators quite frequently in our daily life. For example remote control of the TV. Any remote control that we use, just pick up the TV remote control and start pressing Up and Down or Forward and Back keys to iterate through the channels.
 
 **UML Diagram Of Iterator Pattern**
 
 ![alt text](https://www.dofactory.com/images/diagrams/net/iterator.gif)
 
 **Example Code**
 
 **Create the collection item**
 ```csharp
 using System;
using System.Collections.Generic;
using System.Text;

namespace IteratorPattern
{
       public class Elempoyee
        {
            public int ID { get; set; }
            public string Name { get; set; }
            public Elempoyee(string name, int id)
            {
                Name = name;
                ID = id;
            }
        }
}
```
**Creating Iterator**
```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace IteratorPattern
{
      public class Iterator 
        {
            private ConcreteCollection collection;
            private int current = 0;
            private int step = 1;

            // Constructor
            public Iterator(ConcreteCollection collection)
            {
                this.collection = collection;
            }

            // Gets first item
            public Elempoyee First()
            {
                current = 0;
                return collection.GetEmployee(current);
            }

            // Gets next item
            public Elempoyee Next()
            {
                current += step;
                if (!IsCompleted)
                {
                    return collection.GetEmployee(current);
                }
                else
                {
                    return null;
                }
            }

            // Check whether iteration is complete
            public bool IsCompleted
            {
                get { return current >= collection.Count; }
            }
        }
}
```
**Creating ConcreteCollection**
```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace IteratorPattern
{
       public class ConcreteCollection 
        {
            private List<Elempoyee> listEmployees = new List<Elempoyee>();

            //Create Iterator
            public Iterator CreateIterator()
            {
                return new Iterator(this);
            }

            // Gets item count
            public int Count
            {
                get { return listEmployees.Count; }
            }

            //Add items to the collection
            public void AddEmployee(Elempoyee employee)
            {
                listEmployees.Add(employee);
            }

            //Get item from collection
            public Elempoyee GetEmployee(int IndexPosition)
            {
                return listEmployees[IndexPosition];
            }
        }
}
```
**Client Code** 
```csharp
using System;

namespace IteratorPattern
{
        public class Program
        {
            static void Main()
            {
                // Build a collection
                ConcreteCollection collection = new ConcreteCollection();

                collection.AddEmployee(new Elempoyee("Lavanya", 100));
                collection.AddEmployee(new Elempoyee("Tereena", 101));
                collection.AddEmployee(new Elempoyee("Raju", 102));
                collection.AddEmployee(new Elempoyee("Karan", 103));
                collection.AddEmployee(new Elempoyee("Shashank", 104));

                // Create iterator
                Iterator iterator = collection.CreateIterator();

                //looping iterator      
                Console.WriteLine("Iterating over collection:");

                for (Elempoyee emp = iterator.First(); !iterator.IsCompleted; emp = iterator.Next())
                {
                    Console.WriteLine("ID:"+emp.ID + " Name:"+emp.Name);
                }
                Console.Read();
            }
        }
}
```

**OutPut**

![alt text](https://raw.githubusercontent.com/Lavanyababu1234/Calculator/master/Screenshot%20(41).png)
