# **Object Oriented Programming in Python**

`#First example`

`class Calculator: #class definition`
    `#value1 and value2 are the data of this class`
    `value1 = 0`
    `value2 = 5`
    
    `#add, look_at_value1 and look_at_value2 are the methods of this class`
    `#the first argument of a method is a self argument, which is replaced with`
    `#object’s name when it is used with an object`
    `def add(self, value3):`
        `self.value1 += value3`
        `self.value2 += value3`
        `return self.value1`

    `def look_at_value1(self):`
        `return self.value1`

    `def look_at_value2(self):`
        `return self.value2`

`#my_calculator is an object created by calling the calculator() class`
`my_calculator = Calculator()`
`my_calculator.add(result = 111)`
`my_calculator.add(result = 10)`
`print(my_calculator.look_at_value1())`
`print(my_calculator.look_at_value2())`

