### The 'Second' Element 
In ULAM, we use *structured comments* before elements, not just to document the code, but actually to affect the behavior of elements. 
```
/**
  The Second element demonstrates the power of structured comments 
  in ULAM.  Even though the code looks almost identical to First,
  its behavior is totally different!
 
  \color #2e2
  \symbol S1
  \symmetries all
*/
element Second{
  EventWindow ep;
  Void behave(){
    ep[1]=ep[0];
  }
}
```
The parameters in the structured comments can specify not only the color and/or symbol of the element, but also its "symmetries".  Symmetries determine the layout of the EventWindow coordinate axes during events,  By default, the only allowed symmetry is "North goes up, East goes right", but if we said `\symmetries 90L` (90 degrees left), then North would go left and East would go up.  

But that's not all: We can specify *multiple* symmetries in the `\symmetries` declaration, in which case one of them will be **picked at random before *each* event**.  `Second` is an example of the most extreme case, using `all` to enable all eight flips and rotations of the axes.  With a random coordinate transformation on each event, the "west" neighbor might actually be any of the four sites immediately adjacent to the  Second atom.  Look what `Second` does:

[[https://github.com/xinyuu/uimage/blob/master/mfms_first_0000kps.png|width=200px]][[https://github.com/xinyuu/uimage/blob/master/mfms_second_0024kps.png|width=200px]][[https://github.com/xinyuu/uimage/blob/master/mfms_second_0109kps.png|width=200px]]
[[https://github.com/xinyuu/uimage/blob/master/mfms_second_0174kps.png|width=200px]]
[[https://github.com/xinyuu/uimage/blob/master/mfms_second_0217kps.png|width=200px]]

`Second` grows and fills the entire canvas.
  
