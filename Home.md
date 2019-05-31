Checkout the selfoss webpage for further information: http://selfoss.aditu.de

## Useful tricks

### Batch edit a single field value of all erroring sources

```js
var newValue = "//td[@class='gl2m']/div[last()]";
var fieldName = "timestampselector";

Array.from(document.querySelectorAll('.source.error input[name='+fieldName+']')).forEach(function(i){ i.setAttribute('value', newValue); })
Array.from(document.querySelectorAll('.source.error button.source-save')).forEach(function(i){ i.click(); })
```