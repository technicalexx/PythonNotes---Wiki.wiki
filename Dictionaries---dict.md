Data Type and Data Structure in Python (unordered/unsequential key values in memory)

* dictionaries are not sorted

* lists are sorted (sequential/ordered indexation)

dictionary = {

    'a': 1,
    'b': 2,
    'c': 3
}

print(dictionary['a']) -> will print 1

dictionary = {

    'a': [1, 2, 3, 4, 5]
    'b': 'hi'
    'c': True
}

print(dictionary['a'][1]) -> will print 2 to the screen

A List that contains dictionaries inside:

some_list = [

{

    'a': [1, 2, 3, 4]
    'b': 'hi'
    'c': True
},
{

    'a': [5, 6, 7, 8]
    'b': 'bye'
    'c': True
}
]

print(some_list[0]['a'][2]) -> will print 3 onto the screen

*******************************************************************************************
Dictionary Keys
*******************************************************************************************

* dictionary keys have special propertees, they cannot be changed (= immutable)

* a key in a dictionary has to be unique

dictionary = {
    'abc': [1, 2, 3],
  
    '123': 'hi',

    'is_mine': True

}

'abc', '123', 'is_mine' are dictionary keys

*******************************************************************************************
Dictionary Methods
*******************************************************************************************

user = {
    'greet': 'hi',
    'things': [1, 2, 3]
}
    
print(user['age']) -> prints an error

print(user.get('aga')) -> prints None

print(user.get('aga', 21)) -> sets default value of age to 21 (in case the 'age' key doesn't exist) and prints 21 onto the screen

* Another way to create Dictionaries:

new_user = dict(name = 'Alex')

print(new_user) -> will print {'name': 'Alex'}

* Search for an item in a dictionary:

print('things' in user) -> will print True (key 'things' exists in the 'user' dictionary) 

print('greet' in user.keys) -> will print True ('greet' is a key in the 'user' dictionary)

print('hi' in user.values) -> will print True ('hi' is a value in the 'user' dictionary)

user.items -> method that grabs all the items in our dictionary

user.clear() -> empties the dictionary

new_user = user.copy() -> copies the 'user' dictionary into 'new_user' dictionary

