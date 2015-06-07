We have tried several elements above. Here we implemented a game involves three elements: `Provider`, `Signal` and `Request`. The Requests diffuse around. Ｗhenever they see Providers, they disappear. The Providers send out Signals to attract Requests. A Signal can catch a Request by a gradient check rule. The gradient here refers to the number of Signals observed by Signals and by Requests respectively. 
```
/**
  Provider is a demo element.
  \color #fba
  \symbol Pv
  \symmetries normal
*/
element Provider{
  DebugUtils du;
  EventWindow ew;
  AtomUtils au;
  Random rm;

  Void behave(){
    WindowServices ws;
    ws.reset(1,1);
    Empty e;
    Signal s;
    Int et=au.getType((Atom) e);
    if(ws.scan(et)){ //check if there is empty slot to produce Signal atoms 
      if(rm.oneIn(3)){
        ew[ws.getPick(0)]=s;//pick a random site to send out a Signal
      }
    }
  }
}
```

```
/**
  Signal is a demo element.
  \color #ac3
  \symbol Sg
  \symmetries all
*/
element Signal{
  DebugUtils du;
  EventWindow ew;
  AtomUtils au;
  Random rm;
  Unsigned(6) density;
  Void diffuse(){
    if(ew[1] is Empty){
      ew.swap(0,1);
    }
  }
  Bool chkDense(){
    WindowServices ws;
    ws.reset(0,4);
    Signal s;
    Int st=au.getType((Atom) s);
    if(ws.scan(st)){
      density=ws.getHits(0);
      if(density<=1){
        return false;
      }
    }
    return true;
  }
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
  Void behave(){
    Bool isAlive=true;
    if(chkDense()){// if alone, I can walk around. I store the number of Signals that I observed. 
      diffuse();
    }
    else{          // if I am alone, I have some chance to disappear.
      if(rm.oneIn(density*5-4)){
        Empty e;
        ew[0]=e;
        isAlive=false;
      }
    }
    if(isAlive){
      catchRequest(); // if not disappear, I will swap position with some Request who observe  
                      // less Signal than me.
    }
  }
}
```

```
/**
  Request is a demo element.
  \color #740
  \symbol Rq
  \symmetries all
*/
element Request{
  DebugUtils du;
  EventWindow ew;
  AtomUtils au;
  Random rm;
  Unsigned(5) density;
  Unsigned(5) pvdrcnt;
  Void diffuse(){
    if(ew[1] is Empty){
      ew.swap(0,1);
    }
  }
  Void chkDense(){
    WindowServices ws;
    ws.reset(0,4);
    Signal s;
    Provider p;
    Int st =au.getType((Atom) s);
    Int pt =au.getType((Atom) p);
    if(ws.scan(st,pt)){  // observe either Providers or Signals around me.
      density=ws.getHits(0);
      pvdrcnt=ws.getHits(1);
      if (pvdrcnt>0){    // if Provider exists, I will disappear.
        Empty e;
        ew[0]=e;
      }else{
          diffuse();     // if no Provider, I walk away and store the number of Signals I observed.
      }
    }
    else diffuse();      // if neither Provider or Signal appears, I walk away.
  }

  Void behave(){
    chkDense();
  }
}
```