# The SWI-Prolog graphical debugger

<div align="center">
<img width="1370" alt="The SWI-Prolog debugger" src="https://github.com/user-attachments/assets/0418fc21-296b-4374-aefd-ae73293df81d" />
<div><b>The debugger showing that <code>in_slot/6</code> succeeded with a choice point</b></div>
</div>
<br><br>

The graphical debugger can be started using `gtrace/0`, which
otherwise acts the same as `trace/0` that invokes the command line
debugger.  E.g.

    ?- gtrace, my_goal.

The debugger shows a window with three sub windows:

  - An instance of [[PceEmacs]] showing the source location
  - The __Bindings__ window shows the variable bindings for the
    current clause.  Using a _context menu_, individual bindings
	may be copied or examined in a dedicated window.  See below.
  - The __Call stack__ window shows the call stack as well as the
    open _choice points_.  The frames may be clicked, causing the
	source view and bindings view to show the execution context.

The debugger may be controlled using the buttons shown below the menu
as well as using the keyboard.  Most of the key bindings are the same
as for the command line debugger.

## Hierarchical refinement

As Prolog allows for _retrying_ goals, the typical way to debug a
program is to enter a clause and use __S__kip to skip the goals in the
body one-by-one.  If a goal behaves unexpectedly, use __R__etry to go
back to the start, __C__reep to get inside the clause(s) of the
misbehaving goal and use the same procedure to find the culprit.

When the culprit it found, the clause may be edited in two ways: you
may select the edit mode and edit in-place or use the Emacs command
`Ctrl-X 52` to open a new PceEmacs editor at the current location.
Edit the clause and use `Ctrl-C Ctrl-M` to recompile the modified
sources.  Now use __R__etry and verify the correctness of the modified
predicate.

__Note__ this scenario only works if the predicate to debug has no
side effects.

## Trapping the debugger

Besides using ``?- gtrace, my_goal.``, the debugger may be trapped
at specific locations in several ways

  - The predicate gspy/1 sets a _spy point_ on a predicate.  This
    implies that any call to this predicate traps the debugger.  Spy
	points are only honoured if the system runs in _debug_ mode (see
	`debug/0`).
  - SWI-Prolog provides _break points_.  These may be set from PceEmacs
    using `Ctrl-C b` or the _Prolog/Break at_ menu.  The debugger is
	trapped when execution reaches the indicated location in the source.
	Break points may be selected and the _Prolog/Set breakpoint condition_
	menu can be used to set additional constraints on the break point.
  - `gtrap/1` can be used to make the debugger stop on certain exceptions.
    There is also a GUI front end to define the debugger's behaviour on
	exceptions that is accessible from _Prolog/Edit exceptions_ in [[PceEmacs]]
	and _Edit/Exceptions_ from the GUI debugger.
  - Finally, you may edit the source and add a call to `gtrace/0` anywhere
    you want.  You can also use ``(Cond -> gtrace ; true)`` to trap the
	debugger if _Cond_ succeeds.

## Showing details for bindings

The top-left sub-window labelled __Bindings__ shows the the variable
bindings for the current clause.  Using a _context menu_, individual
bindings may be copied or examined in a dedicated window.  This window
is shown below.  If uses [print_term/2](https://www.swi-prolog.org/pldoc/doc_for?object=prolog_pretty_print%3Aprint_term/2)
to pretty print the term.

<div align="center">
<img width="600" alt="image" src="https://github.com/user-attachments/assets/f071f869-c6a3-405c-870c-7796995386cd" />
<div><b>Show details on a binding</b></div>
</div>
<br><br>

By default, selecting a new binding _updates_ this window. Using the
top-left _pin_, the window may be pinned and a new binding create a
new window, allowing you to compare terms.  The top menus allow selecting
various _write options_
