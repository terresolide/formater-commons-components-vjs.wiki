# formater-alert-message
A component to display message with background black transparent.
![formater-alert-message screenshot](https://raw.githubusercontent.com/terresolide/formater-commons-components-vjs/master/screenshot/formater-alert-message.png)
## example
```html
<formater-alert-message  :msg="['Hello Guy','How are your?']" playing="true"></formater-alert-message>
```

## props
### :msg

>  *  String, Array stringified of messages _(text can contains html entities but not quot)_
>  * Default: `''`     _(if empty the box is not visible)_

### :playing
> * Boolean  indicate if waiting
> * Default: `false`

## Emit events
NO

## Listen to events
NO