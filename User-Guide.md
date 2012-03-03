# Using the Calculator

If you havn't looked at the [example calculations](https://github.com/martintrojer/frinj/blob/master/src/frinj/examples.clj) yet, start there.

Frinj values (or numbers) are slightly different from normal Clojure ones. They also hold the a unit of measure. Frinj uses a defrecord called [fjv](https://github.com/martintrojer/frinj/blob/master/src/frinj/core.clj#L91) to represent the number + unit-of-master data.

All Frinj operator and converters operate on fjv-s. 

