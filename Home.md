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
.
..
...
*/
myCode.bind(null).toString();

//Output could look like this without /* and */:
/*
"function () { [native code] }"
*/


```


STILL IN WORK!