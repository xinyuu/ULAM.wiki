**Q:** *Thank you!* I fixed the code. This time I use the for loop on ws.next(). This will check through all the sites within the EventWindow. What if I want to access the event window site number when using `WindowServices scan()`? I wanted to use `ws.scan(someType)` but then if I used `ws.getPick(0)` to find a match, how would I know its actual index in the event window? 
```
WindowServices ws;
Random rdm;
ws.reset(1,4);
Request r;
Int rt=au.getType((Atom) r);
for(Int idx=ws.next();idx>=0;idx=ws.next()){
  Atom a= ew[idx];
  if(a is Request){
    Request you=(Request) a;
    if(density>you.density){
      if(rdm.oneIn(2)){
        ew.swap(0,idx);
      }
    }
  }
}
```

**A: 29-May-2015 11:08:39PM-0600:** As long as the corresponding `ws.getHits` returns greater than zero, then return value of `ws.getPick` *is* the event window index!  You can do stuff like:

```
WindowServices ws;
ws.reset(1,4);
Request r;
Int rt=au.getType((Atom) r);
if (ws.scan(rt)) {            // Any matches for rt?
  Atom a = ew[ws.getPick(0)]; // Yes! Access chosen slot
  if(a is Request){           // This 'if' will always succeed..
    r = (Request) a;
    .. use r.density etc ..
  }
}
```

or even this:
```
WindowServices ws;
ws.reset(1,4);
Request r;
Int rt=au.getType((Atom) r);  // Get type of element Request
if (ws.scan(rt)) {            // Any matches for that?
  r = (Request) ew[ws.getPick(0)]; // Yes! Access slot of chosen one
  .. use r.density etc ..
}
```
because that particular `ws.scan(rt)` can only return true if `ws.getPick(0)` is going to return the event window index of a `Request` atom.  (It's not this easy, though, if you are scanning for multiple things simultaneously.)
