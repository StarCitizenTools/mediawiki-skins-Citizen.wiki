## Applying Citizen styles in templates
There are multiple ways to apply Citizen styles in your wiki's templates through CSS variables:
1. [Extension:TemplateStyles](https://www.mediawiki.org/wiki/Extension:TemplateStyles), you will also need [Extension:TemplateStylesExtender](https://www.mediawiki.org/wiki/Extension:TemplateStylesExtender) to use CSS variables
1. [Extension:CSS](https://www.mediawiki.org/wiki/Extension:CSS)
1. `MediaWiki:Citizen.css` on your wiki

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

## Helpful classes
* `.skin-citizen-{THEME NAME}` - use to target specific themes. (e.g. `.skin-citizen-dark` for dark theme)
* `.floatright` - responsive float right, commonly used in templates like infobox.
* `.floatleft` - responsive float left.
* `.floatnone` - clear both sides.

## Common conversions
### Colors
#### Accent
Name | Description | WMUI equivalent
:--- | :--- | :---
`--color-primary` | Primary color | ![#36c](https://via.placeholder.com/15/36c/000000?text=+) `#36c`
`--color-destructive` | Destructive color | ![#d33](https://via.placeholder.com/15/d33/000000?text=+) `#d33`
`--color-success` | Success color | ![#00af89](https://via.placeholder.com/15/00af89/000000?text=+) `#00af89`
`--color-warning` | Warning color | ![#fc3](https://via.placeholder.com/15/fc3/000000?text=+) `#fc3`

#### Border
Use the following rule, you might have to specify which border (e.g. `border-top-color` for `border-top`)
```css
border-color: var( --border-color-base );
```

#### Surface
Name | Description | WMUI equivalent
:--- | :--- | :---
`--color-surface-0` | **Site background only** | ![#fff](https://via.placeholder.com/15/fff/000000?text=+) `#fff`
`--color-surface-1` | Surface background 1 **(This is not the same as background 0)** | ![#fff](https://via.placeholder.com/15/fff/000000?text=+) `#fff`
`--color-surface-2` | Surface background 2 | ![#f8f9fa](https://via.placeholder.com/15/f8f9fa/000000?text=+) `#f8f9fa`
`--color-surface-3` | Surface background 3 | ![#eaecf0](https://via.placeholder.com/15/eaecf0/000000?text=+) `#eaecf0`
`--color-surface-4` | Surface background 4 | ![#c8ccd1](https://via.placeholder.com/15/c8ccd1/000000?text=+) `#c8ccd1`, ![#a2a9b1](https://via.placeholder.com/15/a2a9b1/000000?text=+) `#a2a9b1`

#### Shadow
Name | Description | WMUI equivalent
:--- | :--- | :---
`--box-shadow-card` | Card shadow | `@box-shadow-card`
`--box-shadow-dialog` | Dialog shadow | `@box-shadow-dialog`

#### Text
Name | Description | WMUI equivalent
:--- | :--- | :---
`--color-base--emphasized` | Emphasized text color for title text | ![#000](https://via.placeholder.com/15/000/000000?text=+) `#000`
`--color-base` | Base text color for body text | ![#202122](https://via.placeholder.com/15/202122/000000?text=+) `#202122`
`--color-base--subtle` | Subtle text color for caption text | ![#54595d](https://via.placeholder.com/15/54595d/000000?text=+) `#54595d`, ![#72777d](https://via.placeholder.com/15/72777d/000000?text=+) `#72777d`

### Icons
#### Patching icon color in dark theme
Icons might need to be "flipped" to be visible in dark theme. Simply add the following rule to the direct element that contains the icon:
```CSS
filter: invert( 1 ) hue-rotate( 180deg );
```