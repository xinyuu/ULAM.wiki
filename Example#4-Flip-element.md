This `Flip` element will shake back and forth 1 step along x axis. 
```
/**
  Flip is a demo element.
  \color #606
  \symbol Fp
  \symmetries 0
*/
element Flip{
  Bool xFlip;
  EventWindow ew;
  Void behave(){
    if (xFlip==false){
        xFlip=true;
        ew.swap(0,4);
     }
    else{
        xFlip=false;
        ew.swap(0,1);
     }
  }
}
```
The data member `xFlip` is stored in the ew[0]. Make sure to change this field before swap. If we do swap first, this field will not store the value that we want it to save. 
