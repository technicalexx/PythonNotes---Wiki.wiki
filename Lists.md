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
