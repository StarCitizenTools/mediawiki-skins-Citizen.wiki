This page is about how you can customize Citizen styles on your wiki.

[Click here](https://github.com/StarCitizenTools/mediawiki-skins-Citizen/wiki/Adapting-Citizen-styles) for information on how to adapt Citizen styles on your wiki.

## Setting default preferences on your wiki
Simply set the following CSS declarations in the `:root` element. The new value will be picked up by the skin and reflect on the preferences modal.

Property | Description | Default value
:--- | :--- | :---
`font-size` | Base font size | Browser default (usually `16px`)
`--width-layout` | Width of the content | `960px`
`--line-height` | Line height of the text | `1.6`

For example, putting the following code on `MediaWiki:Citizen.css` will set the default page width to `1280px`.
```css
:root {
    --width-layout: 1280px; /* Slightly wider content */
}
```

## Changing the primary color
Citizen uses the HSL syntax for primary color to calculate right color for different themes.

Primary colors are then apply throughout all UI elements, including all supported extensions through skinStyles.

By default, Citizen uses the Wikimedia UI default primary color: ![#36c](https://via.placeholder.com/15/36c/000000?text=+) `#36c` / `hsl(220,60%,50%)`

To change your primary color, simply convert your desired color to HSL to set the following variables:

Property | Description | Default value
:--- | :--- | :---
`--color-primary__h` | Hue of primary color in light mode | `220`
`--color-primary__s` | Saturation of primary color in light mode | `60%`
`--color-primary__l` | Lightness of primary color in light mode | `50%`

## Changing fonts
Citizen uses CSS variable to define fonts used through the skin and extension styles.

You can change the default fonts by simply redefining the CSS variables.

Since Citizen uses variable fonts heavily, it is recommended to use a variable font for replacement so the
font styles are preserved.

Property | Description | Default value
:--- | :--- | :---
`--font-family-base` | Default fonts, used in most places | `'Roboto',system-ui,-apple-system,sans-serif`
`--font-family-serif` | Serif fonts, used in blockquotes and some cases | `Georgia,serif`
`--font-family-monospace` | Monospace fonts, used in editors and code blocks | `'SFMono-Regular','Menlo','Roboto Mono','Consolas','Liberation Mono','Courier New',monospace`