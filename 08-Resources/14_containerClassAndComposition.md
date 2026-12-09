# Container Class and Composition in C++

## 1. Container Class

A **container class** is a class that contains an object of another
class as one of its data members.

In simple words, when an object of one class is declared inside another
class, the outer class is called the **container class**, and the inner
class is called the **contained class**.

### Example: Student and Address

A student has an address. Therefore, the `Student` class can contain an
object of the `Address` class.

``` cpp
#include <iostream>
using namespace std;

class Address {
public:
    string city = "Bhopal";

    void display() {
        cout << "City: " << city << endl;
    }
};

class Student {
public:
    string name = "Saksham";
    Address addr;  // Object of Address class

    void display() {
        cout << "Name: " << name << endl;
        addr.display();
    }
};

int main() {
    Student s;
    s.display();

    return 0;
}
```

**Output:**

``` text
Name: Saksham
City: Bhopal
```

**Explanation:** - `Address` is the contained class. - `Student` is the
container class. - `addr` is an object of the `Address` class inside
`Student`. - The `Student` object can access the public members of
`Address` through `addr`.

## 2. Container Class with Composition

**Composition** is a strong form of a HAS-A relationship in which one
class owns an object of another class as a member.

The contained object is created as part of the container object, and its
lifetime is tied to the lifetime of that container object.

### Example: Car and Engine

A car has an engine. The `Car` class contains an object of the `Engine`
class.

``` cpp
#include <iostream>
using namespace std;

class Engine {
public:
    void start() {
        cout << "Engine started!" << endl;
    }
};

class Car {
private:
    Engine engine;  // Composition

public:
    void startCar() {
        engine.start();
        cout << "Car started!" << endl;
    }
};

int main() {
    Car c;
    c.startCar();

    return 0;
}
```

**Output:**

``` text
Engine started!
Car started!
```

**Explanation:** - `Engine` is the contained class. - `Car` is the
container class. - The `Car` class owns an `Engine` object as a data
member. - The engine object is constructed when the car object is
constructed. - The engine object is destroyed when the car object is
destroyed.

## 3. Difference Between Container Class and Composition

  -----------------------------------------------------------------------
  Container Class                     Composition
  ----------------------------------- -----------------------------------
  A class contains an object of       A strong ownership relationship
  another class.                      between classes.

  Describes the containing structure. Describes the relationship and
                                      lifetime of the objects.

  Can be used in different object     Represents a strong HAS-A
  relationships.                      relationship.
  -----------------------------------------------------------------------

## 4. Important Points

1.  Container classes help divide a program into smaller, reusable
    classes.
2.  Composition represents a strong HAS-A relationship.
3.  An object declared directly as a data member is constructed and
    destroyed along with its container object.
4.  The contained class can have its own data members and member
    functions.
5.  Composition helps improve code organization and reusability.

**Remember:** - Container class = A class that contains another class's
object. - Composition = A strong HAS-A relationship where the contained
object is owned by the container.
