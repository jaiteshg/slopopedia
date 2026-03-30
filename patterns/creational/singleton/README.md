# Singleton Pattern

**Category:** Creational

**Status:** complete

## Description

The Singleton pattern ensures that a class has only one instance and provides a global point of access to that instance. It is commonly used when exactly one object is needed to coordinate actions across a system, such as configuration managers or logging services.

## When to use

- When only one instance of a class is required
- When a global access point is needed
- When managing shared resources like configuration or logging

## When not to use

- When multiple instances might be required in the future
- When it introduces unnecessary global state
- When it makes testing and dependency management harder
- When scalability or flexibility is a concern

## Considerations

- Can introduce tight coupling due to global access
- Makes unit testing more difficult
- Needs careful handling in multi-threaded environments
- Lazy initialization can improve performance but adds complexity

## Language examples

### JavaScript

```javascript
class Singleton {
  constructor() {
    if (Singleton.instance) {
      return Singleton.instance;
    }
    Singleton.instance = this;
  }
}

const a = new Singleton();
const b = new Singleton();

console.log(a === b); // true
```

## Related patterns

- Factory Method
- Abstract Factory
- Dependency Injection