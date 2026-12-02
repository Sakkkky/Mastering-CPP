# Shallow Copy and Deep Copy in C++

## 1. Copy Constructor

A **copy constructor** is a special constructor that creates a new
object by copying an existing object.

### Syntax

``` cpp
ClassName(const ClassName &obj) {
    // Copy data members
}
```

It is called when an object is initialized using another object of the
same class.

------------------------------------------------------------------------

## 2. Shallow Copy

In a **shallow copy**, the values of data members are copied directly.
If a data member is a pointer, only the pointer's address is
copied---not the data stored at that address.

As a result, both objects point to the **same memory location**.

### Example

``` cpp
#include <iostream>
using namespace std;

class Student {
public:
    int *marks;

    Student(int m) {
        marks = new int(m);
    }

    // Shallow copy constructor
    Student(const Student &s) {
        marks = s.marks;
    }
};

int main() {
    Student s1(90);
    Student s2 = s1;

    cout << *s1.marks << endl;
    cout << *s2.marks << endl;

    *s2.marks = 50;

    cout << *s1.marks << endl;
    cout << *s2.marks << endl;

    return 0;
}
```

### Output

``` text
90
90
50
50
```

### Explanation

-   `s1` and `s2` contain the same pointer address.
-   Both objects refer to the same dynamically allocated integer.
-   Changing the value through `s2` also changes the value seen through
    `s1`.

**Remember:** Shallow copy = same address, shared memory.

------------------------------------------------------------------------

## 3. Deep Copy

In a **deep copy**, a new memory location is allocated, and the actual
value is copied into that new location.

As a result, both objects have **separate memory locations**.

### Example

``` cpp
#include <iostream>
using namespace std;

class Student {
public:
    int *marks;

    Student(int m) {
        marks = new int(m);
    }

    // Deep copy constructor
    Student(const Student &s) {
        marks = new int(*s.marks);
    }
};

int main() {
    Student s1(90);
    Student s2 = s1;

    cout << *s1.marks << endl;
    cout << *s2.marks << endl;

    *s2.marks = 50;

    cout << *s1.marks << endl;
    cout << *s2.marks << endl;

    return 0;
}
```

### Output

``` text
90
90
90
50
```

### Explanation

-   A new memory location is allocated for `s2`.
-   The value stored in `s1.marks` is copied into that new location.
-   Changing `s2` does not affect `s1`.

**Remember:** Deep copy = different addresses, separate memory, same
initial value.

------------------------------------------------------------------------

## 4. Difference Between Shallow Copy and Deep Copy

  -----------------------------------------------------------------------
  Shallow Copy                        Deep Copy
  ----------------------------------- -----------------------------------
  Copies the pointer address.         Allocates new memory and copies the
                                      actual data.

  Both objects share the same memory. Each object has separate memory.

  Changes through one pointer affect  Changes to one object do not affect
  the other object.                   the other.

  May cause ownership and             Avoids shared ownership of the
  double-deletion problems.           copied resource.

  Usually simpler and faster.         Requires additional memory
                                      allocation and copying.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 5. Important Copy Constructor Code

### Shallow Copy

``` cpp
Student(const Student &s) {
    marks = s.marks;
}
```

### Deep Copy

``` cpp
Student(const Student &s) {
    marks = new int(*s.marks);
}
```

The key difference is:

-   `s.marks` gives the pointer address.
-   `*s.marks` gives the value stored at that address.

------------------------------------------------------------------------

## 6. Important Note: Destructor and Rule of Three

When a class uses `new` to allocate memory, it should release that
memory using `delete` in its destructor.

With raw pointers that own memory, a class generally needs to define: 1.
Destructor 2. Copy constructor 3. Copy assignment operator

This is known as the **Rule of Three**.

The examples above focus on demonstrating the copy constructors. They
intentionally omit destructors so that the shallow-copy example does not
attempt to delete the same memory twice.

------------------------------------------------------------------------

## 7. Quick Revision

-   **Copy constructor:** Creates an object from another object of the
    same class.
-   **Shallow copy:** Copies pointer addresses; objects share memory.
-   **Deep copy:** Allocates separate memory and copies the pointed-to
    value.
-   **Shallow copy:** Changing shared data through one object affects
    the other.
-   **Deep copy:** Changing one object's data does not affect the other.

### One-line exam answer

**Shallow copy copies the address of dynamically allocated memory,
whereas deep copy allocates new memory and copies the actual data into
it.**
