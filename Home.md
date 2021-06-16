## Description

Unicode methods for Ruby.

## Installation
`gem install notation`

## Synopsis
```ruby
# Run with -Ku
require 'notation'

λ { puts "hello" } # => "Hello"
∑ [1,2,3]          # => 6
√ 49               # => 7.0
```

## Author's Notes

This library was inspired by the (now dead) programming language Fortress, an offshoot
of Fortran, created by (also dead) Sun Microsystems. Fortress supported unicode operators baked into
the language.

https://en.wikipedia.org/wiki/Fortress_(programming_language)

## Misc

The default branch is now "πρῶτον" instead of "master". This was in part because of a recent push by some members of the community that felt that the word "master" was historically insensitive, at least in the US. Normally I would use "main" because it's short and simple, but given the nature of this library, I felt like being a bit cheeky.

For those wondering, it's ancient Greek for "first", "foremost" or "prime". With my background in Ancient History I chose this partly because I thought it was an appropriate name for the 'main' branch, but partly because of my memories of graduate school. Specifically, we read Aristotle's _Poetics_ in ancient Greek, and part of the introduction came to mind:

`"λέγωμεν ἀρξάμενοι κατὰ φύσιν πρῶτον ἀπὸ τῶν πρώτων"`
  - Let us begin, according to first principles, at the beginning.

## Author

Daniel Berger
