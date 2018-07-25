## Default Parameters in ES6
> * var link = function(height = 50, color = 'red', url = 'http://azat.co') {
> * w es5 każdy trzeba było robić tak: **height = height || 50;**

## Template Literals in ES6
> * let string = `cos tam ${zmienna}

## Multiline string
> * `some
> * string`

## Destructuring Assignment
> * czyli to takie cos, że obiekt jest robierany na mniejsze
> * var {username, password} = req.body, gdzie req.body ma username i password

działa to też z tablicami

> * [line1, line2, line3, , line5] = file.split('\n')

## Enhanced Object Literals
> * Object.create - funkcja, która robi z obiektu prototyp

## konstruktor
> * super(params) - jak jako param przekazane są obiekty o jakiejś nazwie i nasza klasa ma takie obiekty, to automatycznie je do niej przepisuje

## arrow function
> * (event) => {this.sendData()} - automatycznie binduje this

## Promises

## Let
> scope blokowy, a nie jakiś zjebany taki jak z var

## const
> takie jak let, tylko, że immputable 

## classes - klasy
> * można deklarować klasy
> * klasy mają konstruktory - constructor
> * można dziedziczyć po klasach - a extends b
> * można wywoływać konstruktor bazowy przy pomocy super()
> * można tworzyć gettery
> * tworzymy je tak `let accounts = new AccountModel(5)`
> * do metod odwołujemy się tak `accounts.getName()`
> * do zmiennych odwołujemy się tak `accounts.accountsData`

## Modules
> * eksportowanie/importowanie przy pomocy metod (export/import)

