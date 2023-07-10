XMENU(1) - General Commands Manual

# NAME

**xmenu** - menu utility for X

# SYNOPSIS

**xmenu**
\[**-w**]
\[**-N**&nbsp;*name*]
\[**-p**&nbsp;*position*]
\[*title*]

# DESCRIPTION

**xmenu**
is a menu for X.
It reads a list of newline-separateditems from standard input;
shows a menu for the user to select one of the items;
and writes the selected item into standard output.

The options are as follows:

**-N** *name*

> Specifiy the
> **res\_name**
> member of the
> XClassHint(3)
> property.
> Ar name
> is used to retrieve resources.
> If not specified, defaults to the command that
> **xmenu**
> was invoked as
> (that is, the
> basename(3)
> of its
> **argv\[0]**).

**-p** *position*

> Set the position to spawn
> **xmenu**.
> Without this option,
> **xmenu**
> spawns next to the cursor.
> Position is a string of the form
> **GEOMETRY\[:MONITOR]**,
> where
> **GEOMETRY**
> is a geometry parsed by
> XParseGeometry(3).
> **MONITOR**
> is the number of the monitor the geometry is relative to (counting from 0);
> it can instead be a string like
> "**current**"
> or
> "**cursor**",
> specifyingthe monitor where the cursor is on.

**-w**

> Asks the window manager to draw a border around the menu.
> This makes
> **xmenu**
> start torn off.

Each item read from standard input has the following format
(bracket groups optional elements):

	[TABS] [IMAGE TABS] LABEL [TABS OUTPUT] NEWLINE

or

	[TABS] [:] NEWLINE

The components are as follows:

*	The initial tabs indicate the menu hierarchy:
	items indented with a tab are placed in a submenu of the preceding item not indented.
	An item without initial tabs is a top-level item.

*	The image is a string of the form
	"**IMG:/path/to/image.png**".
	It specifies the path to an image file to be shown as icon at the left of the entry.
	If the path does not begin with
	"*/*",
	"*./*",
	or
	"*../*",
	the file is searched on the paths specified in the
	`ICONPATH`
	environment variable.

*	The label is the string that will be shown as an item in the menu.
	An item without label or with a single colon
	(**:**)
	as label is considered a separator and is drawn as a thin line in the menu
	separating the item above from the item below.

*	The output is the string that will be output after selecting the item.
	If an item does not have tabs after the label, its label is used as its output.
	If the output is empty or is a colon
	(**:**),
	the item cannot be selected.

*	The newline terminates the item specification.

If the argument
*title*
is given, the title of the menu window is set to it.

# USAGE

**xmenu**
is controlled by the mouse, but can also be controlled by the keyboard.
Items can be selected using the arrow keys.
Tab (with and without Shift), Home, End, Enter and Esc, and 1-9 keys.
Itams can also be selected by typing the first several characters in it.

**Down**

> Cycle through the items in the regular direction.

**End**

> Selects the last item in the menu.

**Esc**

> Go to the menu above in the hierarchy or exit
> **xmenu**.

**Home**

> Selects the first item in the menu.

**Left**

> Go to the menu above in the hierarchy.

**Right**, **Enter**

> Select the highlighted item.

**Shift-Tab**

> Cycle through the items in the reverse direction.
> When the type-to-select feature is active, cycle through matching items instead.

**Tab**

> Cycle through the items in the regular direction.
> When the type-to-select feature is active, cycle through matching items instead.

**Up**

> Cycle through the items in the reverse direction.

Additional key bindings can be set at compile time by changing the
*config.h*
file.

# RESOURCES

**xmenu**
understands the following X resources.
They must be prefixed with either the
"**XMenu**"
class, or the name given with the
**-N**
command-line option, followed by a period.

**activeBackground**

> The backround color of selected items in the menu.

**activeForeground**

> The color of the label text of selected items in the menu.

**alignment**

> If set to
> "**left**",
> "**center**",
> or
> "**right**",
> text is aligned to the left, center, or right of the menu, respectively.
> By default, text is aligned to the left.

**background**

> The background color of non-selected items in the menu.

**borderColor**

> The color of the border around the menu.

**borderWidth**

> The size in pixels of the border around the menu.

**faceName**

> Font for drawing text.
> If the value is prefixed with
> "**xft:**"
> (case insensitive), then
> **xmenu**
> uses the
> Xft(3)
> library for drawing text;
> and fallback fonts can be specified by delimiting the fonts with commas.
> If the value is prefixed with
> "**x:**"
> or
> "**x11:**"
> (case insensitive), then
> **xmenu**
> uses the X11 library for drawing text.

**faceSize**

> The size, in points of the font.
> This only affects
> Xft(3)
> fonts.

**foreground**

> The color of the label text of non-selected items in the menu.

**gap**

> The gap, in pixels, between the menus.

**maxItems**

> Maximum number of items to be displayed in a menu.
> If a menu has more than this number of items, they will be scrolled with arrow buttons.

**opacity**

> Background opacity as a floating point number between 0.0 and 1.0 inclusive.

**separatorColor**

> The color of the separator between items in the menu.

**shadowThickness**

> The size in pixels of the Motif-like 3D relief.

**tearOff**

> If set to
> "**True**",
> "**On**",
> or
> "**Enable**",
> creates a dashed line on the top of each non-windowed menu to tear them off into a new windowed menu.

**topShadowColor**, **middleShadowColor**, **bottomShadowColor**

> The color of the top/light, middle and bottom/dark parts of the Motif-like 3D relief.
> Setting these resources override
> **background**
> and
> **separateColor**.

# ENVIRONMENT

The following environment variables affect the execution of
**xmenu**.

`DISPLAY`

> The display to start
> **xmenu**
> on.

`ICONPATH`

> A colon-separated list of directories used to search for the location of image files.

# EXAMPLES

The following script illustrates the use of
**xmenu**.
The output is redirected to
sh(1),
creating a command to be run by the shell.

	$!/bin/sh
	
	xmenu <<EOF | sh &
	Applications
		IMG:./web.png	Web Browser	firefox
		IMG:./gimp.png	Image Editor	gimp
	Terminal (xterm)			xterm
	Terminal (urxvt)			urxvt
	Terminal (st)				st
	
	Shutdown				poweroff
	Reboot					reboot
	EOF

For example, by selecting "Applications", a new menu will appear.
Selecting "Web Browser" in the new menu opens firefox.

# SEE ALSO

xclickroot(1),
X(7)

UNIX - July 9, 2023