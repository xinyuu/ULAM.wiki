**Q:** Sometimes the canvas is too big for my experiment. If I don't want those atoms diffuse too far away, I will draw a box of `Wall`. Can we change the size of MFM simulator?

**A:** In version 3, the `mfms` simulator has a nice new feature: You can specify the grid size
(and even the tile size!) on the command line.

Read the very beginning of the output from 'mfms -h' about geometry.  If the geometry
is specified is has to be the first argument on the command line.

Try something like: 
```
  you@linux$ ..path../mfms {2C2} -flags -what -ever
```
or even 
```
  you@linux$ ..path../mfms {1H1} -flags -what -ever
```