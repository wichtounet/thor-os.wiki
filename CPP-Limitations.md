As C++ is loaded using no standard library, a lot of features are not available: 
* Exceptions
* RTTI
* Global static constructors and destructors are not called
* Most of the STL as they use standard library functions like memmove

Here are the features that are supported specifically: 
* Dynamic Memory allocation via new and delete
* Dynamic Memory allocation with k_malloc and k_free directly