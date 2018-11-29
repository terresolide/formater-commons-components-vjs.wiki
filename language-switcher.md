# language-switcher
@todo rename formater-language-switcher

## example
```html
<language-switcher  lang="fr" ></formater-temporal-search>
```

## props
### :lang

>  * String `fr` or `en` or `MAIN`
>  * default: `en`

If `lang='MAIN'` search the browser language preference

## Emit events
### languageChange 
> * Where target = document
> * Trigger when user switch language 
> * event.detail= selected language (ie `'fr'` or `'en'`)

### change 
> * where target = self
> * Trigger when user switch language 
> * event= selected language (ie `'fr'` or `'en'`)

## Listen to events
### languageRequest     
> Then trigger languageChange event with current language