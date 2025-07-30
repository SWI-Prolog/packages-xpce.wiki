# Porting xpce to SDL

## Design Issues

  - [x] E.g., the tree images of `nav` should use foreground and
    background colour.   Think about dark theme!
	- [x] Support `kind<-bitmap`.  This maps black pixels to the foreground and white pixels to the background.
  - [x] How can we deal with grabbing the mouse?
    - Wayland grabs the pointer in a down/drag/up sequence.
	  - [x] Forward to initial window
    - Wayland refuses to grab the pointer except for down/drag/up sequence
    - [x] Set this in the application and forward all mouse events
	  to the grabbing window?
	  - [x] Add event->frame to keep track of the original frame
	  - [x] Adjust get_xy_event() to use the proper logic:
		- [x] If receiver in ev->frame, we can do the usual logic
		- [x] Else we cannot determine the position.  Fail?
  - [x] How to deal with monitors/displays?   As is, we had multiple X11 connections, each represented by a display and on that sub-areas which represented multiple monitors.  SDL only has multiple displays.  Displays may have different "pixel densities"
    - [x] Removed class `monitor`
    - [x] Allow for multiple instances of display and handle dynamic adding/deleting displays
    - [x] Update the `frame-display` when a frame is moved to another display.
    - [x] How to deal with hi-res displays?  SDL uses logical coordinates.   By default, these are 1:1 mapped on traditional displays and typically 1:2 on hi-res displays such as 4K monitors and Mac retina displays.
      - [x] Tell SDL we are hi-res aware.  This means the SDL window is in raw pixels
      - [x] Make our XPCE window backing pixmap match the SDL window resolution
      - [x] Use cairo_scale() to allow us using logical coordinates
      - [x] Make frame (SDL window) redraw aware of the scaling.
    - [ ] Use the logical/physical mapping to rescale windows using Ctrl+0-
      - [x] Currently, several classes can change there font using these shortcuts.
    - [x] Support multiple displays with different logical/physical mappings.  It seems SDL takes care of that "by magic".
  - [x] How to deal with frame<-confirm and `frame<-confirm_centered`
    - [x] Pass window instead of point?
  - [x] How to deal with waiting for sockets, etc.
    - [x] Have a thread waiting for them and send a user event?
  - [ ] How to introduce transparency?   At the device/graphical level? Alternatively, at the colour level.
    - [x] Class colour now support RGBA.   We probably still will introduce the alpha channel at other places.
  - [ ] Fill with images?
  - [ ] Work around SDL _main thread_ issues.  Windows can only be created in the
        thread that called `SDL_Init()`.  But, right now, it seems we can no longer
	call `SDL_Init()` from a background thread.  Possibly we can initialize the
	video subsystem in a background thread?  This seems to lock the SDL notion
	of the main thread.
	- It is claimed that on MacOS, SDL_Init() can only be used from the main thread.
	- After the latest Fedora 42 update, calling SDL_Init() from another thread
	  causes the Gtk window decoration to fail.
	- [ ] We need better support for using multiple threads interactively
	  - [ ] Deal with Prolog flags.  Introduce globally scoped flags? Is this a
			flag property or a `set_prolog_flag/2` alternative?
			Cause new flags to be globally scoped?
	  - [ ] Deal with command line history


## TODOs for replacing X11/Win32

  - [x] Support `image<-greyed` in `library(imageops)`.
    - [x] Added `image<-grayscale`
  - [x] Draw inside images.
  - [x] Handle failure of get_xy_event()
  - [x] Implement tooltips
    - [ ] Not properly placed and resized when moving between adjacent objects with a tooltip.  See PceDraw graphical menu.
  - [x] Implement graphical selection using inverted colours
  - [ ] Close popup if pointer leaves the owning window and popup?
    - [ ] Allow for a delay?
  - [ ] Graphics
	- [x] Arc
    - [x] Arrow
	  - [x] Use cairo's subpixel scaling for better rendering of rotated arrows
	- [x] Ellipse
	- [x] Bezier curve
      - [x] Now uses interpolated path.  Should use Cairo native
  - [x] Allow fill patterns to be specified as `foreground` or `background`.  This makes them adjust to the current colour.
  - [ ] Modify frame drawing by (1) pre-paint window areas with the
    window background (removes need for r_clear_outside()) and
	draw nice lines for dragable borders.   The advantage is that
	that works server-side.  Basically, that is the border around
	all windows and lines between the sub tiles.
	- [x] Clean windows and remove r_clear_outside()
	- [ ] Paint frame background as border and areas between tiles, indicating which can be resized.
  - [x] Use SDL_SetAppMetadata() and friends before SDL_init()
  - [x] Reimplement in_pce_thread() using SDLs primitives for that.  See sdl.c,
        `sdl_send()`
  - [x] Implement creating cursors from images.
  - [ ] Implement receiving drop events from other applications.   Generates an `SDL_DropEvent` event.  See https://wiki.libsdl.org/SDL3/SDL_DropEvent

## TODOs for XPCE next generation

  - [x] Implement class `epilog` and allow running a Prolog thread with
        I/O attached to it, replacing `swipl-win`.  Nicknamed _Epilog_
        See [[Replacing swipl‐win]]
  - [ ] Introduce floats for dimensions.   This is required for sub-pixel rendering using logical coordinates.  SDL uses floats, Cairo doubles and Pango fixed points (1/1024pt).
    - [x] Replace xpce Int type to represent a tagged float, loosing 1 bit mantisse.
    - [x] Support this in the Prolog interface
    - [x] Introduce C `Num` type as synonym for `Int`
    - [x] Introduce type `num` for the new non-object numeric type.
    - [ ] Re-introduce type `int` for values that need to be integer.
    - [ ] Modify class `number` to be the class equivalent of `num'.
    - [ ] Make class `real` and deprecated subclass of class `number`.
    - [ ] Replace most use of the `real` type with `num`.
    - [ ] Gradually change the `sdldraw.c` functions to use doubles and arithmetic inside graphical classes to use doubles.  Start with classes where it matters most
      - [x] arrow (avoid skewed arrows under non-90-degrees angles)
      - [x] class `text_cursor` to make triangle neat on even-pitched fonts.
  - [ ] Add automatic theme selection.  See `SDL_GetSystemTheme()`
    - [x] Added `display<-system_theme`.
  - [ ] Use Pango font metrics to replace `UNDERLINE_PEN` and `UNDERLINE_SEP`.
  - [ ] Replace Postscript generation by Cairo.
  - [ ] Add PDF generation based on Cairo
  - [ ] Add transparency for graphicals
  - [ ] Add (matrix) transform to graphics.  Should this be at the level
        of class `device` or `graphical`?

## Bugs

  - [x] ws_load_image() should properly cleanup the SDL surface
        or create the ciaro surface as a copy.
  - [ ] According to nvdia-smi, there is a video memory leak while scrolling around in a big file.
  - [ ] Scrolling a long file (library(clpfd)) lags while dragging the scrollbar.  Can we early skip the redraw?  Maybe poll
	for messages until we get none? Yes, see `SDL_HasEvents()`
  - [x] Popup window is a little too big
  - [x] When displayed on a sub-window, popup is misplaced.
  - [x] Opening a popup on a tab label raises an error (wrong `@arg1` context)
  - [ ] Moving and resizing objects "sprays"
    - [ ] In part solved using `FloatArea()`.  See `r_box()` and `r_ellipse()`
  - [x] GUI debugger shows background below binding window
  - [x] GUI debugger variable window toggle of pin bitmap does not clear.
  - [x] PceDraw menus are white.  Somehow the converted .png does not draw transparent.
  - [ ] Select tool of visual hierarchy does not handle cursor well.
  - [x] Visual hierarchy finding sub-graphicals seems buggy.
  - [x] Gui tracer on test_chat/0: jump over sentence/5 messes up the stack view.
  - [ ] Handle double-width characters in Epilog.  One option might be to fill two cells.  First with the real char and the one after with a special char value, e.g., `-1`.  That would keep wrapping work as it should.
  - [x] xpce colour demo does not work properly
  - [x] `gxref/0` does not work properly.
    - [x] Popups do now show
    - [x] Drag and drop does not work.  Does SDL support that?

### Windows port bugs

  - [x] Repaint in Epilog windows is sometimes incomplete, requires some interaction with the window to complete painting.
  - [x] Epilog window does not go to start of line after entering a query.
  - [ ] Unicode `> 0xffff` support
    - [x] Displaying `text` objects to respect UTF-16.
    - [ ] Class `text_image` (editor).  Probably use `uint32_t` for character array
    - [x] Class `terminal_image` (Epilog) uses own defined `uchar_t`.
    - [ ] Use `uchar_t` for wide PceString?  

### MacOS issues

  - [x] Set `TERM` to `xterm` in bundle.  Possibly on all platforms for Epilog.
  - [x] For the bundle
    - [x] Set initial working directory to ~/Documents/Prolog
    - [x] Save and restore working directory in an XDG file

## Testing

  - Test X11: `SDL_VIDEODRIVER=x11 src/swipl gr.pl`. Seems to work
    nicely.
  - Headless testing: `SDL_VIDEODRIVER=dummy src/swipl gr.pl`
