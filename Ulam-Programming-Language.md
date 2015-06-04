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

[[https://github.com/xinyuu/uimage/blob/master/ew.png|width=300px]][[https://github.com/xinyuu/uimage/blob/master/ew_index.png|width=300px]]

#### The 'First' Element 

Our first ULAM element is literally named `First`, and is saved as a file *First.ulam*: 

``` 
element First{
  EventWindow ew;
  Void behave(){
    ew[1]=ew[0];
  }
}
```

The syntax of an element is reminiscent of a class in Java or other object-oriented language.  Inside the main {} brackets are a combination of *data members* and *method declarations*.  In element `First`, we have one data member: `ew`, an instance of type `EventWindow`, and one method, `behave`, that takes no arguments and returns `Void`.

The function `Void behave()` is special because it is called automatically when it is time for a `First` atom to perform an event.  An element is not required to provide a `Void behave()` method, but if it doesn't, an instance of that element will just sit passively and do nothing whenever its turn to have an event occurs.

An instance of `EventWindow` provides access to the neighborhood during an event.  It has 41 cells. The event center, where an element of type `First` will be found when `behave()` begins, is `ew[0]`. `ew[1]` is the cell 1 step west of the center ew[0] (in the normal case), so the above code will duplicate the center atom along the x axis towards the west. This element behaves like an arrow in the MFM, creating a line of `First` atoms, growing to the west until it runs out of space.  

#### Compile 
Because we are now in our element directory, we must specify where the ULM compiler is located.  (We could also adjust our PATH environment variable in any normal 'Unixy' way.)
```
/home/user/ULAM/ulam1/bin/ulam -l First.ulam
```
Running ulam with the `-h` switch will show all the switches for the ULAM compiler. The switch `-l` requests the creation of a dynamically-loadable library file from all the .ulam  files on the command line. The resulting library file, called `libcue.so`, will be created in the `/home/user/elements/.gen/bin/` folder.