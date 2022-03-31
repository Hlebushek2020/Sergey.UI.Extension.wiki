# Classes
## ThemeUri
Contains constants for uniform theme resource identifiers and a method for obtaining such an identifier for a theme
### Properties
Name|Description
-|-
Light|Returns uri for light theme
Dark|Returns uri for dark theme
### Methods
Name|Description
-|-
Get()|Returns the Uri of the given theme
# Enums
## Theme
Contains the constants of all available themes
### Fields
Value|Number Value|Description
-|-|-
Light|0|Light theme
Dark|1|Dark theme
# Structures
## DisplayTheme
Used to display the theme title in Russian
### Constructors
Name|Description
-|-
DisplayTheme(Theme)|Initializes a new instance of the DisplayTheme structure for the given theme
### Properties
Name|Description
-|-
Value|Returns the theme
Display|Returns the theme name in Russian
### Methods
Name|Description
-|-
GetThemes()|Returns a list of themes to display