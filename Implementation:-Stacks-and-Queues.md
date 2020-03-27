**Stacks and Queues**

- A stack is a data structure that consists of Nodes.


Common terms 
-  Push - Nodes or items that are put into the stack are pushed
- op - Nodes or items that are removed from the stack are popped. When you attempt to pop an empty stack an exception will be raised.
- Top - This is the top of the stack.
- Peek - When you peek you will view the value of the top Node in the stack. When you attempt to peek an empty stack an exception will be raised.
- IsEmpty - returns true when stack is empty otherwise returns false.


Stacks will follow these guidelines 
- FILO : first in last out 
 - This means that the first item added in the stack will be the last item popped out of the stack.
- LIFO : Last In First Out
 - This means that the last item added to the stack will be the first item popped out of the stack.

**PUSH**
When pushing a node onto a stack it is ALWAYS O(1). Its the same amount of time no matter how many nodes you have. 

When adding a Node, you push it into the stack by assigning it as the new top, with its next property equal to the original top.

**POP**

- Popping a Node off a stack is the action of removing a Node from the top. When conducting a pop, the top Node will be re-assigned to the Node that lives below and the top Node is returned to the user.

- Typically, you would check isEmpty before conducting a pop. This will ensure that an exception is not raised. Alternately, you can wrap the call in a try/catch block.


**Peek**

- When conducting a peek, you will only be viewing the top Node of the stack.

- Typically, you would check isEmpty before conducting a peek. This will ensure that an exception is not raised. Alternately, you can wrap the call in a try/catch block.

---

**Queue**

Common terminology

- Enqueue - Nodes or items that are added to the queue
- Dequeue - Nodes or items that are removed from the queue. If called when the queue is empty an exception will be raised.
- Front - This is the front/first Node of the queue.
- Rear - This is the rear/last Node of the queue.
- Peek - When you peek you will view the value of the front Node in the queue. If called when the queue is empty an exception will be raised.
- IsEmpty - returns true when queue is empty otherwise returns false.

Queues will follow these guidelines 
- FILO : first in last out 
 - This means that the first item in the queue will be the first item out of the queue.
- LIFO : Last In First Out
 - This means that the last item in the queue will be the last item out of the queue.

**Enqueue**

- When you add an item to a queue, you use the enqueue action.


**Dequeue**

- When you remove an item from a queue, you use the dequeue action
- you are always just removing the front Node
- you would check isEmpty before conducting a dequeue

**Peek**
- When conducting a peek, you will only be viewing the front Node of the queue.
- you want to check isEmpty before conducting a peek


