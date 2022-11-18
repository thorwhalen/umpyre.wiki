# A source for fun metasyntactic variables

[Metasyntactic variable: huh?](https://en.wikipedia.org/wiki/Metasyntactic_variable)

Basically we want to create a lists of fun string sequences

When writing test or doctests, are just demoing code, you sometimes want to use a string sequence, either as a:
* actual sequence: `['foo', 'bar', 'baz', 'qux']`
* mapping: `{'foo': 'bar', 'baz': qux'}`
* actual string: `"foo bar bax qux"`

`foobar` is known, and fine, and up to 3 elements, has the advantage of being known, but (1) there only three letter words (what if you need to test something with variable lengths?) and (2) it's a bit boring. 

Perhaps we can make a source of funner, and more varied, string sequences to chose from.
Maybe a little search functionality sitting on top. 

Could be themed (e.g. list of fruits, presidents, etc.) or short sentences (e.g. scraped from [six word quotes](https://kidadl.com/quotes/best-6-word-quotes-to-motivate-and-inspire-you) or such. 


