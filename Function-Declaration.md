## 1. Naming
   - The name of a function should be the shortest form of a verb/phrase that is representative of what the function/method should do.
   e.g If you are creating a function that returns a capitalized form of a given word, use `capitalize()` as the function name, if you are creating a function that returns the nth term of a sequence, then use the name `getNthTerm()`

## 2. JavaScript Documentation
   - To give context to what a function is doing, we can easily adopt the format shown below:
```js
/**
 * Brief description of what the method/function is to do or is doing.
 *
 * @param { dataType } argument/parameter(s) the function accepts
 *
 * @returns { dataType } returnVariable description of the return variable
 */
```
 e.g 
```js
/**
 * This method returns the capitalised form of a word
 *
 * @param { string } word - word to be capitalized
 *
 * @returns { string } capitalized word
 */

capitalize(word) {...} or const capitalize = function() {...}
```
Note that there should be a blank line between doc types to ensure readability

## 3. White Space
There should be a new line after declaring variables in a function and a new line before return statements. There can and should also be blank lines between `logical chunks of code` within the function. Empty first lines within functions are, however, disallowed. This is to allow easy readability. See the example below to get more context:

```js

/**
 * This function capitalizes each word in a sentence and/or paragraph
 *
 * @param { string } sentence - e.g. `hello world`
 *
 * @returns { string } capitalizedWord - e.g `Hello World.`
 */
const capitalize = (sentence) => {
  const patternMatcher = /(^|\s)[a-z]/g;

  const capitalizedWord = sentence.replace(patternMatcher, (sentence: string) => (sentence.toUpperCase()));

  return capitalizedWord;
};

```