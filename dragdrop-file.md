# dragdrop-file component
An area where drag and drop client file to replace input type file.
@in progress
![dragdrop-file component](https://raw.githubusercontent.com/terresolide/formater-commons-components-vjs/master/screenshot/dragdrop-file-empty.png)
![dragdrop-file component](https://raw.githubusercontent.com/terresolide/formater-commons-components-vjs/master/screenshot/dragdrop-file.png)
## example
```html
<dragdrop-file  max-files="3" ext="pdf" lang="en" color="#990000"></dragdrop-file>
```

## props
### :lang
> language
* String `'fr'` or `'en'`
* Default `'fr'`

### :ext
> list of accepted extensions separate by coma
* String 
* Default `'png,jpeg,jpg,gif'`

### :color
> hexadecimal color of the buttons, background of the component is filled with this highlighted color (80%)
* String
* Default: `'#54a1a1'`

### :width
> component width in pixels, else use parent width
* Number 
* Default: `null`

### :max-files
> the maximum of files, the user can add. Unlimited if not specified
* Number
* Default: `null`

## Emit Events
### @receiveFile
> Where `event.detail = {index: index, file: file}` with file is an instance of File

### @removeFile
> Where `event.detail = {index: index, filename: filename}`

## Listen to Events
### aerisTheme
> Then change background and button colors