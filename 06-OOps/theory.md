# Object-Oriented Programming (OOPs) — Theory

Core concepts: **Class/Object → Encapsulation → Abstraction → Inheritance → Polymorphism**

---

## 0. Python keywords/building blocks you'll see everywhere

Before the concepts themselves, here's what each recurring piece of syntax actually does. These aren't tied to one specific OOP concept — they show up in almost every example below.

### `class`
- Keyword that starts a class definition (the blueprint itself).
```python
class Car:
    ...
```

### `__init__`
- A special method (Python calls these "dunder" methods, short for double-underscore) that runs **automatically** the moment an object is created from the class.
- It's where you set up the object's starting attributes (its data).
- You never call `__init__` yourself directly — Python calls it for you when you write `Car(...)`.
```python
class Car:
    def __init__(self, brand):   # runs automatically on Car("Toyota")
        self.brand = brand

my_car = Car("Toyota")           # __init__ runs here, brand gets set to "Toyota"
```

### `self`
- The **first parameter of every method** in a class. It refers to "this particular object" — the specific instance the method is being called on.
- You don't pass it explicitly when calling — Python fills it in automatically. `my_car.drive()` is really `Car.drive(my_car)` under the hood.
- Inside a method, `self.brand` means "this object's own `brand` attribute" — it's how one object's data stays separate from another object's data of the same class.
```python
car1 = Car("Toyota")
car2 = Car("Honda")
# self.brand is "Toyota" inside car1's methods, "Honda" inside car2's — same class, different data per object
```

### `super()`
- Used inside a child class to call a method **from its parent class** — most commonly `super().__init__(...)` to reuse the parent's constructor instead of rewriting it.
- Lets the child class say "set up everything the parent normally sets up, then add my own extra stuff."
```python
class Vehicle:
    def __init__(self, brand):
        self.brand = brand

class Car(Vehicle):
    def __init__(self, brand, doors):
        super().__init__(brand)   # runs Vehicle's __init__, so self.brand gets set the same way
        self.doors = doors         # then Car adds its own extra attribute
```

### `pass`
- A no-op placeholder statement — "do nothing here." Used when Python's syntax requires *some* statement in a block, but you don't have real code for it yet (or ever, in the case of an abstract method — see below).
```python
def calculate_rent(self, days):
    pass   # no body yet, just here so the method definition is syntactically valid
```

### `ABC` and `@abstractmethod`
- From the built-in `abc` module. `ABC` is a special base class that marks your class as **abstract** — meaning it can't be instantiated directly, only inherited from.
- `@abstractmethod` is a **decorator** (a `@`-prefixed marker placed above a method) that marks that specific method as "must be overridden by any subclass" — the subclass will get an error if it doesn't provide its own implementation.
```python
from abc import ABC, abstractmethod

class Vehicle(ABC):              # ABC -> makes Vehicle abstract, can't do Vehicle() directly
    @abstractmethod               # @abstractmethod -> Car/Bike are FORCED to implement this
    def calculate_rent(self, days):
        pass
```

### `try` / `except`
- `try` wraps code that might raise an error; `except` catches that error instead of letting the whole program crash, so you can handle it gracefully (e.g., print a message).
```python
try:
    Vehicle("Generic", 300)      # this line would normally crash the program
except TypeError as e:
    print("Error:", e)            # instead, we catch it and print the message
```

---

## 1. Class / Object

- A **class** is a blueprint/template — it defines what attributes (data) and methods (behavior) something will have, but it isn't a real thing itself.
- An **object** is an actual instance created from that class — real data living in memory, built using the blueprint.

Analogy: `class Car` is the blueprint (has wheels, engine, can drive). `my_car = Car()` is one actual car built from that blueprint.

**Syntax:**
```python
class Car:
    def __init__(self, brand, speed):   # constructor — runs when an object is created
        self.brand = brand               # attribute (data)
        self.speed = speed

    def drive(self):                     # method (behavior)
        print(f"{self.brand} is driving at {self.speed} km/h")

my_car = Car("Toyota", 120)   # object (instance) created from the Car class
my_car.drive()                # call a method on the object
```

**When/why:** Use a class whenever you have a real-world "thing" with both data and behavior that you'll need multiple instances of (many cars, many users, many bank accounts) — instead of separate loose variables/functions for each one.

---

## 2. Encapsulation

- Bundling data (attributes) and the methods that operate on that data **together inside a class**, and **restricting direct access** to some of that data from outside — forcing interaction through controlled methods.
- In Python, convention marks "private" with a leading underscore: `_protected`, `__private` (name-mangled).

**Syntax:**
```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance          # "private" attribute (double underscore -> name-mangled)

    def deposit(self, amount):            # controlled way to modify the private data
        if amount > 0:
            self.__balance += amount

    def get_balance(self):                # controlled way to read the private data
        return self.__balance

acc = BankAccount(1000)
acc.deposit(500)
print(acc.get_balance())   # 1500
# acc.__balance            # not directly accessible from outside like this
```

**When/why:** Protects internal state from being changed in invalid ways from outside the class (e.g., someone directly setting `balance = -500`). You control *how* the data can be modified, through methods you write — this is what keeps an object's data valid/consistent.

---

## 3. Abstraction

- Hiding **complex internal implementation details** and exposing only the necessary/relevant parts (a simple interface) to the user.
- Encapsulation hides *data*; abstraction hides *complexity of implementation*. In Python, abstraction is commonly done with `abc` module (abstract base classes) — defining "what" a method should do without saying "how", forcing subclasses to implement it.

**Syntax:**
```python
from abc import ABC, abstractmethod

class Vehicle(ABC):                       # abstract base class — cannot be instantiated directly
    @abstractmethod
    def start_engine(self):                # abstract method — no implementation here, just a contract
        pass

class Car(Vehicle):
    def start_engine(self):                # subclass MUST implement this
        print("Car engine started with a key/button")

c = Car()
c.start_engine()
# Vehicle()  # ERROR — can't instantiate an abstract class directly
```

**When/why:** When you want to define a common contract ("every vehicle must have a `start_engine` method") without caring how each specific vehicle actually does it internally. The user of the class just calls `start_engine()` — they don't need to know the wiring details underneath.

---

## 4. Inheritance

- A class (**child/subclass**) can reuse attributes and methods from another class (**parent/superclass**), and add or override its own.
- Promotes code reuse — you don't rewrite common logic in every related class.

**Syntax:**
```python
class Vehicle:                             # parent class
    def __init__(self, brand):
        self.brand = brand

    def honk(self):
        print("Beep beep!")

class Car(Vehicle):                         # child class — inherits from Vehicle
    def __init__(self, brand, doors):
        super().__init__(brand)             # call the parent's constructor
        self.doors = doors

    def drive(self):                        # new method, only on Car
        print(f"{self.brand} car is driving")

my_car = Car("Honda", 4)
my_car.honk()    # inherited from Vehicle -> "Beep beep!"
my_car.drive()    # defined on Car itself
```

**When/why:** When multiple classes share common behavior/data (a `Car`, a `Bike`, a `Truck` are all `Vehicle`s with a brand and can honk) — define the shared part once in a parent class, then extend it per child instead of duplicating code.

---

## 5. Polymorphism

- "Many forms" — the **same method name** behaves differently depending on which object/class it's called on.
- Commonly shown via **method overriding**: a child class redefines a method it inherited from the parent, and calling that method name gives different behavior per object type.

**Syntax:**
```python
class Vehicle:
    def move(self):
        print("Vehicle is moving")

class Car(Vehicle):
    def move(self):                    # overrides parent's move()
        print("Car is driving on the road")

class Boat(Vehicle):
    def move(self):                    # overrides parent's move()
        print("Boat is sailing on water")

for v in [Car(), Boat(), Vehicle()]:
    v.move()      # same method call, different behavior per object
# Car is driving on the road
# Boat is sailing on water
# Vehicle is moving
```

**When/why:** When you have a collection of related objects (different `Vehicle` subclasses) and want to call the *same* method on all of them, letting each object decide its own specific behavior — instead of writing `if type == Car: ... elif type == Boat: ...` checks everywhere.

---

## How these fit together (real-world lens)

Think of a **Vehicle Rental System** (the example used in the accompanying notebook):

- **Class/Object**: `Vehicle` is the blueprint; each rented car/bike is an object.
- **Encapsulation**: the vehicle's `__odometer` (mileage) or `__rental_price` is private — only changeable via proper methods (`add_distance()`, not direct assignment), keeping data valid.
- **Abstraction**: the rental app just calls `vehicle.calculate_rent()` — it doesn't need to know the pricing formula details underneath; that complexity is hidden inside the class.
- **Inheritance**: `Car` and `Bike` both inherit common fields (brand, rental rate) from `Vehicle`, instead of rewriting them.
- **Polymorphism**: calling `.calculate_rent()` on a `Car` object and a `Bike` object gives different results — each class defines its own rent formula, but the app code calls the same method name on every vehicle in the fleet.

This mirrors how a real system is designed: model real entities as classes, protect their internal state, hide complexity behind simple methods, reuse shared logic via inheritance, and write flexible code using polymorphism instead of long `if/else` chains.
