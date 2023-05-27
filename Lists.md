* List = an ordered sequence of objects (that can be of any type)

* Can have any collection of items

* Can be mixed and matched

* Are similar to arrays

* Represent Data Structure (a container around your data that has different pros and cons; user to access/add/remove/etc. data)

li = [1, 2, 3, 4, 5]

li2 = ['a', 'b', 'c'] 

li3 = [1, 2, 2.5, 'a', True]

shopping_cart = ['sunglasses', 'books']

print(shopping_cart[0])  -> will print sunglasses

*******************************************************************************************************************************
List Slicing
*******************************************************************************************************************************
shopping_cart = [
'sunglasses', 
'books',
'toys',
'apples'
]

print(shopping_cart)  -> prints the entire cart

print(shopping_cart[0:2])  -> prints sunglasses, books

print(shopping_cart[0::2])  -> prints sunglasses, toys (skipes 1 element)

* _Lists are Mutable_ (1 item or part of the list can be reassigned):

shopping_cart[0] = 'phone'

print(shopping_cart)  -> prints updated cart: phone, books, toys, apples

new_cart = shopping_cart[0:3]  -> creates a new list consisting of the first 3 elements from the old list

print(new_cart)

new_cart[0] = 'TV'  -> updates the first element of our new list

print(new_cart)  -> prints: TV, books, toys

print(shopping_cart)  -> prints: phone, books, toys, apples

**************************************************************************************
_**Modifying the List:**_

new_cart = shopping_cart  -> will assing everithimg that is in the shopping_cart to the new_cart -> both carts are identical
(here shopping_cart is stored in the memory, and when we perform this assignment => everything that happens to shopping_cart,
happens to the new_cart as well, because they are equal now)

shopping_cart = [
'notebooks',
'sunglasses',
'toys',
'grapes'
]

shopping_cart[0] = 'laptop'

_**Copying the List:**_

new_cart = shopping_cart[:]  -> COPYING the entire list by using List Slicing and assigning it to the new list
(whatever happens to the new list (new_cart) doesn't affect the old list (shopping_cart), because it's just a copy)

new_cart[0] = 'gum'

print(new_cart)  -> prints: ['gum', 'sunglasses', 'toys', 'grapes'] 

print(shopping_cart)  -> prints: ['laptop', 'sunglasses', 'toys', 'grapes']

*************************************************************************************************************
Matrix - Multidimensional Lists
*************************************************************************************************************
Exemple of 2D array/list:
matrix =[
[1, 2, 3],
[4, 5, 6],
[7, 8, 9]
]

Accessing elements:

matrix[0][1]

print(matrix[0][1])  -> will print 2 onto the screen

*************************************************************************************************************
List Methods
*************************************************************************************************************

given_list = [1, 2, 3, 4, 5]

* Adding:

given_list.append(10)  # adding 10 to the end of the list

print(given_list)

#after we appended 10 to our list, we can assign our given list to a new list (but not before we do it!):

new_list = given_list

* Inserting:

given_list.insert(index, object)

Ex.: given_list.insert(4, 100)

* Extending a list:

given_list.extend(100, 101)

* Removing: pop(), remove(), clear()

given_list.pop()

or

given_list.pop(index)  -> given_list.pop(0)

given_list.remove(value)

given_list.clear()  -> completely clears the list -> empty list

* index methor:

.index(value, start, stop)

Ex.:

given_list = ['a', 'b', 'c', 'd', 'e']

given_list.index('d')  -> 3 is index of 'd'

print('d' in given_list) -> will print True (in is a keyword)

print('m' in given_list) -> will print False

print('i' in 'hi') -> will print True

* count

given_list = ['a', 'b', 'c', 'd', 'e', 'd']

given_list.count('d') -> will give 2

* Sorting:

given_list.sort()

Notes:

Built-In function: sorted(given_list)

print(sorted(given_list)) -> will print sorted list

print(given_list.sort()) -> will print None

#sorted() doesn't modify the given_list, instead it creates a new copy and sorts it

* Copying:

.copy()

* Reversing:

.reverse()

Ex.: Sorted - Reversed List

given_list = ['a', 'x', 'b', 'c', 'd', 'e', 'd']

given_list.sort()

given_list.reverse()

print(given_list) -> will print ['x', 'e', 'd', 'd', 'c', 'b', 'a']

print(len(given_list)) -> will print 7

[Python List/Array Methods](https://www.w3schools.com/python/python_ref_list.asp)

***************************************************************************************
Common List Patterns
***************************************************************************************
given_list = ['a', 'x', 'b', 'c', 'd', 'e', 'b']

given_list.sort()

given_list.reverse()

print(given_list[::-1) -> will print ['a', 'b', 'b', 'c', 'd', 'e', 'x']

print(given_list) -> will print ['x', 'e, 'd', 'c', 'b', 'b', 'a']

print(list(range(1, 25))) -> will generate a list consisting of [1, 2, 3...24]

print(list(range(25))) -> creates a list from 0 all the way to 24: [0, 1, 2, ..., 24]

* **.join() method** - Combining Lists into a String

var = ' ' -> "space" b/w the single quotes

new_var = var.join(['My', 'name', 'is', 'Alex']) 

print(new_var) -> will print: My name is Alex -> var that contains the space joins our new_var

Way to simplify it a little:

new_var = ' '.join(['My', 'name', 'is', 'Alex']) 

***************************************************************************************
List Unpacking
***************************************************************************************
Regular List: 

var = [1, 2, 3, 4, 5]

List unpacking: 

a, b, c, d, e = [1, 2, 3, 4, 5]

print(a) -> will print 1

a, b, c, *rest = [1, 2, 3, 4, 5, 6, 7]

print(rest) -> will print [4, 5, 6, 7]

a, b, c, *rest, d = [1, 2, 3, 4, 5, 6, 7]

print(d) -> will print 7 (last item)

print(rest) -> will print [4, 5, 6]





