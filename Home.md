# Welcome to the python wiki!

## 1. Data types
* Numeric data types: int, float, complex
* String data types: str
* Sequence types: list, tuple, range
* Binary types: bytes, bytearray, memoryview
* Mapping data type: dict
* Boolean type: bool
* Set data types: set, frozenset  

### 1.1. String
String is a sequence of characters. Python supports Unicode characters. Generally, strings are represented by either single or double-quotes.

```
str = "HelloWorld"
str[2] #output would be "l"
str[0:4] #output would be "Hello"
```
#### 1.1.1. Operation Concatenate
```
str1 = "Hello"
str2 = "World"
print(str1 + str2) #Output would be "HelloWorld"
```
How to create a new string with different types of data:
Example:
```
b = 10
"{}{}".format("Value is: ", b)
```

#### 1.1.2. Substring check
```
str = "HelloWorld"
str1 = "World"

print(str1 in str)  #output would be True
```
#### 1.1.3. Operation Split
It is to split a string into two strings.
```
str = "example.com"
var = str.split(".")  # Creates two strings: ["example", "com"]

print(var[0])  #output would be "example"

string = "Hello World"
print(string.split())   # Output would be: ["Hello", "World"]
```
#### 1.1.4. Operation Strip
It is to remove white space in de beginning and at the end of the string. lstrip() is to remove white space in the beginning and rstrip() is to remove white space at the end of the string.
```
str = "   Hello  "
print(str.strip()) #Output would be "Hello"

print(str.lstrip()) #Output would be "Hello  "

print(str.rstrip()) #Output would be "  Hello"
```

#### 1.1.5. Operation upper() and lower()
```
txt = "Hello"

print(txt.upper()) # Output is "HELLO"

str = "WORLD"
print(str.lower()) # Output is "world"
```

### 1.2. List
list is an ordered sequence of some data written using square brackets and commas.
```
values = [1, 3, "hello", 5.6]
print(values[0]) # output would be: [1]
print(values[2]) # output would be: ["Hello"]
print(values[-1]) # output would be: [5.6]
print(values[2:]) # output would be ["hello", 5.6]
```
#### 1.2.1. Operation insert
insert() adds new element to a list in a specific position
```
values.insert(3, "world") # output would be [1, 3, "hello", "world", 5.6]
```

#### 1.2.2. Operation append
append() adds a new element in the end of a list
```
values.append("last") # output would be [1, 3, "hello", 5.6, "last"]
```
#### 1.2.3. Update an element of a list
```
values[2] = 80  # output would be [1, 3, 80, 5.6]
```
#### 1.2.4. Delete an element of a list
```
del values[0] #output would be [3, "hello", 5.6]
```
#### 1.2.5. Reverse a list
There is a method to reverse a list:
```
list = [1, 5, 80]
print(reversed(list)) #output would be [80, 5, 1]
```
#### 1.2.6. Sort a list
There is a method to sort a list:
```
list = ["b", "a", "g"]
print(list.sort()) #output would be ["a", "b", "g"]
```
#### 1.2.7. Copy a list
There is a method to copy a list:
```
list = ["b", "a", "g"]
newList = list.copy()
```
#### 1.2.8. Operation pop()
Removes an item of a list in a specific position
```
fruits = ['apple', 'banana', 'cherry']

fruits.pop(1)
```

### 1.3. Tuples
After creating a tuple it is immutable and same data type as list. Data in a tuple is written using parenthesis and commas.
```
tuple = (3, "world", 5.6)
print(tuple[1]) #output would be: "World"
```
### 1.4. Dictionary
is an unordered sequence of data of key-value pair form. It is written with curly braces consist on key and value elements.
```
dic = {1:"first name",2:"last name", "age":33}
print(dic[age]) #output would be: 33
```
#### 1.4.1. Create a dictionary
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

## 4. Functions
functions is a group of related statements that perform a specific task
```
def HelloWorld(name):
  print("Hello "+ name) #output would be: "Hello Sam"


HelloWorld("Sam")
```

## 5. Objects
classes are user defined blueprints or prototypes
```
class DefineClass:
  num = 100
  def example(self):
    print("This is an example")

obj = DefineClass()
obj.example()
print(obj.num)  #output would be the number 100
```
constructor is a method which is automatically called when you create an object for any class. In python, the __init__ is a default constructor:
```
class Calculator:
  def __init__(self):
    pass
  def sum(self):
    pass
```

**Types of variables:**
- class variables : Variables inside your class
- Instance variables: Variables defined inside your constructor

**self** key is mandatory for calling variable names into method

```
class Calculator:
  def __init__(self, a, b):
    self.a = a
    self.b = b
    
  def sum(self):
    return self.a + self.b

obj= Calculator(3, 7)
obj.sum()
```
### 5.2. Inheritance from child to parent
Gives all the parent properties method access to your child class. In the child constructor, you have to mandatorily call parent constructor only when you have to pass parameters to the constructor

```
from demo import Calculator
class Child(Calculator):
  num2 = 5
  def __init__(self):
    Calculator.__init__(self, 5, 8)
  def getData(self):
    return self.num2 + self.num  #Were self.num comes from the Calculator class

obj = Child()
obj.getData()
```
## 6. Read and write files
### 6.1. Read file
After opening file, don´t forget to close otherwise there can be memory leaks or the file can get corrupt
```
file = open('example.txt')
print(file.read())

file.read(2) # will read first 2 characters

file.readline() # will read the first row
file.readline() # will read the second row

file.close()
```
How to print line by line of a file:
```
file = open('example.txt')
line = file.readline()
while line!="":
  print(line)
  line = file.readline()

file.close()
```
Difference between readline() method and readlines() method:
The readlines method store each line in a list
```
for line in file.readlines():
  print(line)  #output would be the same as done above with while
```
### 6.2. Write file
Instead of opening and closing a file, there is one way were you can open a file without the need to use close() and that is by using keyword "with".
You can also open a file in read (r) mode or in write (w) mode
```
with open('example.txt', 'r') as reader:
  content = reader.readlines()
  reversed(content)
  with open('example.txt', 'w') as writer:
    for line in reversed(content):
      writer.write(line)  # it is going to rewrite the content of file but in reverse
```

## 7. Exceptions handling mechanism
### 7.1. Raise exceptions
For an exception error:
```
var = 4
if var == 0:
  raise Exception("Warning: Var is equal to zero")
```
For an assertion error:
```
var = 4
if var == 0:
  pass
assert(var == 0) # Output would be an assertion error
assert(var == 4) # No error detected
```

### 7.2. Try except mechanism
try and except are exception reserved keywords
When the try block fails, it goes inmediately to the except block. The execution will continue after that.
```
try:
  with open('example.txt', 'r') as file:              #file doesn´t exist
    file.read()
except:
  print("There is a failure in the try block")
```
To print the error message in the except block:
```
try:
  with open('example.txt', 'r') as file:              #file doesn´t exist
    file.read()
except Exception as e:
  print(e)
```
### 7.3. Finally keyword
This will run no matter if the try block failed or passes. This is usefull for cleaning data, deleting cookies, etc..
```
try:
  with open('example.txt', 'r') as file:              #file doesn´t exist
    file.read()
except Exception as e:
  print(e)
finally:
  print("Try except block finished")
```
# 8. Reading and writing excel files
Download openpyxl library:
```
pip install openpyxl
```
```
import openpyxl
book = openpyxl.load_workbook("home/file.xlxs")
sheet = book.active
cell = sheet.cell(row=1, column=2) # this will get the element in row 1 and column 2
print(cell.value)  # to print the content of that cell
sheet.cell(row=1, column=2).value = "Example"     #this is going to write "example" on row 2 and column2

print(sheet.max_row)
print(sheet.max_column)
print(sheet["B1"].value)  #This will print the same as cell variable
book.save("home/file.xlxs")  #To save after making changes
```
How to iterate in all the values of your excel sheet:  
```
for i in range(1, sheet.max_row+1):

  for j in range(1, sheet.max_column+1):
    print(sheet.cell(row=i, column=j).value)
```