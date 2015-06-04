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

#### Run and Debug
We also must specify where the simulator command `mfms` is located. The switch `-ep` tells `mfms` to load our ulam elements. The `mfms -h` can show all the switches for MFM.
```
/home/user/MFM/bin/mfms -ep /home/user/elements/.gen/bin/libcue.so
```

##### A quick tour of mfms simulator #####
On the left is a screenshot of the mfms simulator at startup  . The simulator is an 160*96 canvas. The help menu will pop at startup unless We use `mfms -n` to switch it off. We can also use the `h command` to turn it on and off manually. 

On the right, we use the `t command` to show the palette. The colors are elements. The pencil tool is selected by default. We can draw a dot or a line of `Atom of an element` use the pencil tool. For short, we will use `Atom` instead of `Atom of an element` in the following tutorial. If we want to draw or delete atoms in a big area, we can use the brush or eraser tool. The rightmost button also allow us to change the size of our brush and eraser. We can use two colors at one time. In this screenshot, we can draw back `Empty` atom with left-clicks, and white `Wall` atom with the right-clicks.

[[https://github.com/xinyuu/uimage/blob/master/mfms_start.png|width=300px]][[https://github.com/xinyuu/uimage/blob/master/mfms_t.png|width=242px]]

Two other useful panels are `logs` and `statistics and settings`. They are brought up by `l command` and `i command` respectively. We can demonstrate the use of these two panels later in the tutorial.

##### experiment the First element 
To place a `First` atom, select it from the palette and left-click on the canvas. To start or pause the simulation, use the `SPACE command`. The following screenshots shows the behavior of `First`. At 0.000 kAEPS there is only 1.0 First atom on the canvas. At 0.025 kAEPS, the `First` grows westward. There are 10 of them on the canvas. At 0.505 kAEPS, the `First` stops growing because they hit the west border. There are 67.4 atoms on the canvas. Why 0.4 atoms?  
[[https://github.com/xinyuu/uimage/blob/master/mfms_First_0001kps.png|width=201px]][[https://github.com/xinyuu/uimage/blob/master/mfms_First_0025kps.png|width=200px]][[https://github.com/xinyuu/uimage/blob/master/mfms_First_0505.png|width=201px]]

From the left to the right, these pictures shows a sequence of how `First` grows to the west.