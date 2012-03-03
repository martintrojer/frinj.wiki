Frinj shares the dataset for units, prefixes etc with [Frink](http://futureboy.us/frinkdocs/).

It uses Frink's [units.txt](https://github.com/martintrojer/frinj/blob/master/resources/units.txt) file for building up it's own database. The `units.txt` file is written in the Frink programming language, so Frinj contains a [parser](https://github.com/martintrojer/frinj/blob/master/src/frinj/parser.clj) for (a subset) of that language. It can parse enough to slurp the file, with a few minor edits (search for the tag `<<Frinj edit>>` in the file for details.

The database has to built up interactively as the date file is parsed since units and prefixes are defined as function of previous defined ones.

This process is rather slow, so Frinj also comes with a pre-parsed version of it's database.

### Frink clone?

Frinj was never intended to be a clone of Fink, and thus does not support the entire Frink language. But since it's a Clojure DSL, it doesn't have to! There was a couple of reasons I decided to create frinj; 

* I wanted the power of frink but with Clojure idioms. 
* Frink isn't open source. 
* I wanted to have some fun.