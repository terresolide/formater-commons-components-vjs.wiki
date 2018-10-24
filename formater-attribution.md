# formater-attribution
Display an attribution sentence like _Component developed by ForM@Ter_ with link to component repository and ForM@Ter portal

## example
```html
<formater-attribution  lang="en" name="My component" url="https://github.com/terresolide/formater-commons-components-vjs"  position="BL"></formater-attribution>
```

## warning
Parent node must be have the property css `position` to `relative` so the sentence is well positioned

## props
### :name
> * String: component name
> * default: `Component`

### :lang

>  * String `fr` or `en`
>  * default: `en`

### :url
> * component repository url
> * default: NULL

### :linkcolor
> * color for link 
> * default: '#c8ad7f'

### :color
> * color for text
> * default: `#000000`

### :position
> * String among `BR`, `BL`, `TR`, `TL` _(ie Bottom Right, Bottom Left, Top Right, Top Left)_
> * default: `BR`

