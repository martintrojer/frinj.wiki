# Using the Calculator

If you havn't looked at the [example calculations](https://github.com/martintrojer/frinj/blob/master/src/frinj/examples.clj) yet, start there.

Frinj values (or numbers) are slightly different from normal Clojure ones. They also hold the a unit of measure. Frinj uses a defrecord called [fjv](https://github.com/martintrojer/frinj/blob/master/src/frinj/core.clj#L91) to represent the number + unit-of-master data. All Frinj operator and converters operate on fjv-s. 

One of the main goals Frinj is to marry Clojure idiomatic calculations with the fluent syntax provided by Frink. To do thus, the frinj.calc namespace provides some helper functions to easilly build and convert fjv's. The main function for this purpose is simply called `fj`.

## fj

fj takes a parameter list which consist of numbers, units and operators. Here is some examples

* `(fj 1)` give a unit-less value of one 
* `(fj 1 :inch)` gives a value representing one inch
* `(fj 10 :miles :per :hour)` 10 miles/hour
* Please note the multiplication is implicit if not `:per` is used, so `(fj 10 :miles :hour)` will give a value with a m*s unit instead of a m/s unit

## to

## to-date
 