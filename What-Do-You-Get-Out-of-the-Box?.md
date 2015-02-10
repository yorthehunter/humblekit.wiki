## What do you get out-of-the-box?
### Base
Base styles affect all parts of every application that uses the framework. They help setup the browser and support the other parts of the framework.

- `_mixins.scss`
	 - A few custom Sass mixins that help support the framework
- `_reset.scss`
	 - A custom browser reset
	 - Helps to reduce inconsistent experiences between browsers
- `_typography.scss`
	 - All default styling for type-related tags
	 - All helper classes and placeholders related to typography
	 - Responsive classes to help manage type sizes on different viewports
- `_variables.scss`
	 - All Sass variables used by the framework
	 - Organized by component
	 - Most variables are declared with `!default` which means that they can be overridden after they have been initialized
	 - Override variables in `_custom_variables.scss`
	 
### Elements
Elements are components of the framework that either directly style or specifically extend standard HTML tags and their children (e.g. `<table>` or `<form>`)

- `_flex.scss`
	 - Set up simple flexbox displays
	 - Flex list for a list (`ul` or `ol`) that displays as a flexbox
	 - Useful for a more modern way of displaying flexible content and UI elements
	 - [More on flexbox here »](http://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- `_forms.scss`
	- Basic form styling (inline by default)
	- Form helper classes
- `_links.scss`
	- Basic styles and helper classes for links
	- Also for helping other elements present like standard links
- `_lists.scss`
	- Basic styles and helper classes for lists
	- Overrides browser defaults in all cases for a more consistent appearance
- `_tables.scss`
	- Basic styles and helper classes for lists
	- Options for combinable table styles (e.g. striped & hoverable tables)
	
### Modules
Modules are bits of UI that can be placed anywhere in an app and aren't tied to any HTML tag or element.

- `_buttons.scss`
	- Buttons are typically combinations of classes (or placeholders) used to create flexible button styles
	- Buttons have many options in order to adjust the appearance according to application needs
	- `input[type='submit']`, `button`, `input[type='button']` all get basic default styling
	- Responsive styles to help make buttons mobile-friendly
- `_media.scss`
	- A very basic take on the media object
	- [More on the media object here](http://www.stubbornella.org/content/2010/06/25/the-media-object-saves-hundreds-of-lines-of-code/)
	
### Structure
Structure refers to styles that affect the layout of a page or UI. These are classes and placeholders meant to help rapidly develop the layout of an application. This means not only building up, but also tearing down the structure of a UI, so having classes like these really take big steps in making the process simpler in a team environment (even if it means muddying the markup a little bit).

- `_containers.scss`
	- Containers "contain" content by appropriately shaping the layout at different breakpoints
- `_grid.scss`
	- A simple, custom grid framework
	- Responsive and `@extend`able
- `_layout.scss`
	- All other classes that affect the way content is laid out on the screen
	- Position, padding, margin, display classes
	- Responsive classes for displaying or hiding content at various viewport sizes
	- Floats, centering, and vertical alignment helpers
	- All helpers are defined as classes *and* placeholders
	
### Theme
Theme classes and placeholders are the flashier, more colorful aspects of the GUI.

- `_decorations.scss`
	- Decorations are modular components used to help create basic UI elements
	- Borders, radius, and shadow classes and placeholders
	- Mixins for creating custom classes and placeholders, too
- `_skins.scss`
	- Skins also help create UI elements, but focus more on colors rather than shapes
	- Background, text color, and "skins" classes and placeholders
	- Mixins for creating custom classes and placeholders, too 