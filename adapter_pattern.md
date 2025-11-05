# Adapter Pattern

## Class Diagram

```plantuml
@startuml
class Target {
    + request()
}

class Adaptee {
    + specificRequest()
}

class Adapter {
    - adaptee: Adaptee
    + request()
}

Target <|-- Adapter
Adapter --> Adaptee : uses

note right of Adapter::request
    adaptee.specificRequest()
end note

@enduml
```

## Description
The Adapter pattern converts the interface of a class into another interface clients expect. It lets classes work together that couldn't otherwise because of incompatible interfaces.

## Participants
- **Target**: Defines the domain-specific interface that Client uses
- **Adapter**: Adapts the interface of Adaptee to the Target interface
- **Adaptee**: Defines an existing interface that needs adapting
