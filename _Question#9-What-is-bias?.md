<SCRIPT LANGUAGE="JavaScript">

<!-- This script and many more are available free online at -->
<!-- The JavaScript Source!! http://www.javascriptsource.com -->
**Q:** **Thank you!** In the *Request and Signal* interactions, we sometimes observed some area of the simulator is more *busy* than other areas. There are more `swaps` occurring in such locations. This doesn't help `Requests` find the `Provider` more efficiently because they will be swapped back and forth and it seems sometimes they are stuck here. I remember this is similar to some elements we saw in class that would prefer some particular direction rather than diffuse randomly. Here is my code for swapping.
```
  Void catchRequest(){
    WindowServices ws;
    Random rdm;
    ws.reset(1,4);
    Request r;
    Int rt=au.getType((Atom) r);
    for(Int slot=ws.next();slot>=0;slot=ws.next()){
      Atom a= ew[slot];
      if(a is Request){
        Request you=(Request) a;
        if(density>you.density){
          if(rdm.oneIn(2)){
            ew.swap(0,slot);
          }
        }
      }
    }
  }
```


**A:** This is called bias! The `for loop` in the above code actually favors the sites with smaller index. So it prefers west than north. This code is "right" in function but **Wrong** in its effect. The side effect of such bias is very subtle and very difficulty to observe. This is a common mistake that ULAM programmers would make.   
Atoms don't have to do something at each event that they are given. If we allow them to behave less "efficiently", then we can let them behave more naturally. We can fix the code above like this:
```
  Void catchRequest(){
    WindowServices ws;
    Random rdm;
    ws.reset(1,4);
    Request r;
    Int rt=au.getType((Atom) r);
    if(ws.scan(rt)){ //if there are nearby Request atoms  
      Int slot=ws.getPick(0);
      Atom a = ew[slot];//pick a random Request atom
      Request you=(Request) a;
      if(density>you.density){
        if(rdm.oneIn(2)){
          ew.swap(0,slot);
        }
      }  
    }//if this is a right Request, do swap in this event
     //if not, wait for next event
  }
```    
This can reduce the bias or asymmetry in the previous code. 