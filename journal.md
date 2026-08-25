# SecureVault Journal

## Phase 1

I made the itemName and itemValue attributes private because the data inside a VaultItem should be protected from being changed directly by other classes. This is an example of encapsulation. Instead of allowing other classes to access the variables directly, I provide public getter methods to retrieve their values.

I used public for the constructor and getter methods because other parts of the program need to create VaultItem objects and access their information. The toString() method is also public because it overrides a public method from the Object class.

Using private attributes helps prevent accidental changes to the object's state and gives the class control over how its data is accessed.
