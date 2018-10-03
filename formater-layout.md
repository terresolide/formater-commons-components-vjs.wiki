# formater-layout
Define page style and change color with aeris-theme
## example
```
<formater-layout>
  <header>My Header</header>
  <aside>My menu</aside>
  <main>
   <div class="formater-wrapper">
   </div>
   </main>
   <footer>My footer</footer>
</formater-layout>
```

## Listens to events
### aerisTheme
> Then change background color and others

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
