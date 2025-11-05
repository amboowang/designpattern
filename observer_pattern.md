# Observer Pattern

Producer/consumer pattern. 
The observer can register it's callback with the producer, or in other words, subscribe the event from producer. So when the producer's state changed, it will call these callback to notified the observers.

```mermaid
classDiagram
    direction LR
    class Producer {
        -IObserver[] observers
        +register(oberver: IIObserver)
        +unregister(oberver: IIObserver)
        +notifyObservers()
    }

    class IObserver{
        <<interface>>
        +notify()
    }

    class Observer{
        -Producer producer
        + notify()
    }

    IObserver <|-- Observer

    Producer o-- IObserver
    Observer ..> Producer : register/unregister


```