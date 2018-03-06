MRI is the most commonly used Ruby interpreter and is also often referred to as "CRuby". As the de-facto Ruby implementation, MRI sets the standard for what "Ruby" as a language actually is. Changes to MRI effectively represent changes to the Ruby language itself.

## Better pre-compilation support

Loading libraries is overhead for invoking ruby interpreter, especially it hurts bootstrap performance.

There are some bottlenecks:

* (a) finding file
* (b) read and parsing file
* (c) compiling file (includes optimization)

Bootsnap (and recent Rails) uses these technique so this project will help many Ruby on Rails developers.

### File location data base support

For (a), "File location DB" will help. We can build a db with `Gemfile` working with bundler.

### Improve packing algorithm for binary file

For (b) and (c), Ruby 2.4 was released with pre-compilation support (and bootsnap uses it).
However, it makes big binary. We can shrink this data structure.

* **Recommendation**: This hack will be merged easily and make people happy :)
* **Prerequisites**: C and Ruby
* **Programming areas include**: Data structure
* **Estimated difficulty level**: Medium
* **Potential mentors**: @ko1

## Ruby on a huge memory machine

If you run memory consuming Ruby process (100GB+ for example) on huge memory machine, Ruby shows some performance issues. 

### Termination

The most clear issue is long termination time.
It consumes some seconds to terminate Ruby process though normal process finishes immediately.

### Collection data type

If you make a Hash object with millions of keys, you got huge overhead. This is because this behavior conflicts with GenGC algorithm. We can make GenGC friendly data structures.

### Others

Maybe nobody tries such memory eating ruby process so that you will be the first explorer.

* **Recommendation**: Hack may be easy compare with other ideas.
* **Prerequisites**: C and Ruby
* **Programming areas include**: Data structure
* **Estimated difficulty level**: Medium
* **Potential mentors**: @ko1

## Experimental Type Annotation Syntax Support

The [Crystal programming language](https://crystal-lang.org/) has demonstrated how a static type annotation syntax can be ergonomically and unambiguously added to a Ruby-like grammar, e.g.

```
class Greeter
  def initialize(name : String)
    @name = name
  end

  def greet
    puts "Hello, #{@name}"
  end
end
```

[Feature #9999 on bugs.ruby-lang.org](https://bugs.ruby-lang.org/issues/9999) proposes adding a similar syntax to Ruby. It has received a lot of skepticism from Ruby's core developers, but a concrete proposal of how to go about adding it in the form of running code may help make the argument, and also help foster additional research into static typing in Ruby. Similar features have landed in many languages similar to Ruby, such as Python's [PEP 484](https://www.python.org/dev/peps/pep-0484/) and [PEP 526](https://www.python.org/dev/peps/pep-0526/) or [PHP type declarations](http://php.net/manual/en/migration70.new-features.php).

The goal of this project is to implement a proposed patch to MRI which implements "Feature #9999" with the suggestion of looking towards Crystal for inspiration. This would NOT involve writing a type checker: past Ruby GSoC projects in this space have shown that implementing actual type checking makes the project far too involved to be completed in the GSoC timeframe. Instead, the project would have the following concrete goals:

- Extend MRI's [parse.y](https://github.com/ruby/ruby/blob/trunk/parse.y) with syntactic support for Crystal-like type annotations. Ideally the project would add most of the [type annotation syntax presently available in Crystal](https://crystal-lang.org/docs/syntax_and_semantics/types_and_methods.html)
- Extend [Ripper](http://ruby-doc.org/stdlib-2.5.0/libdoc/ripper/rdoc/Ripper.html) (Ruby AST API) to emit type annotation information as part of the parse tree it produces. This will enable other Ruby tooling, including potential future Ruby type checkers, to consume the type information. A previous Ruby GSoC project, "StrongRuby", can be looked to for inspiration here, as it added similar type information to the AST produced by the pure Ruby [whitequark/parser](https://github.com/whitequark/parser/) project: https://github.com/strongruby/parser/compare/master...strongruby:gsoc
- Produce a detailed proposal to include these changes in future (e.g. 3.0) releases of MRI by creating a new issue on https://bugs.ruby-lang.org in the spirit of PEP 484/526.

To reiterate: this project will not involve checking types: aside from exposing type information through the Ripper API, all type information will be ignored and silently discarded at parse time, even if it contains errors which even the most rudimentary type checker should catch. However, by adding this initial support to MRI itself, the goal is to provide a foundation for future research into writing Ruby type checkers.

Though this is Ruby GSoC project, since MRI is written in C the programming work will almost exclusively be in C. Students interested in undertaking this project should have a reasonably good familiarity with the C language.

* **Prerequisites**: C, yacc or experience with similar (LA)LR parser generators a plus
* **Programming areas include**: C, formal grammars, type theory
* **Estimated difficulty level**: Difficult
* **Potential mentors**: [@tarcieri](https://github.com/tarcieri/)