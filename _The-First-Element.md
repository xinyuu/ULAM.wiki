#### Code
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