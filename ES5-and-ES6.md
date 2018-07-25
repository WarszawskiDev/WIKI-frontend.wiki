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

> lub

> * --const greetings = (name) =>  `hello ${name}`;