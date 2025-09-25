# PceEmacs: a GNU-Emacs clone written in XPCE+Prolog

<div align="center">
<img width="1187" alt="PceEmacs" src="https://github.com/user-attachments/assets/e2a951bb-3193-42c6-ae7c-80d0c54395be" />
<div><b>The built-in PceEmacs editor showing the context menu for <code>remove_dup_keys/2</code></b></div>
</div>
<br><br>

PceEmacs is the default built-in editor.  The editor is written in
XPCE and Prolog and closely modelled after GNU-Emacs.  The SWI-Prolog
tooling calls the editor using `edit/1`.  An alternative editor may be
specified using
[prolog_edit:edit_command/2](https://www.swi-prolog.org/pldoc/doc_for?object=%27prolog_edit%3Aedit_command%27/2)
