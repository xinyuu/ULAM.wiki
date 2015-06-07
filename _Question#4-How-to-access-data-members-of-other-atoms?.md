**Q:** Sometimes we want to get other Atom's data member. In the 'Request and Signal' game, a Request atom will compare the density that it observed with the density stored in another Signal atom. How can we access the data member of other atoms? I tried to write like this but got compile errors: 
```
Atom a = ew[slot];
Int yourDensity = a.density;
```   

**A: 29-May-2015 04:37:12AM-0600:** Probably the most straightforward is to use an 'is' expression combined with a cast:
```
Atom a = ew[index];
if (a is Foo) {       
  Foo f = (Foo) a;    // Note that f is a copy of a!
  Int n = f.fooField;
  // ..use n for something..
} // else a is not a Foo
```
If you want to *modify* fields of an atom this way, you need to write the changes back:
```
element Foo {
  EventWindow ew;
  Int(7) fooField;

  Void behave() {
    if (ew[1] is Foo) {
      Foo f = (Foo) ew[1];  // Makes a copy
      ++f.fooField;         // Modifies the copy
      ew[1] = f;            // Updates eventwindow
    }
  }
}
```