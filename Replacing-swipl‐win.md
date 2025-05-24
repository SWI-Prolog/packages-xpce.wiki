swipl-win has two implementations: one using the Win32 GDI and one using Qt for MacOS and Linux.  The Win32 version is getting outdated and the Qt version is a heavy dependency.  This sub-project will replace both by an XPCE on SDL+Cairo based embedded terminal.

## Design

This project adds a class `terminal_image`, similar to `text_image` that provides the basic terminal emulation as an XPCE subclass of `graphical`.  Outline

  - Use the Windows `swipl-win` code that implements a two-dimensional terminal with _savelines_ and ANSI escape code handling.
    - Wrap the code into class `terminal_image`, using XPCE's core infrastructure.
    - Allow a Prolog thread to act as "client"
      - On non-Windows system, use a PTY for the interface.  This way we can reuse the `editline` command line editor.  Also `shell/0,1` and friends work out-of-the-box.