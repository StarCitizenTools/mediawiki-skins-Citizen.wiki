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