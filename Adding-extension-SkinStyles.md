Please see [here](https://github.com/StarCitizenTools/mediawiki-skins-Citizen#skinstyles) for current status of SkinStyles.

## Step by step guide
1. Go to the extension's repository
1. Set the branch to `REL1_35` _(if none exists use master)_
1. Open `extension.json` _(root directory)_
1. Copy the value of `"name"` and create a folder with that name under the `skinStyles/extensions/` folder in Citizen's repo
1. Find `"ResourceModules"` in `extension.json`
1. For each of the ResourceModules that contains a `"styles"` object:
   1. Create a LESS file using the name of the ResourceModule (e.g. `ext.tabberNeue.less`) and place it inside the folder that you created
   1. Place and fill in the below documentation header on the top of the file ([example](https://github.com/StarCitizenTools/mediawiki-skins-Citizen/blob/7eea4b9f8a64741af690578c702dff68a653ef98/skinStyles/extensions/WikiEditor/ext.wikiEditor.less#L1)):
      ```less
      /*
       * Citizen
       *
       * SkinStyles for <EXTENSION NAME>
       * Module: <MODULE NAME>
       * Version: <BRANCH> <COMMIT>
       *
       * Date: <LAST UPDATED DATE, in YYYY-MM-DD>
      */
      ```
   1. Open the CSS/LESS files defined in the `"styles"` object in `extension.json`
   1. Copy the styles and only keep and add rules that you need _(if there are multiple files, please prepend the styles with a comment containing the name of the file ([example](https://github.com/StarCitizenTools/mediawiki-skins-Citizen/blob/7eea4b9f8a64741af690578c702dff68a653ef98/skinStyles/extensions/WikiEditor/ext.wikiEditor.less#L11)))_
   1. Open `skin.json` in Citizen _(root directory)_
   1. Find `ResourceModuleSkinStyles` in `skin.json`
   1. Edit and add the line below ([example](https://github.com/StarCitizenTools/mediawiki-skins-Citizen/blob/7eea4b9f8a64741af690578c702dff68a653ef98/skin.json#L525)):
      ```json
      "+<MODULE NAME>": "<RELATIVE PATH TO LESS FILE>",
1. Submit a Pull Request on GitHub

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