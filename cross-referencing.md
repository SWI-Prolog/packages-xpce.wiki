# The SWI-Prolog cross-referencing tool

<img width="1387" alt="SWI-Prolog cross-referencing tool" src="https://github.com/user-attachments/assets/7688ea74-507e-4245-bddf-d95771c8913b" />

The cross-referencing tool examines the _currently loaded_ program to
figure out the call sites for predicates.  It does so using
`library(prolog_xref)`, which is also used by [[PceEmacs]] to
highlight goals depending on how (and whether) the predicate is
resolved.

The cross referencing tool shows two sub windows.  The left pane shows
all files and predicates found.  The right pane is a tabbed sub window
that can

  - Show the __dependency graph__ between files.  This view can be
    extended by dragging files or directories onto it as well as
	using the _context menu_.
  - Show details on a file: which predicates are undefined or not
    called, where are predicates used? Which predicates are imported
	or exported?  Clicking a predicate opens the editor on the source.
  - The file header on a _File info_ tab provides a _context menu_ that
    allows __generating a module header__ for non-module files.  This
	may be used to convert a non-modular project into a set of modules.
	Using modules reduces the risk for name conflicts, makes private
	code (that may be modified without implications to other modules)
	explicit and improves the navigation features of the development
	tools.

File names in the left pane are marked as _problematic_ or _good_.
Undefined predicates are always considered _problematic_.  The
_Settings_ menu can be used to enable/disable warnings for predicates
that are not called (dead code) or predicates that are not explicitly
imported but can be _auto loaded_.
