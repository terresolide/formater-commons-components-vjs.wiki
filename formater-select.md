# formater-select

## example
```html
<formater-select  name="index" width="200px" options="['un', 'deux', 'trois']"  ></formater-select>
```

## props
### :name

>   name, class

### :options
> * string represented array of select options  ex: `"un,deux,trois"` or `"['un', 'deux', 'trois']"` or    
> `"{ 'en': 'welcome', 'fr': 'bienvenue'}" ` for associative array
> * **required**  
> * Use simple quote in array

### :type
> * associative or simple (if associative  option is like `<option value="en">welcome</option>`, else `<option value="welcome">welcome</option>`)
> * default `simple`

### :multiple
> * default `false`

### :required
> * default `false`

### :size
> * height for multiple select 
> * default : number of options

### :width
> default: `auto`

### :color
> background color
> default `rgba(172, 220, 238, 0.3)` or if used aeris-theme, highlight primary color 


## Emit events
### @input
> when value change

## Listen to events
### aerisTheme      
> Then change color
### aerisResetEvent 
> Then reset to default value 
### aerisSearchEvent 
> Then add to event detail a field name: selected values
### selectMarkerEvent 
> If event.detail.component have same name than it, select the `value event.detail.value` 