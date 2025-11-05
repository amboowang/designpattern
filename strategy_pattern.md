# Strategy Pattern

- A set/family of algotithms/behaviories that can be dynamically changed during runtime.
- Use composite instead of inheritence.

```mermaid
classDiagram
    class IStrategy{
        <<interface>>
        + run()
    }

    IStrategy <|-- ConcreteStrategyA
    IStrategy <|-- ConcreteStrategyB

    class Client{
        IStrategy strategy;
        + execute（）
        + setStrategy()
    }

    Client --> IStrategy

```