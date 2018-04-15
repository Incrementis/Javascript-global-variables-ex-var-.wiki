# Welcome to the Javascript-global-variables-ex-var- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-unicode-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-keyword-with-/wiki)
***

In Javascript it is possible to declare global variables without the keyword _**var**_. It is pointed out that global variables should be used with caution, due to unexpected behaviour it can cause.

A declaration could look like as following:

```javascript

//Instead "var number = 10;"
number = 10;

```

Interestingly global objects like _**JSON**_ can be overwritten. It is recommended not to overwrite, because these kind of objects often provide better performance than an own implementation.

A pitfall of global variables in Javascript is that they can be declared unintentionally. For example a variable declared without keyword _**var**_ within a function turns automatically into a global variable.


## Content

Starting "**index.html**" in a web browser should show a content as seen below. 

![ERROR: No image found!](https://github.com/Incrementis/Javascript-global-variables-ex-var-/blob/master/wiki_images/Figure1.jpg)

Short Explanation:

* Item "_Global_" is the output of a global variable which was declared without keyword _**var**_ 

* Item "_Overwrite JSON_" overwrites the JSON object and shows the result with the "_BREAK_" button

* Item "_Local as Global_" shows the result of a globally declared variable within a function


The colored areas are just for a better readability in the wiki and are not part of the content.
To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.

