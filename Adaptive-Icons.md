# Adding custom icons
The icons in the app are automatically redrawn to match the current color scheme.

To process the newly added icon, you must replace the color code in the `"stroke"` or `"fill"` attribute
of the desired element with the `"currentColor"` line in the svg file. If this is not done, the colors will be static and unreadable in some theme.