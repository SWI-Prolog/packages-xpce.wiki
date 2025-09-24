# PceEmacs: a GNU-Emacs clone written in XPCE+Prolog

PceEmacs is the default built-in editor.  The editor is written in
XPCE and Prolog and closely modelled after GNU-Emacs.  The SWI-Prolog
tooling calls the editor using `edit/1`.  An alternative editor may be
specified using
[prolog_edit:edit_command/2](https://www.swi-prolog.org/pldoc/doc_for?object=%27prolog_edit%3Aedit_command%27/2)
