This element `Box` will move in a loop of north, east, south, west. It seems like moving inside a box.
```
/**
  Box is a demo element.
  \color #666
  \symbol Bx
  \symmetries normal

  \author Xinyu Chen
  \author Dave Ackley

  \license lgpl
*/
element Box{
  // Typedefs
  typedef EventWindow.Symmetry Symmetry;

  // Utilities
  DebugUtils du;
  EventWindow ew;

  // Data members
  Unsigned(2) ns;

  Void behave(){
    ew.changeSymmetry((Symmetry) (ns + 1));
    if(ns == ns.maxof) ns = ns.minof;
    else ++ns;
    ew.swap(0, 1);
  }
}
```
The `ew.changeSymmetry()` method accepts 0,1,2,3,4,5,6,7. We use 0,1,2,3 to let the EventWindow rotate 0,90,180,270 degree to the right hand direction(clockwise). In ULAM primitive types like `Unsigned`, we can specify any number of bits from 1 to 32. The type `Unsigned(2)` uses two bits and has possible values 0,1,2,3. So by giving our `ns` data member the type `Unsigned(2)` we use as few bits as possible while providing four possible states. 
