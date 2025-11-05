# Design Patten Study


## Creator Pattern

Decouple the object creation from the implementation details.

### Simple Factory

```plantuml
@startuml
' class Client
class SimpleFactory {
  {static} createProduct(type t): Product
}

interface Product {
  use()
}

Product <|.. ProductA
Product <|.. ProductB


SimpleFactory --> ProductA: create
SimpleFactory --> ProductB: create
' Client -> SimpleFactory: createProduct
' Client -> Product: use

@enduml
```

- A concrete class responsible create all products. The class need be modified when increase new product.
- The objects created usually are different subclass from a common parent. So the patten foucs on creating multiple variants of single type.
- Violates the Open/Close principle.
- It's possible to create all objects using a big factory class, but it's not simple factory pattern.

### Factory Method

```plantuml
@startuml

interface Product {
  use()
}

Product <|.. ProductA
Product <|.. ProductB

interface Factory {
  createProduct()
}

Factory <|.. ConcreteFactoryA
Factory <|.. ConcreteFactoryB

ConcreteFactoryA --> ProductA: create
ConcreteFactoryB --> ProductB: create
' Client -> SimpleFactory: createProduct
' Client -> Product: use

@enduml
```

- create variant objects of single type that inhierit from same parent.
- Easy to create new product by create new concrete factory without modifying existed factory class, adhering to the Open/Close principle
- The client still depend on the concrete factory class.

```// Client code
Factory factory = new ConcreteFactoryA();
Product product = factory.createProduct();
product.use();

```

### Abstract Factory

```plantuml
@startuml

interface ProductA {
  use()
}

interface ProductB {
  use()
}

interface Factory {
  createProductA()
  createProductB()
}

ProductA <|.. FamilyAProductA
ProductB <|.. FamilyAProductB

ProductA <|.. FamilyBProductA
ProductB <|.. FamilyBProductB

Factory <|.. ConcreteFamilyFactoryA
Factory <|.. ConcreteFamilyFactoryB

ConcreteFamilyFactoryA --> FamilyAProductA: create
ConcreteFamilyFactoryA --> FamilyAProductB: create

ConcreteFamilyFactoryB --> FamilyBProductA: create
ConcreteFamilyFactoryB --> FamilyBProductB: create
' Client -> SimpleFactory: createProduct
' Client -> Product: use

@enduml
```

- Create a group of product (related type) with that factory
- Concrete factory implementation from abstract interaface/class
- Only pros in complex system

#### Real Practice

- In RSC, it use factory to create task group and callable instance, but it just Simple Factory.

### Adapter

```plantuml
@startuml

class Client
class Adapter {
  - adaptee: Adaptee
  + request()
}

class Adaptee {
  specialRequest()
}

Adapter --> Adaptee: wrapper
Client --> Adapter:call request

note right of  Adapter::request
  Adaptee.specialRequest()
end note
@enduml
```

```plantuml
@startuml

interface Shape {
  + display()
}

class Line {
  + display()
}

class Circle {
  - circlexx: CircleXX
  + display()
}

class CircleXX {
  + displayIt()
}

Shape <|-- Line 
Shape <|-- Circle
Circle --> CircleXX

@enduml
```

Notes:
- Solve the incompitibale interface problem
- A real example would be the cloud sdk which adapting AWS SDK and AliCloud SDK to a common SDK

### Facade Pattern

```plantuml
@startuml

class Facade {
  - complexTarget: ComplexTarget
  + simpleInterface()
}

class ComplexTarget {
  + complexInterface
}

Facade --> ComplexTarget

@enduml
```

Notes:

- Provide new simple interface against the existing complicated system/interface
