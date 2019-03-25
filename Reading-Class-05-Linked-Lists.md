Linked lists are like arrays except that any number of elements can be accessed, manipulated, added, or deleted directly, rather than having to traverse the entire array up to that element (or number of elements) that you want to access.

You do need to keep track of:
--the head (the starting node at the beginning of the list)
--the tail (the end of the linked list, in order to be able to traverse the list backwards)
--the current node that you are accessing/on
EX: arr = [1,2,3,4,5,6,7,8,9,10];

In the array, if you want to access element 6, you can have to traverse through either 1,2,3,4,5 or 10,9,8,7 first in order to access 6.

EX: linked list 1,2,3,4,5,6,7,8,9,10
In a linked list, if you want to access 6, you can just jump right to it

This practice decreases the amount of process required to access data lists and the runtime of said process.