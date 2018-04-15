# Welcome to the Javascript-output-code-as-string- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-closures-over-strings-/wiki)|
[NEXT PROJECT  :arrow_forward: ](#)
***

Javascript´s method _**ToString**_ allows the developer to get the code of a function as a string. Like the following example should show:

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
It seems there is no defined standard by [ECMAScript](https://www.ecma-international.org/ecma-262/6.0/#sec-number.prototype.tostring) for the output result of a function as string with the _**ToString**_ method.  

But there are limits of outputing code as string with the _**ToString**_ method. Here follows one example:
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

Because of its limitations such use of _**ToString**_ should be considered carefully.

# Content

STILL IN WORK!