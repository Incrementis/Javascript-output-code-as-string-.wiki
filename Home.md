# Welcome to the Javascript-output-code-as-string- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-closures-over-strings-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-recursion-with-arguments.callee-/wiki)
***

Javascript´s method _**toString**_ allows the developer to get the code of a function as a string, like the following example should show:

```javascript

function myCode()
{
	console.log("Hello World!");
}

myCode.toString();

//Output could look like this without /* and */:
/*
"function myCode()
{
	console.log("Hello World!");
}"
*/
```
It seems there is no defined standard by [ECMAScript](https://www.ecma-international.org/ecma-262/6.0/#sec-number.prototype.tostring) for the output result of a function as string with the _**toString**_ method.  

But there are limits of outputing code as string with the _**toString**_ method. Here follows one example:
```javascript
/*
    continuation of the first listing (code above)
*/

myCode.bind(null).toString();

//Output could look like this without /* and */:
/*
"function () { [native code] }"
*/
```
📕 The _**[native Code]**_ could mean that the method _**bind**_ has been coded in a different language then javascript, like [C](https://en.wikipedia.org/wiki/C_(programming_language)) or [C++](https://en.wikipedia.org/wiki/C%2B%2B). This refers not only to the _**bind**_ method, it seems.

Because of its limitations such use of _**toString**_ should be considered carefully.

# Content

The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-output-code-as-string-/blob/master/wiki_images/Figure1.png)

* 🅱️ utton "_GET CODE_" gets the code from the function _**changableCode**_ with the method _**toString**_ found within the file "**code.js**".

* 🅱️ utton "_SAVE CODE_" saves the code found in the textarea into a .js file. For that, it opens a window in which the user should select the file "**code.js**".

* 🅱️ utton "_ACTIVATE CODE_" reloads the page, so the new code could take effect.

* Into the textarea the user can rewrite the code of the function _**changableCode**_.

To use the project just download the files and execute "**index.html**". Note that all files(folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.