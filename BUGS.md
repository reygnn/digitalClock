# Bugs

What goes wrong and is not fixed yet. A bug fixed leaves this file with its fix, which
has a test that fails without it. Decisions where no clear rule says what is right are
in CAVEATS.md.


## In digitalClock

### Drawing

While the window is hidden, it gets no frames and does not draw. Shown again, it may
show the old time for one frame.

### Input

A seat beyond the first eight the compositor announces is taken only if it is
announced again after the others went.


## Outside digitalClock

Each with the program and version it was seen with, and where it is fixed upstream.

None known.
