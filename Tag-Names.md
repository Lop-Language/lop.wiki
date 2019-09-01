# Tag Names
## h
```
h>[contents]
```
### translates to
```html
<h1>[contents]</h1>
```
## hh
```
hh>[contents]
```
### translates to
```html
<h2>[contents]</h2>
```
## hhh
```
hhh>[contents]
```
### translates to
```html
<h3>[contents]</h3>
```
## hhhh
```
hhhh>[contents]
```
### translates to
```html
<h4>[contents]</h4>
```
## hhhhh
```
hhhhh>[contents]
```
### translates to
```html
<h5>[contents]</h5>
```
## hhhhhh
```
hhhhhh>[contents]
```
### translates to
```html
<h6>[contents]</h6>
```
## code
```
code-[language]>
[contents]
<
```
### translates to
```html
<pre><code class="language-[language]">[contents]</code></pre>
```
## text
```
text>
[contents]
<
```
### translates to
```
<p>[contents]</p>
```
## link
```
link>[url]
```
### translates to
```html
<a href="[url]">[url]</a>
```
## hypertext link
```
link-[text]>[url]
```
### translates to
```html
<a href="[url]">[text]</a>
```
## same line link
```
%link>[url]
```
### translates to
```html
<a href="[url]">[text]</a>
```

## same line hypertext link
```
%link-[text]>[url]
```
### translates to
```html
<a href="[url]">[text]</a>
```

## image
```
image>[pathtoimage]
```
### translates to
```html
<img src="[pathtoimage]"></img>
```

## css
```
css>
[css]
<
```
### translates to
```html
<style>[css]</style>
```