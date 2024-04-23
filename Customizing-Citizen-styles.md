This page is about how you can customize Citizen styles on your wiki.

[Click here](https://github.com/StarCitizenTools/mediawiki-skins-Citizen/wiki/Adapting-Citizen-styles) for information on how to adapt Citizen styles on your wiki.

## Note
To allow site styles to work on some special pages, you will need to set [$wgAllowSiteCSSOnRestrictedPages](https://www.mediawiki.org/wiki/Special:MyLanguage/Manual:$wgAllowSiteCSSOnRestrictedPages) to `true`.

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

### Changing color scheme
Citizen uses CSS variables to control the color scheme of the UI.

[Supported extensions](https://github.com/StarCitizenTools/mediawiki-skins-Citizen#skinstyles) use the same variables. Please feel free to [open an issue](https://github.com/StarCitizenTools/mediawiki-skins-Citizen/issues) or [submit a PR](https://github.com/StarCitizenTools/mediawiki-skins-Citizen/pulls) if you want to [add new support](https://github.com/StarCitizenTools/mediawiki-skins-Citizen/wiki/Adding-extension-SkinStyles). 

#### Themes
You can use these class to define custom styles for each theme.

Class | Description
:--- | :---
`.skin-citizen-light` | Light theme
`.skin-citizen-dark` | Dark theme

#### Surface color
Property | Description
:--- | :---
`--color-surface-0` | **Site background only** (e.g. surface that has the same color as site background)
`--color-surface-1` | Surface background 1 (e.g. modal, dropdown) (this has the same color as site background (#fff) in light mode)
`--color-surface-2` | Surface background 2
`--color-surface-3` | Surface background 3
`--color-surface-4` | Surface background 4

#### Primary color
Citizen uses the HSL syntax for primary color to calculate right color for different themes.

Primary colors are then apply throughout all UI elements, including all supported extensions through skinStyles.

By default, Citizen uses the Wikimedia UI default primary color: ![#36c](https://via.placeholder.com/15/36c/000000?text=+) `#36c` / `hsl(220,60%,50%)`

To change your primary color, simply convert your desired color to HSL to set the following variables:

Property | Description | Default value
:--- | :--- | :---
`--color-primary__h` | Hue of primary color in light mode | `220`
`--color-primary__s` | Saturation of primary color in light mode | `60%`
`--color-primary__l` | Lightness of primary color in light mode | `50%`

#### Text color
Property | Description
:--- | :---
`--color-base` | Base text color (e.g. body text)
`--color-base--emphasized` | Emphasized text color (e.g. title)
`--color-base--subtle` | Subtle text color (e.g. caption)

#### Examples
To customize light theme color scheme, you can:

```css
/* Make light theme great again */
:root.skin-citizen-light {
    --color-surface-0: red;
    --color-surface-1: lime;
    --color-surface-2: fuchsia;
    --color-surface-3: yellow;
    --color-surface-4: aqua;
    --color-base: blue;
    --color-base--emphasized: darkblue;
    --color-base--subtle: cornflowerblue;
}
```

## Changing fonts
Citizen uses CSS variable to define fonts used through the skin and extension styles.

You can change the default fonts by simply redefining the CSS variables.

Since Citizen uses variable fonts heavily, it is recommended to use a variable font for replacement so the
font styles are preserved.

Property | Description | Default value
:--- | :--- | :---
`--font-family-citizen-base` | Default fonts, used in most places | `'Roboto'`
`--font-family-citizen-serif` | Serif fonts, used in blockquotes and some cases | `'Roboto Serif'`
`--font-family-citizen-monospace` | Monospace fonts, used in editors and code blocks | `'Roboto Mono'`