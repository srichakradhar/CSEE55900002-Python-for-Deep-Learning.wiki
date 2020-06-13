## CSEE 5590 0002 Python for Deep Learning
### ICP 1
> **No.** 49 <br>
> **Group** 12

> **Name**: Srichakradhar Reddy <br>
> **student ID**: 16298670 <br>
> **email**: snp8b@umsystem.edu <br>

## Task 1:
### Differences between Python 2 and Python 3
1. Print Statement:
py2: `print "Hello Python"`
py3: `print("Hello Python")`

2. No more `raw_input()`
```py
>>> my_input = input('enter a number: ')

enter a number: 123

>>> type(my_input)
<type 'int'>

>>> my_input = raw_input('enter a number: ')

enter a number: 123

>>> type(my_input)
<type 'str'>
```
```py
>>> my_input = input('enter a number: ')

enter a number: 123

>>> type(my_input)
<class 'str'>
```

3. The __future__ module:
py2: from __future__ import division
py3: import division

breaking changes introduced in python3 were packaged into the in-built __future__ module in python2

4. Integer division:

Python 2
```py
print '3 / 2 =', 3 / 2
print '3 // 2 =', 3 // 2
print '3 / 2.0 =', 3 / 2.0
print '3 // 2.0 =', 3 // 2.0
```
```py
3 / 2 = 1
3 // 2 = 1
3 / 2.0 = 1.5
3 // 2.0 = 1.0
```

Python 3
```py
print('Python', python_version())
print('3 / 2 =', 3 / 2)
print('3 // 2 =', 3 // 2)
print('3 / 2.0 =', 3 / 2.0)
print('3 // 2.0 =', 3 // 2.0)
```
```py
Python 3.4.1
3 / 2 = 1.5
3 // 2 = 1
3 / 2.0 = 1.5
3 // 2.0 = 1.0
```

5. __next__() in python 2 vs the .next() method in python 3
Python 2:
```py
next(my_generator)
my_generator.next()
```
Python 3:
```py
next(my_generator)
```

6. Inheritance in Simpler
`super() -> same as super(__class__, self)`


In summary, Python 3 makes it easier to develop software which is,

* Less prone to hidden or tricky bugs - i.e., robust and reliable;
* More straightforward to change over time - in other words, maintainable; and
* Simpler to troubleshoot and fix when things do go wrong.

than Python 2.

Ref:
* https://powerfulpython.com/blog/main-difference-python-3/
* https://sebastianraschka.com/Articles/2014_python_2_3_key_diff.html#parsing-user-inputs-via-input

## Task 2 (1):

–Input the string “Python” as a list of characters from console, delete at least 2 characters,
reverse the resultant string and print it.

• Sample input:
python
• Sample output:
ntyp

[2_trim_reverse.py](https://github.com/srichakradhar/CSEE55900002-Python-for-Deep-Learning/blob/master/ICP1/2_trim_reverse.py)
```py
def main():
    # get input
    input_string = input("String: ")

    print(trim_reverse(input_string))


def trim_reverse(input_string, trim_size=2):

    l = len(input_string)

    # cannot trim more characters than there are
    if trim_size > l:
        print("Cannot trim more than string length:", l)
        return ""

    # slice and reverse the string
    return input_string[: l - trim_size][::-1]


if __name__ == "__main__":
    main()
```
### Output:
```
srichakradhar@IdeaPad-Y480:ICP1$ python 2_trim_reverse.py 
String: Python
htyP
```

![2_trim_reverse](https://user-images.githubusercontent.com/1732922/84555720-f9fecb00-ace3-11ea-93e7-c38bb0cf425a.png)


## Task 2 (2):

Takes two numbers from user and perform arithmetic operations on them.

[2_arithmetic_ops.py](https://github.com/srichakradhar/CSEE55900002-Python-for-Deep-Learning/blob/master/ICP1/2_arithmetic_ops.py)

```py
def main():
    # get input
    try:
        a = int(input("Number 1: "))
        b = int(input("Number 2: "))

        # add
        print("Sum:\t\t", a + b)

        # subtract
        print("Difference:\t", a - b)

        # multiply
        print("Product:\t", a * b)

        # divide
        print("Division:\t", a / b)

        # integer division
        print("Fraction:\t", a // b)

        # modulus
        print("Modulus:\t", a % b)

        # power
        print("Power:\t\t", a ** b)

    except ValueError:
        print("Please enter numbers")


if __name__ == "__main__":
    main()
```

### Output:
```
srichakradhar@IdeaPad-Y480:~/Documents/2020Summer/CSEE55900002PyDL/ICP1$ python 2_arithmetic_ops.py 
Number 1: 5
Number 2: 2
Sum:             7
Difference:      3
Product:         10
Division:        2.5
Fraction:        2
Modulus:         1
Power:           25
```

![2_2_arithmetic_ops](https://user-images.githubusercontent.com/1732922/84555686-c4f27880-ace3-11ea-9c67-25c855c57150.png)

## Task 3:

A program that accepts a sentence and replace each occurrence of ‘python’ with ‘pythons’
without using regex

• Sample input:
I love playing with python

• Sample output:
I love playing with pythons

[3_plural_python.py](https://github.com/srichakradhar/CSEE55900002-Python-for-Deep-Learning/blob/master/ICP1/3_plural_python.py)

```py
def main():
    # get input string
    input_string = input("String: ")

    # split into words
    words = input_string.split(" ")

    # check if words contain python in any case and add "s"
    print(
        " ".join([word + "s" if word.lower() == "python" else word for word in words])
    )


if __name__ == "__main__":
    main()
```

### Output:
```
srichakradhar@IdeaPad-Y480:ICP1$ python 3_plural_python.py 
String: I love playing in python
I love playing in pythons
```

![Screenshot from 2020-06-12 19-38-30](https://user-images.githubusercontent.com/1732922/84555769-4fd37300-ace4-11ea-95da-f5cdbda02672.png)
