# Using the Calculator

If you havn't looked at the [example calculations](https://github.com/martintrojer/frinj/blob/master/src/frinj/examples.clj) yet, start there. It will show the most common calculation patterns you might encounter.

Frinj values (or numbers) are slightly different from normal Clojure ones. They also hold the a unit of measure. Frinj uses a defrecord called [fjv](https://github.com/martintrojer/frinj/blob/master/src/frinj/core.clj#L91) to represent the number + unit-of-master data. All Frinj operator and converters operate on fjv-s. 

One of the main goals Frinj is to marry Clojure idiomatic calculations with the fluent syntax provided by Frink. To do thus, the frinj.calc namespace provides some helper functions to easilly build and convert fjv's. The main function for this purpose is simply called `fj`.

## fj

fj takes a parameter list which consist of numbers, units and operators. Here is some examples

* `(fj 1)` give a unit-less value of one 
* `(fj 1 :inch)` gives a value representing one inch
* `(fj 10 :miles :per :hour)` 10 miles/hour

Please note the multiplication is implicit if not `:per` is used, so `(fj 10 :miles :hour)` will give a value with a m*s unit instead of a m/s unit

* `(fj 10 1/2 :pi)` gives a value of 5*pi (again implicit multiplication)
* `(fj 1 :cm)` gives a value of 1/100 m. This uses prefixes, see the [units] (https://github.com/martintrojer/frinj/wiki/Units) page for more details

You can also convert with `fj`:

* `(fj :cm :to :inch)` give the values of how much 1 cm is in inches

## adding, dividing, comapring

So what if you want to add some values? Frinj has Clojure idiomatic functions for add, sub, mul, div and compare of fjv's.

* `(f+ (fj 2 :inches) (fj :cm))` adds 2 inches and one cm
* `(f_ (fj 25 :miles) (fj 2 :hours))` calculates a velocity

* `(f= (fj :inches) (fj :meters) (fj :feet))`  false; inches, meters and feet are not the same

## to

The :to 

## to-date
 