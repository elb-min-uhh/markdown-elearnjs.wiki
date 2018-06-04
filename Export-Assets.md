# Export Assets

If you want to export the [elearn.js](https://github.com/elb-min-uhh/elearn.js)
assets, you can simply use

```js
var path = `C://this/is/some/example/path/`;
var options = {
    includeQuiz: true
};
MarkdownElearnJS.ExtensionManager.exportAssets(path, options).then(() => {
    console.log("Successfully exported.");
}, err => console.error(err));
```

The assets will then be stored as `C://this/is/some/example/path/assets/`.
Without any options only the basic `elearn.js` will be exported. In the options
object you can set these values
```js
var options = {
    includeQuiz: true,
    includeElearnVideo: false,
    includeClickImage: true,
    includeTimeSlider: false
};
```