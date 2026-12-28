---
title: "Decorators & Classes (OOP)"
slug: python-decorators-oop
lang: python
category: basics
tags: [decorator, wraps, functools, class, object, oop, init, self, method, inheritance, super]
level: intermediate
order: 7
source_slides: "96-99, 118-119"
packages:
  - name: standard library
    version: "3.14"
language_version: "Python 3.14"
last_verified: "2026-12-28"
summary: "Write and stack decorators; define classes, methods and subclasses."
sources:
  - title: "Python docs: functools.wraps"
    url: "https://docs.python.org/3/library/functools.html#functools.wraps"
  - title: "Python tutorial: Classes"
    url: "https://docs.python.org/3/tutorial/classes.html"
---

## Decorators
### Syntax
A decorator takes a function and returns a function.
```python template
@my_decorator
def function():
    pass

# Same as:
def function():
    pass
function = my_decorator(function)
```

### A decorator that logs calls
`@wraps(func)` keeps the original name and docstring.
```python
from functools import wraps

def debug(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)
        print(func.__name__, args, kwargs, result)
        return result
    return wrapper

@debug
def square(x):
    return x**2

square(4)          # 16
square.__name__    # 'square'
```
```output
square (4,) {} 16
```

### Stacking
Applied bottom to top: `hello = galaxy(solar_system(hello))`.
```python
def solar_system(func):
    def wrapper():
        func()
        print("Hello, solar system!")
    return wrapper

def galaxy(func):
    def wrapper():
        func()
        print("Hello, galaxy!")
    return wrapper

@galaxy
@solar_system
def hello():
    print("Hello, world!")

hello()
```
```output
Hello, world!
Hello, solar system!
Hello, galaxy!
```

### Decorator with arguments
One more level: the outer function takes the arguments and returns the decorator.
```python
from functools import wraps

def repeat(times):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            return [func(*args, **kwargs) for _ in range(times)]
        return wrapper
    return decorator

@repeat(times=3)
def ping():
    return "ok"

ping()    # ['ok', 'ok', 'ok']
```

## Classes
### Class, instance, methods
`__init__` sets up a new instance; `self` is the instance itself.
```python
class Student:
    def __init__(self, name):
        self.name = name

    def set_age(self, age):
        self.age = age

    def set_major(self, major):
        self.major = major

anna = Student("anna")
anna.set_age(21)
anna.set_major("physics")
anna.name     # 'anna'
anna.age      # 21
anna.major    # 'physics'
```

### Inheritance and class attributes
The subclass gets all methods of `Student`; `internship` is shared by all its instances.
```python
class MasterStudent(Student):
    internship = "mandatory"

james = MasterStudent("james")
james.set_age(23)
james.age                          # 23
james.internship                   # 'mandatory'
isinstance(james, Student)         # True
issubclass(MasterStudent, Student) # True
```

### Extend a method with super()
```python
class PhDStudent(Student):
    def __init__(self, name, topic):
        super().__init__(name)
        self.topic = topic

eva = PhDStudent("eva", "genomics")
eva.name, eva.topic    # ('eva', 'genomics')
```

### Readable printing: `__repr__`
```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):
        return f"Point({self.x}, {self.y})"

print(Point(1, 2))
```
```output
Point(1, 2)
```

## Common pitfalls
- **Wrapper without `return result`**: the decorated function starts returning `None`.
- **`return wrapper()`** instead of `return wrapper` calls it immediately.
- **Missing `self`** as the first parameter: `TypeError` when the method is called.
- **Attribute set outside `__init__`** (`anna.age`) does not exist until its method runs: `AttributeError`.
- **Mutable class attribute** (`tags = []`) is shared by all instances; create it in `__init__`.
