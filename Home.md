# Welcome to the python wiki!

## 1. Data types
* Numeric data types: int, float, complex
* String data types: str
* Sequence types: list, tuple, range
* Binary types: bytes, bytearray, memoryview
* Mapping data type: dict
* Boolean type: bool
* Set data types: set, frozenset

How to create a new string with different types of data:
Example:
```
b = 10
"{}{}".format("Value is: ", b)
```

### 1.1. List
list is an ordered sequence of some data written using square brackets and commas.
```
values = [1, 3, "hello", 5.6]
print(values[0]) # output would be: [1]
print(values[2]) # output would be: ["Hello"]
print(values[-1]) # output would be: [5.6]
print(values[2:]) # output would be ["hello", 5.6]
```
#### 1.1.1. Operation insert
insert() adds new element to a list in a specific position
```
values.insert(3, "world") # output would be [1, 3, "hello", "world", 5.6]
```

#### 1.1.2. Operation append
append() adds a new element in the end of a list
```
values.append("last") # output would be [1, 3, "hello", 5.6, "last"]
```
#### 1.1.3. Update an element of a list
```
values[2] = 80  # output would be [1, 3, 80, 5.6]
```
#### 1.1.4. Delete an element of a list
```
del values[0] #output would be [3, "hello", 5.6]
```

### 1.2. Tuples
After creating a tuple it is immutable and same data type as list. Data in a tuple is written using parenthesis and commas.
```
tuple = (3, "world", 5.6)
print(tuple[1]) #output would be: "World"
```
### 1.3. Dictionary
is an unordered sequence of data of key-value pair form. It is written with curly braces consist on key and value elements.
```
dic = {1:"first name",2:"last name", "age":33}
print(dic[age]) #output would be: 33
```
#### 1.3.1. Create a dictionary
```
dic = {}
dic["a"] = 80
dic["b"] = 60
dic["c"] = "Hello"
print(dic) #output would be: {"a":80, "b":60, "c":"Hello"}
```

## 2. Conditions
### 2.1. If statement
```
a = 20
if a == 21:
  print("Succes")
elif a < 21:
  print("almost there") # output would be this one
else:
  print("Fail")
```

## 3. Loops
### 3.1. For loop
```
obj = [3, 50, 7, 9]
for i in obj:
  print(i)

sum = 0
for j in range(1, 5):  # range from 1 till 4, it doesn´t include 5
  sum += j
print(sum)

for k in range(1, 10, 2): #range from 1 till 9 and every two numbers -> 1, 3, 5, 7, 9
  print(k)

for m in range(10): #range from 0 till 9 and every two numbers -> 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
  print(k)
```
### 3.2. While loop
```
i = 0
while i<10:
  if i == 0:
    i+=1
    continue
  if i == 3:
    break
  print(i)
  i+=1   # important otherwise it will run forever
```

## Functions
functions is a group of related statements that perform a specific task
```
def HelloWorld(name):
  print("Hello "+ name) #output would be: "Hello Sam"


HelloWorld("Sam")
```

## Objects
classes are user defined blueprints or prototypes
```
Class DefineClass:
  num = 100
  def example(self):
    print("This is an example")

obj = DefineClass()
obj.example()
print(obj.num)  #output would be the number 100
```
constructor is a method which is automatically called when you create an object for any class