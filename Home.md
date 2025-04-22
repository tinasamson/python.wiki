# Welcome to the python wiki!

## 1. Data types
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