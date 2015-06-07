If you don't have ULAM compiler, here is the portal to [Install ULAM](Install guide for ULAM). 
If you already have ULAM, let's start programming. We can mkdir for our element repository. In the following examples, we use home/user/elements/ to store our source codes for elements. They are programmed and saved as .ulam files. 

### A Few Preliminaries 

To help reduce confusion going forward, it's important to introduce a couple key terms and ideas of programming language ULAM.

#### Element vs Atom 

In ULAM, as in many (but not all) object-oriented languages, there is a strong distinction between a *description* of a thing and an *instance* of that thing.  In Java or C++, for example, the description of a thing is called a *class* while an instance of a thing is called an *object*.  In ULAM, the description is called an *element* and the instance is called an *atom*: **An atom is an instance of an element.**  If `Foo` is an element, we've got the language just right if we say something like "This function creates a new Foo atom to the west", but we'd be misusing it if we said "~~This function creates a new Foo element to the west.~~" 

#### Capitalization Matters 

In ULAM, we capitalize the first letter of **all** *Type* names.  Type names include the names of the elements we write, such as the element `First` below, as well as 'primitive' types like `Int`, `Bool`, and `Void`.   

Similarly, the first letter of every variable name, and of the name of every function or method (both terms mean the same thing in ULAM), must be a **lowercase** letter.   So examples of legal variable or function names could include `i`, `count`, `isInitted`, or `cMAX_VALUE`, but not `IsInitted`, `Reset`, or `MAX_VALUE`. 

#### EventWindow Indices 

Left is an unlabeled EventWindow. Right is its correspond indices. Sites are labeled from 1 to 40. The center is **0**.

[[https://github.com/xinyuu/uimage/blob/master/ew.png|width=230px]][[https://github.com/xinyuu/uimage/blob/master/ew_index.png|width=230px]]

There are some Examples to show how we create elements by the ULAM language.
