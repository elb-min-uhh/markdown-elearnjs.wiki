# Conversion

To convert some markdown code to Html you can simply use

```js
var htmlConverter = new MarkdownElearnJS.HtmlConverter();

// save as file
htmlConverter.toFile(markdown, filePath, rootPath).then((filename) => {
    console.log(filename);
}, err => console.error(err));

// only the html if you want to save it yourself
htmlConverter.toHtml(markdown).then((html) => {
    console.log(html);
}, err => console.error(err));
```

Or for Pdf conversion

```js
var pdfConverter = new MarkdownElearnJS.PdfConverter();

// save as file
pdfConverter.toFile(markdown, filePath, rootPath).then((filename) => {
    console.log(filename);
}, err => console.error(err));

//get a buffer
pdfConverter.toBuffer(markdown, rootPath).then(() => {
    console.log();
}, err => console.error(err));

// only the html if you want to use your own render framework
pdfConverter.toHtml(markdown).then((html) => {
    console.log(html);
}, err => console.error(err));
```

## Interface

Both the `HtmlConverter` and the `PdfConverter` support the following functions:

```js
toHtml(
    markdown: string,            // the markdown code
    options?: ConversionObject); // see Conversion Options
toFile(
    markdown: string,            // the markdown code
    file: string,                // output file path e.g: "C:\\example\output.html"
    rootPath: string,            //
    options?: ConversionObject,  // see Conversion Options
    forceOverwrite?: boolean);   // if true, existent file will be overwritten
```

Most of these parameters should be obvious.
* __markdown__: the raw markdown code.
* __options__: see [Conversion Options](#conversion-options).
* __file__: the full output path including the file name and type.
* __rootPath__: the path to the parent directory of the original markdown file.
This is necessary for relatively linked files.
* __forceOverwrite__: if set to true, the output file defined by `file` will
be overwritten if existent.

Parameters followed by a `?` are optional and will be replaced by default values if not given.

### PDF Converter Interface

The PDF converter supports the additional function `toBuffer`. 
Excluding the `file` parameter, the interface is equal to the `toFile`.

## Converter Settings

When creating a `HtmlConverter` or `PdfConverter` you can set some settings.
These settings are meant to be rather constant and thus you do not have to
set them in each conversion.

There are general settings, which can be set for both converters, and 
converter specific settings.

To set these options use

```js
var htmlConverter = new MarkdownElearnJS.HtmlConverter(options);
// or
var htmlConverter = new MarkdownElearnJS.HtmlConverter();
htmlConverter.setOptions(options);
htmlConverter.setOption('headingDepth', 2);
```

or

```js
var pdfConverter = new MarkdownElearnJS.PdfConverter(options);
// or
var pdfConverter = new MarkdownElearnJS.PdfConverter();
pdfConverter.setOptions(options);
pdfConverter.setOption('headingDepth', 2);
```

### General Converter Settings

These are the default settings:

```js
var options = {
    'newSectionOnHeading': true,
    'headingDepth': 3,
    'useSubSections': true,
    'subSectionLevel': 3,
    'subsubSectionLevel': 4
};
```

* __newSectionOnHeading__ (boolean): Whether the create `<section>` elements on 
specific headings or not.
* __headingDepth__ (integer): The last heading level to add a `<section>` to. (1-6)
* __useSubSections__ (boolean): If sub- and subsubsections are created at a specific 
heading level (subSectionLevel, subsubSectionLevel) 
* __subSectionLevel__ (integer): Level from which on created sections are subsections.
* __subsubSectionLevel__ (integer): Level from which on created sections are subsubsections.

For more information on `elearn.js` sections check the 
[atom-elearnjs wiki](https://github.com/elb-min-uhh/atom-elearnjs/wiki/Syntax-Extensions#sections).

### PDF Converter Settings

The PDF settings are an addition to the _general converter settings_. You can combine these 
options in one object. The pdf specific option defaults are:

```js
var options = {
    'newPageOnSection': true,
    'contentZoom': 1,
    'customHeader': "",
    'headerHeight': "0",
    'customFooter': "...", // this code is too long to be displayed here
    'footerHeight': "17mm",
    'customStyleFile': undefined,
    'chromePath': undefined,
    'puppeteerOptions': undefined,
    'keepChromeAlive': false
};
```

* __newPageOnSection__ (boolean): Whether to insert a page break before every section or not.
* __contentZoom__ (float): Zoom factor for the HTML rendering. (e.g. 1.5 will display everything 
50% larger, if possible)
* __customHeader__/__customFooter__ (string): 
    * Each can be set to html based on `headerTemplate` and `footerTemplate` as described in https://pptr.dev/#?product=Puppeteer&version=v1.8.0&show=api-pagepdfoptions
    * You can change the style by adding a `style` attribute
    * Example below
* __headerHeight__/__footerHeight__ (string):
    * Changes internal settings of header and footer height
    * You can use strings like `1.7cm` or `12px` with units `px, mm, cm, in`
    * Do not use any spaces
* __customStyleFile__ (string):
    * You can insert an absolute path to add an additional CSS file
    * This file can overwrite elearn.js specific styles for the PDF Output
* __chromePath__ (string):
    * You can insert an absolute path to the chrome executable
    * This can be used if the bundled chrome does not work for some reason (e.g. on ARM architectures)
    * Only use if you know what you're doing
* __puppeteerOptions__:
    * Customized launch options for puppeteer
    * Recommended to be only used when necessary
    * Check https://pptr.dev/#?product=Puppeteer&version=v1.8.0&show=api-puppeteerlaunchoptions
* __keepChromeAlive__:
    * If set to true, the chromium instance will kept running as long as possible
    * Reduces PDF conversion time after the first startup
    * Will automatically restart if launcher options change
    * If set to `false` the running instance will be terminated
         * Always set to false when done if you want to your programm to terminate correctly

#### Examples

##### customHeader / customFooter

```html
<div style="text-align: right; padding: 7mm; 10mm">
  <span class="date"></span> - <span class="pageNumber"></span>
</div>
```

This will create headers or footers like `9/18/2018 - 7`.

## Conversion Options

Conversion options can be used in every conversion function: 

```js
htmlConverter.toHtml(markdown, options);
pdfConverter.toPdfHtml(markdown, options);
pdfConverter.toFile(markdown, file, rootPath, options, forceOverwrite);
pdfConverter.toBuffer(markdown, rootPath, options, forceOverwrite);
```

These options tend to be different for every file converted, which is why they have 
to be given as parameter for every conversion.

### General Options

The general options include following values

```js
var options = {
    bodyOnly: false,
    language: "en",
    automaticExtensionDetection: false,
    removeComments: false,
    includeQuiz: false,
    includeElearnVideo: false,
    includeClickImage: false,
    includeTimeSlider: false
};
```

* __bodyOnly__ (boolean): Will return only the basic conversion of the markdown file. 
There is no correct `<html>` or `<body>` surrounding it. Should not be used for actual saving. 
Might be useful if you want to scan the output for extensions 
(`MarkdownElearnJS.ExtensionManager.scanForQuiz(html)`, ...)
* __language__ (string) ["en", "de"]: Will include the `elearn.js` language selection in the 
`<head>` of the Html.
* __automaticExtensionDetection__ (bool): Whether to automatically scan for extensions or not. 
Might be overwritten by explicit `includeXY` below.
* __removeComments__ (bool): Whether to automatically remove all Html comments (`<!-- ... -->`) in the output or not.
* __includeQuiz__/__includeElearnVideo__/__includeClickImage__/__includeTimeSlider__ (boolean): 
Whether to include the specific extension or not.

### HTML Conversion Options

For the function `toFile` you can additionally overwrite the following default values

```js
var options = {
    exportAssets: false,
    exportLinkedFiles: false,
};
```

By default `toFile` will only export the actual _.html_ file. 

If you want to export the necessary _elearn.js_ assets set `exportAssets: true`. This way the basic assets and all included extensions will be exported to a `assets` folder next to the output file.

When publishing a _.html_ file, you most likely would like to include your linked images. When exporting to a different folder, relative links will no longer work. Absolute links will not work when publishing either. Therefore you can set `exportLinkedFiles: true`. The markdown will then be converted and all linked files, no matter if linked with an absolute or relative path, will be extracted to the `assets` folder next to the output file. Detected files are images, videos, audio files, stylesheets and scripts, when used in corresponding html tags. So basically everything linked in a `img, source, script, link` after the html conversion.

### PDF Conversion Options

For the functions `toFile` and `toBuffer` you can additionally set a value for `renderDelay`.

```js
var options = {
    renderDelay = 1000, // in ms
};
```

For more information on why to use a render delay check the [atom-elearnjs wiki](https://github.com/elb-min-uhh/atom-elearnjs/wiki/Settings#pdf) for _Delay of HTML rendering_.