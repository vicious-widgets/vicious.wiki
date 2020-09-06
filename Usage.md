When provided by an operating system package, or installed from source
into the Lua library path Vicious can be used as a regular Lua
library, to be used stand-alone or to feed widgets of any window
manager (e.g. Ion, WMII). It is compatible with Lua version 5.1 and above.

```lua
> widgets = require("vicious.widgets.init")
> print(widgets.volume(nil, "Master")[1])
100
```

# Usage within Awesome

Vicious will only load modules for widget types you intend to use in
your awesome configuration, to avoid having useless modules sitting in
your memory.

Add the following to the top of your `rc.lua`:

```lua
local vicious = require("vicious")
```

## Register a widget

Once you create a widget (a textbox, graph or a progressbar) call
`vicious.register()` to register it with Vicious:

    vicious.register(widget, wtype, format, interval, warg)

### widget

*Awesome* widget created with `widget()` or `awful.widget()` (in case of a
graph or a progressbar).

### wtype

Type: Vicious widget or `function`:

* Vicious widget type: any of the available (default, or custom)
  [widget type provided by Vicious](#widgets).
* function: custom function from your own *Awesome* configuration can be
  registered as widget types (see [Custom widget types](#custom-widget)).

### format

Type: `string` or `function`:

* string: `$key` will be replaced by respective value in the table `t` returned
  by the widget type. I.e. use `$1`, `$2`, etc. to retrieve data from an
  integer-indexed table (a.k.a. array); `${foo bar}` will be substituted by
  `t["{foo bar}"]`.
* `function (widget, args)` can be used to manipulate data returned by the
  widget type (see [Format functions](#format-func)).

### interval

Number of seconds between updates of the widget (default: 2). Read section
[Power and Caching](#power) for more information.

### warg

Some widget types require an argument to be passed, for example the battery ID.

`vicious.register` alone is not much different from
[awful.widget.watch](https://awesomewm.org/doc/api/classes/awful.widget.watch.html),
which has been added to Awesome since version 4.0. However, Vicious offers more
advanced control of widgets' behavior by providing the following functions.

## Unregister a widget

    vicious.unregister(widget, keep)

If `keep == true`, `widget` will be suspended and wait for activation.

## Suspend all widgets

    vicious.suspend()

See [example automation script](http://sysphere.org/~anrxc/local/sources/lmt-vicious.sh)
for the "laptop-mode-tools" start-stop module.

## Restart suspended widgets

    vicious.activate(widget)

If `widget` is provided only that widget will be activated.

## Enable caching of a widget type

    vicious.cache(wtype)

Enable caching of values returned by a widget type.

## Force update of widgets

    vicious.force(wtable)

`wtable` is a table of one or more widgets to be updated.

## Get data from a widget

    vicious.call(wtype, format, warg)

Fetch data from `wtype` to use it outside from the wibox
([example](#call-example)).
