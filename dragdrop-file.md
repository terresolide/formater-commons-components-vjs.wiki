# dragdrop-file component
An area where drag and drop client file to replace input type file.
@in progress

## example
```
<dragdrop-file  name="index" width="200px" options="['un', 'deux', 'trois']"  ></dragdrop-file>
```

## props
### :lang
> language
* String 'fr' or 'en' 
* Default 'fr'

### :ext
> list of accepted extensions separate by coma
* String 
* Default 'png,jpeg,jpg,gif'

### :width
> component width in pixels, else use parent width
* Number 
* Default: null

### :max-files
> the maximum of files, the user can add. Unlimited if not specified
* Number
* Default: null 

## Emit Events
### @receiveFile
Width event.detail is the file 

### @removeFile
Width event.detail is the filename

## Listen to Events
### aerisTheme
> Then change background and button colors