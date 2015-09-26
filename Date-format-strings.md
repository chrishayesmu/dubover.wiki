## Overview ##

The "Chat timestamp format" option gives you precise control over how timestamps are displayed in the chat window. Most people can use the originally-set value or one of the premade formats below. Advanced users can see a breakdown of exactly how the dates are formatted at the bottom of the page.

If you want to keep the regular dubtrack timestamps, which are relative timestamps such as "about 2 hours ago", erase the contents of the "Chat timestamp format" field and apply.

## Premade formats ##

| Description                     | Sample output       | Format string     |
| ------------------------------- | ------------------- | ----------------- |
| Default dubtrack timestamps.    | about a minute ago  | (leave blank)     |
| Basic 12-hour time.             | 9:45 PM             | h:mm tt           |
| Basic 24-hour time.             | 21:45               | H:m  m            |
| 12-hour time with date.         | Fri Dec 31, 9:45 PM | ddd MMM d h:mm tt |
| 24-hour time with date.         | Fri Dec 31, 21:45   | ddd MMM d H:mm    |
| 12-hour time with numeric date. | 12/31/15 9:45 PM    | M/d/yy h:mm tt    |
| 24-hour time with numeric date. | 12/31/15 21:45      | M/d/y H:mm        |

## Breakdown of format options ##

The date format strings are based on [C# format strings](https://msdn.microsoft.com/en-us/library/8kb3ddd4%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396). A limited subset of the format specifiers in C# are implemented within dubover.

Any part of the format string which isn't recognized as a format specifier is ignored and passed through as-is to the output string. This includes `:` and `/`, which are treated specially in C#.

The list below is chosen based on what's most likely to be useful to the most people. If you see a specifier you'd like to use, [file an issue](https://github.com/chrishayesmu/dubover/issues) and it'll be looked at.

These are the available specifiers:

* `d`
* `dd`
* `ddd`
* `h`
* `hh`
* `H`
* `HH`
* `m`
* `mm`
* `M`
* `MM`
* `MMM`
* `s`
* `ss`
* `tt`
* `yy`
* `yyyy`