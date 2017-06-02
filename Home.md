Docgen is a Ruby gem that provides functionality to customize training material and presentation material. The base material is designed as a _template_ to which various custom attributes and content may be added, to prepare for particular events. 

## Wiki sections

* [Supported file types](https://github.com/neopragma/docgen/wiki/Supported-file-types)

## Supported file types

As of the time this was written, docgen supports the following file types:

* Plain text => plain text
* Markdown => HTML
* Markdown => LaTeX
* Markdown => PDF
* Microsoft PowerPoint .pptx => Microsoft PowerPoint .pptx

## Text replacement

[[https://github.com/neopragma/docgen/blob/master/images/docgen-text-replacement.png|alt="text replacement"]]

Docgen replaces _placeholders_ in the template document with values obtained from a list of key-value pairs, where the key matches the text of the placeholder. 

For example, assume a plain text template document contains the following line:

```
Welcome to beautiful ::class location::! 
```

Further assume the following key-value pair is defined in the database (the exact format is not important for this example):

```
"class location" => "Portland, Oregon"
```

When docgen processes the file, it will replace the text "::class location::" in the template document with the value "Portland, Oregon" from the database. The resulting file will contain the line:

```
Welcome to beautiful Portland, Oregon!
```

Text replacement works for all supported file types.

## Microsoft PowerPoint (.pptx) customization

[[https://github.com/neopragma/docgen/blob/master/images/pptx-customization.png|alt="pptx customization"]]

In addition to text replacement on slides, docgen can apply a custom theme to produce a presentation deck tailored to a particular audience. To use this feature, you must prepare a .pptx or .potx file with a PowerPoint "template" (theme) stored in the zipped package as ```ppt/theme/theme1.xml```. 

Do not create a "themed deck" by hacking up the slides individually. Docgen will not recognize this as any sort of "theme."

Here is a Microsoft support page that explains how to create a custom theme in PowerPoint: https://support.office.com/en-us/article/Create-your-own-theme-in-PowerPoint-83e68627-2c17-454a-9fd8-62deb81951a6

[In development: Support for inserting slides at selected points in the deck.]