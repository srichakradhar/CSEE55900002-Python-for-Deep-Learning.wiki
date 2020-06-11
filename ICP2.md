## CSEE 5590 0002 Python for Deep Learning
### ICP 2
> **No.** 49 <br>
> **Group** 12

> **Name**: Srichakradhar Reddy <br>
> **student ID**: 16298670 <br>
> **email**: snp8b@umsystem.edu <br>

## Task 1:
Reads weights (lbs.) of N students into a list and convert these weights
to kilograms in a separate list using:
1) Loops and <br>
2) List comprehensions <br>
N: No of students (Read input from user) <br>
Ex: L1: [150, 155, 145, 148] <br>
Output: [68.03, 70.3, 65.77, 67.13] <br>

[1_weights.py](https://github.com/srichakradhar/CSEE55900002-Python-for-Deep-Learning/blob/master/ICP2/1_weight.py)
```py
def main():
    n_students = input("Number of students: ")
    weights_in_lbs = []

    # Parse the input - check for invalid entries
    try:
        n_students = int(n_students)
    except ValueError:
        print("Please enter a number!")
        exit(1)

    # Read the input weights
    for i in range(n_students):
        weights_in_lbs.append(int(input("Weight of Student " +  str(i + 1) + ": ")))

    # convert from pounds to kgs
    weights_in_kgs = lbs_to_kgs(weights_in_lbs)

    # print the results
    print("Weights in lbs:", weights_in_lbs)
    print("Weights in kgs:", weights_in_kgs)


def lbs_to_kgs(weights):
    """
    Convert weights from Pounds to Kilograms
    
    Parameters:
    @weights: array of float / int values
    
    Outputs:
    Weights converted to kilograms.
    
    """
    return [round(w * 0.453592, 2) for w in weights]

if __name__ == "__main__":
    main()
```
Output
```
Number of students: 4
Weight of Student 1: 150
Weight of Student 2: 155
Weight of Student 3: 145
Weight of Student 4: 148
The Weights in lbs: [150, 155, 145, 148]
The Weights in kgs: [68.04, 70.31, 65.77, 67.13]
```
![1_weights.py](https://user-images.githubusercontent.com/1732922/84422978-71006a80-abe3-11ea-9128-fbcc5a4425dd.png)

## Task 2:
Write a program that returns every other char of a given string starting with first
using a function named “string_alternative” <br>
Str = “Good evening” <br>
Output: Go vnn <br>
Note: You need to create a function named “string_alternative” for this program
and call it from main function.

[2_alternate_char.py](https://github.com/srichakradhar/CSEE55900002-Python-for-Deep-Learning/blob/master/ICP2/2_alternate_char.py)
```py
def main():
    # get the input string from user
    s = input("string input:")

    # use string_alternative function to get output
    print("Output:" + string_alternative(s))

def string_alternative(s):
    return ''.join([s[i] for i in range(0,len(s),2)])

if __name__ == "__main__":
    main()
```
### Output:
```
srichakradhar@IdeaPad-Y480:~/ICP2$ python 2_alternate_char.py
Input string: Good Evening!
Output: Go vnn!
```
![2_alternate_char.py](https://user-images.githubusercontent.com/1732922/84423305-d9e7e280-abe3-11ea-9c88-11b4f8ec83c1.png)


## Task 3:
[3_word_count.py](https://github.com/srichakradhar/CSEE55900002-Python-for-Deep-Learning/blob/master/ICP2/3_word_count.py)
```py
from collections import Counter


def main():
    """
    A python program to find the wordcount in a file for each line and then
    print the output.
    Finally store the output back to the file.

    Input:a file includes two line
    Python Course
    Deep Learning Course

    Output:
    Python: 1
    Course: 2
    Deep: 1
    Learning: 1
    """
    file = open("input_file.txt", "r", encoding="utf-8")
    wordcount = Counter(file.read().split())
    f = open("output_file.txt", "w")
    for item in wordcount.items():
        f.write("{}: {}\n".format(*item))


if __name__ == "__main__":
    main()
```
### input_file.txt:
```
Python Course
Deep Learning Course 
```
### output_file.txt:
```
Python: 1
Course: 2
Deep: 1
Learning: 1
```
![3_word_count.py](https://user-images.githubusercontent.com/1732922/84423779-a2c60100-abe4-11ea-9a66-c1401474c878.png)
