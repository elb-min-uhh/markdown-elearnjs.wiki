# Extension Detection

If you want to detect used extensions in Markdown or Html code you can use the `ExtensionManager`.
This detection will be used in the conversion when `automaticExtensionDetection` is activated. But if you want to work with the result of the detection, for example to let the user edit the detected values before converting, you can manually use the `ExtensionManager`.

It is recommended to scan for all extensions at once with 
```js
scanHtmlForAll(html: string) : ExtensionObject;
```

or

```js
scanMarkdownForAll(markdown: string, 
                   markdownConverter?: MarkdownConverter) : Promise<ExtensionObject>;
```
As the names suggest, `scanHtmlForAll` will scan an Html string and `scanMarkdownForAll` will scan markdown code. Because the extension detection is only supported for Html, it is necessary to convert Markdown to Html before scanning. Therefore you can give your `markdownConverter` which can either be a `HtmlConverter` or a `PdfConverter`. If you do not do that, a default `HtmlConverter` will be used. This may change the result based on your used _Converter Settings_ but a different output is very unlikely.

Because the markdown conversion is based on promises, the `scanMarkdownForAll` function is asynchronous and will return a promise itself.

The ExtensionObject is a simple JavaScript object:

```js
var extensionObject = {
    includeQuiz: false,
    includeElearnVideo: false,
    includeClickImage: false,
    includeTimeSlider: false,
}
```

## Example Usage
```js
const MarkdownElearnJS = require('markdown-elearnjs');

var extensions = MarkdownElearnJS.ExtensionManager.scanHtmlForAll(html);
console.log(extensions); // { includeQuiz: true, 
                         //   includeElearnVideo: true
                         //   includeClickImage: false
                         //   includeTimeSlider: true }
```

or 


```js
var extensions = MarkdownElearnJS.ExtensionManager.scanMarkdownForAll(markdown)
    .then((extensions) => {
    console.log(extensions); // { includeQuiz: true, 
                             //   includeElearnVideo: true
                             //   includeClickImage: false
                             //   includeTimeSlider: true }
}, (err) => { console.error(err) });
```

## Single Scans

You can also scan for one extension at the time by using `scanForQuiz(html)`, `scanForVideo(html)`, `scanForClickImage(html)` and `scanForTimeSlider(html)`. All those functions return a `boolean`.