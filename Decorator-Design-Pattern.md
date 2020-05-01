1.The Decorator Design Pattern allows us to dynamically add new functionalities to an existing object without altering or modifying its  structure.
 
2.This design pattern acts as a wrapper to the existing class.

3.Decorator design pattern adds additional functionalities to the object by wrapping it.

4.The Decorator Design Pattern provides an alternative approach to inheritance for modifying the behavior of an object. When we use inheritance to extend the behavior of a class, then this takes place at compile time.

**UML Diagram of Decorator Design Pattern**
![alt text](https://gitlab.com/vr.srinidhi/retailplusrota/-/wikis/uploads/fb5229168f42633d3e05cd75b33cb093/image.png)

`Component:` This interface contains members that are going to be implemented by the concrete component classes and decorator classes.

`ConcreteComponent:` This class simply implements the Component interface.

`Decorator:` This class implements the Component interface and contains a reference to a component instance. This class also acts as the base class for all decorators. The decorator is essentially wrapping the Component.

`ConcreteDecoratorA / ConcreteDecoratorB:` These are concrete classes and inherited from the Decorator abstract class. This class adds the additional responsibility to the original component.



### Example Code

**Creating the Car interface**

```csharp
 namespace DecoratorDesignPattern
{
    public interface ICar
    {
        ICar ManufactureCar();
    }
}
```
**Creating Concrete Car**

```csharp
using System;
namespace DecoratorDesignPattern
{
    public class BMWCar : ICar
    {
        private string CarName = "BMW";
        public string CarBody { get; set; }
        public string CarDoor { get; set; }
        public string CarWheels { get; set; }
        public string CarGlass { get; set; }
        public string Engine { get; set; }

        public override string ToString()
        {
            return "\n CarName=" + CarName + "\n CarBody=" + CarBody + "\n CarDoor=" + CarDoor + "\n CarWheels="
                            + CarWheels + "\n CarGlass=" + CarGlass + "\n Engine=" + Engine ;
        }

        public ICar ManufactureCar()
        {
            CarBody = "carbon fiber material";
            CarDoor = "4 car doors";
            CarWheels ="4 MRF wheels";
            CarGlass = "6 car glasses";
            return this;
        }
    }
}
```
**Creating Car Decorator**
```csharp
namespace DecoratorDesignPattern
{
    public abstract class CarDecorator : ICar
    {
        protected ICar car;
        public CarDecorator(ICar car)
        {
            this.car = car;
        }

        public virtual ICar ManufactureCar()
        {
            return car.ManufactureCar();
        }
    }
}
```
**Creating Diesel Car Decorator**
```charp
using System;
namespace DecoratorDesignPattern
{
    public class DieselCarDecorator : CarDecorator
    {
        public DieselCarDecorator(ICar car) : base(car)
        {
        }

        public override ICar ManufactureCar()
        {
            car.ManufactureCar();
            AddEngine(car);
            return car;
        }

        public void AddEngine(ICar car)
        {
            if (car is BMWCar)
            {
                BMWCar BMWCar = (BMWCar)car;
                BMWCar.Engine = "Diesel Engine";
                Console.WriteLine("DieselCarDecorator added Diesel Engine to the Car : " + car);
            }
        }
    }
}
```
**Client code**
```csharp
using System;
namespace DecoratorDesignPattern
{
    class Program
    {
        static void Main(string[] args)
        {
            ICar bmwCar1 = new BMWCar();
            bmwCar1.ManufactureCar();
            Console.WriteLine(bmwCar1 + "\n");

            DieselCarDecorator carWithDieselEngine = new DieselCarDecorator(bmwCar1);
            carWithDieselEngine.ManufactureCar();

            Console.WriteLine();

            ICar bmwCar2 = new BMWCar();

            PetrolCarDecorator carWithPetrolEngine = new PetrolCarDecorator(bmwCar2);
            carWithPetrolEngine.ManufactureCar();

            Console.ReadKey();
        }
    }
}
```
**OutPut**

![alt text](https://gitlab.com/vr.srinidhi/retailplusrota/-/wikis/uploads/c3f362a785677a3372a59e18c9965b9b/image.png)