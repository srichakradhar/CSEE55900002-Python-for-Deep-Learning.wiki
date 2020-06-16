## CSEE 5590 0002 Python for Deep Learning
### ICP 3
> **No.** 49 <br>
> **Group** 12

> **Name**: Srichakradhar Reddy <br>
> **student ID**: 16298670 <br>
> **email**: snp8b@umsystem.edu <br>

## Task 1:
CSEE 5590 0002 Python for Deep Learning
ICP 3
author: Srichakradhar Reddy
student ID: 16298670
email: snp8b@umsystem.edu

1. Create a class Employee and then do the following:
* Create a data member to count the number of Employees
* Create a constructor to initialize name, family, salary, department
* Create a function to average salary
* Create a Fulltime Employeeclass and it should inherit the properties of Employee class
* Create the instances of Fulltime Employee class and Employee class and call their member functions.

[1_Employee](https://github.com/srichakradhar/CSEE55900002-Python-for-Deep-Learning/blob/master/ICP3/1_Employee.py)

### Output:
```
Few benefits as full time employee.
Average salary: 148750.0
```

![1_employee](https://user-images.githubusercontent.com/1732922/84806135-d8932d00-afca-11ea-92fa-c4cfd855ea5f.png)

## Task 2:
Write a simple program that parse a Wiki page mentioned below
and follow the instructions: https://en.wikipedia.org/wiki/Deep_learning
* Print out the title of the page
* Find all the links in the page (‘a’ tag)
* Iterate over each tag(above) then return the link using attribute "href" using get
* Save all the links in the file

[2_web_scraping](https://github.com/srichakradhar/CSEE55900002-Python-for-Deep-Learning/blob/master/ICP3/2_web_scraping.py)

### Output:
```
srichakradhar@IdeaPad-Y480:ICP3$ python 2_web_scraping.py 
Title of the page Deep learning - Wikipedia
Number of links in the page are 1927
```

![2_webscraping](https://user-images.githubusercontent.com/1732922/84806137-d92bc380-afca-11ea-83d6-077823b947f1.png)

## Task 3:
* Using NumPy create random vector of size 20 having only float in the range 1-20.
* Then reshape the array to 4 by 5
* Then replace the max in each row by 0(axis=1)

[3_numpy](https://github.com/srichakradhar/CSEE55900002-Python-for-Deep-Learning/blob/master/ICP3/3_numpy.py)

### Output:
```
srichakradhar@IdeaPad-Y480:ICP3$ python 3_numpy.py
[[18.65688411 12.55357532  1.04823825  1.24238552 12.95356128]
 [ 3.68816119 17.88579263  4.53036649  5.5404314   7.48757598]
 [ 6.09296245 10.78067761 15.87020271  9.45015419 11.51968442]
 [19.42824286  1.49325885 16.56521636 20.72743024 15.87120473]]
[[ 0.         12.55357532  1.04823825  1.24238552 12.95356128]
 [ 3.68816119  0.          4.53036649  5.5404314   7.48757598]
 [ 6.09296245 10.78067761  0.          9.45015419 11.51968442]
 [19.42824286  1.49325885 16.56521636  0.         15.87120473]]
```

![3_numpy](https://user-images.githubusercontent.com/1732922/84806322-1db75f00-afcb-11ea-8278-54022c14b757.png)

