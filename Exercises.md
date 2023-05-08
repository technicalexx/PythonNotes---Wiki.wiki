Type Conversion
*******************************************************************************************
birth_year = input('What year were you born? ')  -> saves it into a string variable

age = 2023 - int(birth_year)

print(f'Your age is: {age}')

*******************************************************************************************
Password Checker
*******************************************************************************************
_Neat Trick:_

`print('*' * 10)` -> will print **********

username = input('Enter your username: ')

password = input('Enter your password: ')

password_length = len(password)

hidden_password = '*' * password_length

print(f'{username}, your password, {hidden_password}, is {password_length} charecters long')
