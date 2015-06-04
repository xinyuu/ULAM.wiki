We already know how to duplicate in `Second`. Then we can do swapping. 
```
/**
  Third is a demo element.
  \color #f0f
  \symbol T1
  \symmetries normal
*/
element Third{
  EventWindow ep;
  Void behave(){
    ep.swap(0,1);
  }
}
```
The symmetries is normal. The element will swap itself with its west neighbor. So our Third element will fly along the x axis to the west.  
