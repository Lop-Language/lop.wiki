You can use the API to parse lop files right from your node module.
### Note: lop v1.0.4+ is required!
First, install lop for your node module;
```sh
npm install lop-language
```
Next, require lop in your module.
```javascript
var lop = require('lop-language')
```
Now, you can parse lop using the following methods;
```javascript
// Returns parsed html code read from the file.
lop.toHtml('path/to/file.lop')
```

```javascript
// Returns parsed html code
lop.toHtmlCode(`
text>
Hello, World!
<<
`)
```

```javascript
// Returns parsed markdown code read from the file.
lop.toMarkdown('path/to/file.lop')
```

```javascript
// Returns parsed markdown code
lop.toMarkdownCode(`
text>
Hello, World!
<<
`)
```