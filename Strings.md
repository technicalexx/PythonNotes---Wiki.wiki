str

* Both single quotes and double quotes are allowed:

'Hello'

"Hello"

* Long Strings: (can be written on multiple lines, and has to be enclosed between '''text goes here''')

Good for long sentences and paragraphs

long_str = `'''`

Hello

Hello

Hello

`'''`

****************************************************************************************
String Concatenation = adding strings together:
****************************************************************************************

first_name = 'John'

last_name = 'Doe'

full_name = first_name + ' ' + last_name

print(full_name)

'Hello' + ' John'

****************************************************************************************
Type Conversion Examples:
****************************************************************************************

print(type(str(100))) -> will tell us that 100 was converted into data type "string"

a = str(100)

b = int(a)

c = type(b)

print(c)

the same as:

print(type(int(str(100))))

****************************************************************************************
Escape Sequences
****************************************************************************************
\' -> ex.: 'It\'s great' 

\"

\\

\t -> tab

\n -> new line

Ex.: 'It\'s \"kind of\" a great tea.\nHope you\'ll enjoy it.'

****************************************************************************************
Formatted Strings -> f
****************************************************************************************
name = 'John'

print('Hi ' + name)

age = 21

Bad example (but possible): print('Hi ' + name + '. You are ' + str(age) + ' years old.')

* Older way to accomplish the same thing (works in both Python2 and Python3):

print('Hi {}. You are {} years old.'.format('John', '21'))  

or print('Hi {}. You are {} years old.'.format(name, age)) 

To switch the order:

print('Hi {1}. You are {0} years old.'.format(name, age)) 

Additional way (older format as well):

print('Hi {new_name}. You are {new_age} years old.'.format(new_name = 'Mike', new_age = 50)) 

`Better way to do this (newer feature in Python3):`

print(`f`'Hi `{`name`}`. You are `{`age`}` years old.')

****************************************************************************************
String Indexes
****************************************************************************************
word = 'Hel lo'

'H' at index 0

'e' at index 1

'l' at index 2

' ' at index 3

'l' at index 4

'o' at index 5

print(word[o]) -> will print H onto the screen

print(word) -> will print the entire string onto the screen (Hello in this case)

****************************************************************************************
Unique features in Python: String Slicing
****************************************************************************************

`[start:stop]`

Ex.: 

word = 'Hello'

print(word[0:3]) -> will print Hel

`[start:stop:stepover]`

Ex.:

word = 'Hello123'

print(word[0:8:2]) -> will print Hlo2

Ex.:

word1 = '01234567'

print(word1[1:]) -> will print 1234567 (instruction: start at 1, and go all the way to the end of the string by default)

print(word1[:5]) -> will print 01234 (starts by default at index 0 and goes till index is 5)

print(word1[::1] -> will print 01234567 (by default starts at index 0, goes to the last index, steps over by 1 <=> doesn't skip elements)

print(word1[-1]) -> will print 7 (starting at the end and going backwards)

print(word1[-2]) -> will print 6

* To reverse the string:

print(word1[::-1]) -> will print 76543210 (meaning: start by default at the beginning and go all the way to the end. Step over by 1 but from the end of the string.)

print(word1[::-2]) -> will print 7531 (reverse the string and skip by 2)

****************************************************************************************
Immutability of Strings
****************************************************************************************

Entire strings can be reassigned values:

word = 'Hello'

word = 'word'

* But we cannot change values of specific elements within a string (part of the existing string cannot be reassigned):

word[0] = 't' IS NOT ALLOWED!!!

Allowed modification of the string:

word = word + '!'

****************************************************************************************
Built-In Functions
****************************************************************************************
len('Hello')  -> length is 5

Ex.:

greet = 'Hellooo'

print(greet[0:len(greet)])

****************************************************************************************
Built-In Methods
****************************************************************************************
sentence = 'it is great'

sentence.upper() -> capitalizes the entire string (IT IS GREAT)

print(sentence.upper())

sentence.capitalize() -> capitalizes only the beginning of the sentence (It is great)

sentence.lower()

sentence.find('is') -> does 'is' exist in this sentence? -> will print 3 -> meaning: it does exist and it starts at index 3

sentence.replace('is', 'is not')

Ex.:

sentence1 = 'it is great'

sentence2 = sentence1.replase('is', 'is not')

print(sentence1)

print(sentence2)

* [Python String Methods](https://www.w3schools.com/python/python_ref_string.asp)
 







