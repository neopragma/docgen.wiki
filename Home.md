Docgen is a Ruby gem that provides functionality to customize training material and presentation material. The base material is designed as a _template_ to which various custom attributes and content may be added, to prepare for particular events. 

The basic functionality is to merge the template document with custom text values to produce a copy of the document that is tailored for a particular audience. 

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

