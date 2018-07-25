# łączenie obiektów
> * gdzie a,b to np. listy, albo jsony etc.
> * const a = { a: 1, b: 2 }
> * const b = { a: 2, c: 3, d: 4}
## es5
> * obiect.assing(a,b)

## es6
> * {...a, ...b}
> * ogólnie jest tak, że ...obj wstrzykuje wszystkie podobiekty/propsy obiektu obj

# deklaracja funckji
## es5
> * --function greetings (name) {
> * ----return 'hello ' + name
> * --}

## es6
> * --const greetings = (name) => {
> * ----return `hello ${name}`;
> * --}

lub

> * --const greetings = (name) =>  `hello ${name}`;

# łączenie stringów
## es5
> * 'hello ' + name

## es6
> * `hello ${name}`

# wyciąganie danych z obiektu/jsona do podobiektów
> var obj1 = { a: 1, b: 2, c: 3, d: 4 }
## es5
> * var a = obj1.a
> * var b = obj1.b
> * var c = obj1.c
> * var d = obj1.d

## es6
> * const {
> * a,
> * b,
> * c,
> * d
> * } = obj1

# definiowanie obiektów typu json
## es5
> * var a = 1
> * var b = 2
> * var c = 3
> * var d = 4
> * var obj1 = { a: a, b: b, c: c, d: d }

## es5
> * var a = 1
> * var b = 2
> * var c = 3
> * var d = 4
> * var obj1 = { a, b, c, d }

# Promises
## es5
> nie znam

## es6
> * resolve and reject request promise
> * jak request jest resolve, to wołamy then
> * a jak reject, to wołamy catch

# import/export modułów
## es5
> * module.exports = myModule;
> * var myModule = require('./myModule');

## es6
> * export default myModule;
> * import myModule from './myModule';

## wywoływanie funckji
## es5
> * -- var messages = ids.map(function (value, index, list) {
> * ----  return 'ID of ' + index + ' element is ' + value + ' ' // explicit return
> * --})

## es6
> * -- var messages = ids.map((value, index, list) => `ID of ${index} element is ${value} `)