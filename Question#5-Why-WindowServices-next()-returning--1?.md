**Q:** I have a problem using `WindowServices` with a `for` loop. I printed out the value of `ws.next()`. It is '-1'. I think that's why the code inside the for loop is not performed. Please tell me again how to pick a nearby neighbor in my EventWindow so that I can read or modify its fields. Here is my code with this problem. 

```   
WindowServises ws;
ws.reset(0,4);
Signal s;
Int st=au.getType((Atom) s);
if(ws.scan(st)){
  density=ws.getHits(0);
  if(density>0){
    du.print((Int) ws.next());
    for (Int idx = ws.next(); idx >= 0; idx = ws.next()) {
       Atom a = ew[idx];
       if (a is Signal) {
          //compare your density with mine
       }
    }
}    
```

**A: 29-May-2015 06:24:01PM-0600:** The `WindowServices next()` method returns -1 when there are no more event window indices to scan in your chosen range.. but the main issue here is: You don't want to use *both* a `ws.scan()` call *and* a for loop with `ws.next()`, you want one or the other.  If you use scan, then you use `getHits` to see if anything matched, and `getPick` to get a randomly-chosen match.  That code has got other issues too (e.g., `WindowServi`__**c**__`es`).