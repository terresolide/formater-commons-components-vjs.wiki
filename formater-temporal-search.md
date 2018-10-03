# formater-temporal-search

## example
```
<formater-temporal-search  name="index" width="200px" options="['un', 'deux', 'trois']"  ></formater-temporal-search>
```

## props
### :lang

>  * String `fr` or `en`
>  * default: `fr`

### :format
> * string for the date display format 
> * default: `DD/MM/YYYY`

### :daymin
> * the minimum date wanted (in format `YYYY-MM-DD`)
> * default: `1970-01-01`

### :daymax
> * the maximum date wanted (in format `YYYY-MM-DD`). Can also be `now`
> * default: 'now'

### :pattern
> * pattern used during manual entry
> * default: `(0?[1-9]|[12][0-9]|3[01])\/(0?[1-9]|1[012])\/[0-9]{4} ` (_match the default date format_)

## Emit events
### temporalChangeEvent
> when one of the two value change
> with event.detail like  `{ name: 'start', value: '2018-02-01'}` or `{ name: 'end', value: '2018-12-01'}`

## Listen to events
### aerisTheme      
> Then change color
### aerisResetEvent 
> Then reset to default value 
### aerisSearchEvent 
> Then add to event detail like `{start: '2018-02-01', end: '2018-09-12'}`
