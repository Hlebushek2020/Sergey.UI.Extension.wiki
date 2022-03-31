# Classes
## ThemeUri
Contains constants for uniform theme resource identifiers and a method for obtaining such an identifier for a theme
### Properties
Name|Description
-|-
Light|
Dark|
### Methods
Name|Description
-|-
Get()|
# Enums
## Theme
Contains the constants of all available themes
### Fields
Value|Number Value|Description
-|-|-
Light|0|
Dark|1|
# Structures
## DisplayTheme
 public DisplayTheme(Theme value)
        {
            Value = value;
        }
Theme Value { get; }
  public string Display
        {
            get
Used to display the theme title in Russian