**Q:** Does ws.getPick(typeIndex) only return one site? How to access each site within an event window? 
*Thank you*! Now I understand that `ws.getPick(typeIndex)` returns an event window index. `ws.getPick(typeIndex)` can randomly pick one atom of this type. When I want to select an atom of this type but also has the maximum value of a certain data member, I should use the for loop to check each atom of this type and get this maximum atom. Like here I want to find the `Request ATOM` which has the max density value within this EventWindow. 

**A: 31-May-2015 12:51:43AM-0600:** To select an atom based on anything other than its type, in general you'll need to write a loop explicitly, rather than using `scan()` -- although `WindowServices` can help with the event window indexing.

But even when you do need to loop, we have `SelectorServices` to provide some help for simpler tasks like finding and picking fairly among maxima and minima.  Here are two `SelectorServices` examples.  The first, `SSDemo1`, uses `SelectorServices` in a relatively general way, while the second, `SSDemo2`, is a bit optimized for shorter code.

***SSDemo1.ulam:***
```

/**
   SSDemo1s share the highest Score among their connected group.
 */

element SSDemo1 {
  // Typedefs
  typedef Unsigned(8) Score;

  // Utilities
  EventWindow ew;
  Random random;
  DebugUtils du;

  // Data members
  Score val;

  Void behave() {
    if (val == 0) // randomize initial vals
      val = random.bits(val.sizeof);

    WindowServices ws;    // Scanning support
    SelectorServices ss;  // Selection support

    ws.reset(1,4); // Scan all but us (for this example)
    ss.reset();

    for (Int idx = ws.next(); idx >= 0; idx = ws.next()) {
      Atom a = ew[idx];
      if (a as SSDemo1)
        ss.maximize(idx, (Int) a.val);
    }
    // This code is fairly general, but cumbersome.  Compare SSDemo2
    if (ss.selectionMade()) {
      Int sidx = ss.getSelectedKey(); // The site that maximized
      SSDemo1 f = (SSDemo1) ew[sidx]; // which we know is a SSDemo1
      if (f.val > 0)                  // ..if they've been initted
        val = f.val;                  // ..pick up their val
      du.printContext();              // and report for debugging.
    }
  }
}

```

***SSDemo2.ulam:***

```

/**
   SSDemo2s share the highest Score among their connected group.
 */

element SSDemo2 {
  // Typedefs
  typedef Unsigned(8) Score;

  // Utilities
  EventWindow ew;
  Random random;
  DebugUtils du;

  // Data members
  Score val;

  Void behave() {
    if (val == 0) // randomize initial vals
      val = random.bits(val.sizeof);

    WindowServices ws;    // Scanning support
    SelectorServices ss;  // Selection support

    ws.reset(0,4); // Scan everyone including us
    ss.reset();

    for (Int idx = ws.next(); idx >= 0; idx = ws.next()) {
      Atom a = ew[idx];
      if (a as SSDemo2)
        ss.maximize((Int) a.val);  // Don't need the idx this way..
    }
    // We scanned ourselves, so we know ss.selectionMade() will be
    // true.  So we just take the chosen value (even if it was ours).
    val = (Score) ss.getSelectedValue();
    du.printContext();
  }
}

```
