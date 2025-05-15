## 1. Difference between list and tuple:
List are mutable
Tuples are inmutable

Property list:
Append()
Pop() -> to eliminate an item in a position 

## 2. What are python built-in data types?
Integer -> a number
Float -> decimal number
Dictionary -> collection of key value
String -> string value
Boolean -> True or False

## 3. How do you implement inheritance and super keyword in python?

Inheritance is acquiring properties of parent class into child class.

To make that connection, you have to send the parent class name as an argument to thus child class name.

To create an object of any class, you have to call the class name and then assign it to one variable. Now the variable is an object of this class which can access all the properties and methods and also the parent class properties and methods

The super keyword is used to call parent method or parent attributes within the child class. Super refers to the parent. You call the super method first and then the methods. Example: super().method()

## 4. What is init()

The __init__() method is known as a constructor in object-oriented programming terminology. It is used to initialize an object's state when it is created. This method is automatically called when a new instance of a class is instantiated.
The self keyword is a class instance. It has access everywhere within the class. When you create the object and pass an argument. This argument goes as a parameter into the init method. We can use it in other methods in the class using the self keyword and assigning it to a variable inside the init method. This is also called defining a constructor for classes.

## 5. How can you read and write files?
with open("file.txt", "w") as file:
  file.write("hello")

with open("file.txt", "r") as file:
  content = file.read()

## 6. What are fixtures in pytest? When are they used?
Fixtures in pytest are functions that setup test environments before a test runs and clean up afterward
Primary it is used for setup configuration and test data configuration as well as teardown config

## 7. How do you use yield for webdriver setup and teardown in pytest

Before the yield, this code will be executed before your test. (Setup)
Were the yield statement is, there it will pause  and return something if there is. Then continue.
After the yield, this code will be executed after your test. (Teardown)

## 8. How do you create a list of dictionaries un python?
List of dictionaries is a JSON.
You can access it by converting them into a list of dictionaries.
List = [{"Name": "Tom", "Age": 22},{"Name":"Lily", "Age":"15"}]
List[1]["Name"] #output would be "Lily"

## 9. What is lambda in python? And how it is applied to between map(), filter() functions 

A lambda function is a small, anonymous function that can have multiple arguments but only one expression.
It is written in a single line. It is used were a short function is needed temporarily.
Example:
def add(x, y):
  Return x + y

Add = lambda x, y : x+y

The map function can modify all the values present in the list with a new logic. You have to pass as second argument a list, and send the (lambda) function in the first argument. Example:
Numbers = [1, 3, 5, 6]

squareNums = map(lambda x : x*2, Numbers)

#this will give us in raw format to convert to list format:

list(squareNums)

The filter function can filter value based on the condition. As first argument it takes a function and second element a list. Example:

Even_num = list(filter(lambda x: x%2 == 0, Numbers))

## 10. How to sort a list in python?

sorted(list)

## 11. Is python asynchronous or synchronous? What is default type? And what is asyncio?

Python is synchronous and asynchronous.

By default Python is synchronous -> it will have a sequential execution:
• Python executes code line by line in a blocking manner.
• each operation must complete before the next one starts

Python supports asynchronous execution using asyncio 
* Python can run non-blocking task using asyncio
* Instead of waiting for one task to finish, multiple task run concurrently.

When using asynchronous -> every function has async keyword as a prefix. When you are calling the function, you can call it with asyncio.

## 12. Why self convention used in python?

Self refers to current instance of class. If you have methods in class, the self keyword by default would be you first parameter. You can attach anything to the self instance so that way you can access it anywhere inside the class.

## 13. How do you reverse the elements of a list?
num = [3, 5,9]
print(num[: :-1])

## 14. Explain the difference between @classmethod, and instance methods

Classmethod can be accessed without creating object, it is independent of the class instance. You can directly call this class with a class. Here the first argument is cls. You cannot access the self instance variable. The instance variables send in runtime is only possible with the self keyword.

If you want to call the instance method, you have to mandatory create object of that class

Example:
class MyClass:
  @classmethod
  def class_method(cls):
    return "class"
  def instance_method(self):
    return "instance"

obj = MyClass()
print(obj.instance_method())
print(MyClass.class_method())


## 15. What is use of [conftest.py](http://conftest.py/) file in python pytest?

[conftest.py](http://conftest.py/) is used to define fixtures and hooks that are shared across multiple test files.

## 16. How do you execute only failed test cases in pytest?

pytest --last-failed

It can pick the last report and from there pick the failed tests and it reruns it

## 17. How do you apply a custom marker to a test case in pytest?

@pytest.mark.sanity
  def test_example():
    pass


Run: pytest -m sanity


## 18. What is the python "with" statement designed for?

The with statement is used for exception handling to make code cleaner and simpler. It is generally used for the management of common resources like creating, editing, and saving a file.

## 19. How to handle exceptions in python? Where finally keyword comes into play with exceptions.


It is used when you think something can file. You put it in a try block, if it fails it goes to the except block were you can log the error.
The finally block will always executed.