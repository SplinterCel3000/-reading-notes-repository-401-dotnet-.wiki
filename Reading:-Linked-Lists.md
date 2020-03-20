**Linked Lists**


**What is a Linked List**
- A Linked List is a sequence of Nodes that are connected/linked to each other. 
- The most defining feature of a Linked List is that each Node references the next Node in the link.

**Terminology:**

- Linked List - A data structure that contains nodes that links/points to the next node in the list.
- Singly - Singly refers to the number of references the node has. A Singly linked list means that there is only one reference, and the reference points to the Next node in a linked list.
- Doubly - Doubly refers to there being two (double) references within the node. A Doubly linked list means that there is a reference to both the Next and Previous node.
- Node - Nodes are the individual items/links that live in a linked list. Each node contains the data for each link.
- Next - Each node contains a property called Next. This property contains the reference to the next node.
- Head - The Head is a reference type of type Node to the first node in a linked list.
- Current - The Current reference is a reference type of type Node that is currently being looked at. This node is traditionally used when traversing through a full linked list. When traversing, you typically reset the current to the head to guarantee you are starting from the beginning of the linked list.

**Traversal** 
-  you are not able to use a foreach or for loop.
- We depend on the **Next** value in each node to guide us where the next reference is pointing. 
- Best way to traversal is a while loop
- trying to traverse on a node that is null, a NullReferenceException gets thrown and our program will crash/end.
- Current will tell us where exactly in the linked list we are and will allow us to move/traverse forward until we hit the end.

**Print out nodes**
PSEUDO CODE EXAMPLE

ALGORITHM Print()
		// INPUT <-- None
		// OUTPUT <-- string to console

			Current <-- Head

			while Current.Next is not equal to NULL
				OUTPUT <-- "Current.Value --> "
				Current <-- Current.Next

			OUTPUT <-- "Current.Value --> NULL"

**Prerequisites**
- When making your Node class, consider requiring a value to be passed in to require that each node has a value.
- When making a Linked List, you may want to require that at least one node gets passed in upon instantiation. This first node is what your Head and Current will point too.
