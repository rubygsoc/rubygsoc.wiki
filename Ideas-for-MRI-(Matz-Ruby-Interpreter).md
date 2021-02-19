MRI is the most commonly used Ruby interpreter and is also often referred to as "CRuby". As the de-facto Ruby implementation, MRI sets the standard for what "Ruby" as a language actually is. Changes to MRI effectively represent changes to the Ruby language itself.

## Improve RBS toolchain

There are many chances to improve [RBS (the standard type signature for Ruby)](https://github.com/ruby/ruby-signature) toolchain. One of the major areas waiting for improvements is _generating RBS from other type definitions_, like RDB schema and schema for serialization formats.

The followings are examples of the projects:

* RBS generation from Rails database schema definition (`db/schema.rb` file).
* RBS generation from Rails ActiveRecord classes.
* RBS generation from Protocol Buffers data definition (`.proto` files).
* RBS generation from MessagePack formats.
* RBS generation from JSON schema.
* RBS generation from YARD docs.

You can propose any idea to improve the RBS toolchain. (You will find a missing piece easily if you try to use the tools. 💨)

* **Recommendation**: We have been working for type checking support for Ruby for years. These projects will help making our type checking solution much more practical.
* **Prerequisites**: Ruby
* **Programming areas include**: Data structure
* **Estimated difficulty level**: Easy/Medium
* **Potential mentors**: @soutaro

You may find some tools already exist for Sorbet.

* https://github.com/chanzuckerberg/sorbet-rails (from Rails DB schema to Sorbet RBI.)
* https://github.com/AaronC81/sord (from YARD to Sorbet RBI.)

## Runtime type checking with RBS

We are working to provide optional _static_ type checking for Ruby, but also open for optional _runtime_ type checking too. This idea is to implement a runtime type checking library which cooperates with RBS type definitions.

* This is not to extend the Ruby language itself.
* Type definitions are given as RBS files, and the library does not assume any change to Ruby code.
* The library loads the type definitions and install hooks for each method to type check given arguments and return values.

The runtime checker will provide another option for type checking for Ruby, which gives another opportunity to Ruby developers to work with types. You can find a prototype of runtime type checker in [ruby/ruby-signature repo](https://github.com/ruby/ruby-signature/blob/master/lib/ruby/signature/test/hook.rb).

The goal of this idea is:

* To provide a type check library for Ruby program which type checks Ruby program with respect to RBS type definitions.
* It type checks method arguments and return values and applies the same checks to blocks.
* It should provide good performance. (The prototype makes Ruby code about 2x slower; this is the baseline.)
* It should be more compatible with Ruby programs. (The prototype uses `Module#prepend` to install hooks, but more compatible implementation is expected.)

This is really experimental idea. The goal is subject to change as we work for the idea.

* **Recommendation**: We have been working for type checking support for Ruby for years. These projects will help making our type checking solution much more beneficial.
* **Prerequisites**: Ruby
* **Programming areas include**: Data structure, Ruby runtime APIs
* **Estimated difficulty level**: Medium/Hard
* **Potential mentors**: @soutaro

## XDG compliant for the toolchains

The toolchains of the ruby language like rubygems, rdoc and irb is not compliant with [XDG configuration](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html). You code the users can use the XDG for their configurations

You can take over https://github.com/ruby/ruby/pull/2174 or implement the new pull-request.

* **Prerequisites**: Understand the linux configuration basics like dotfiles.
* **Programming areas include**: Ruby.
* **Estimated difficulty level**: easy-medium
* **Potential mentors**: @hsbt and @aycabta

## Improve TypeProf

TypeProf is a type analyzer which is bundled in Ruby 3.0. It is a kind of type inference tool; it reads a non-type-annotated Ruby program and generates a type signature of the program. See the following materials for TypeProf:

* [Type Profiler: Ambitious Type Inference for Ruby 3](https://www.slideshare.net/mametter/type-profiler-ambitious-type-inference-for-ruby-3-238384550): A slide deck to introduce TypeProf (formerly known as Type Profiler)
* [A documentation of TypeProf](https://github.com/ruby/typeprof/blob/master/doc/doc.md)
* [TypeProf milestones and TODOs](https://github.com/ruby/typeprof/blob/master/doc/todo.md): Big milestones and random ideas to improve TypeProf

As TypeProf is still preliminary, there is room for improvement. Please try TypeProf first, and propose any idea to enhance it.

* Prerequisites: Ruby
* Estimated difficulty level: Medium/Hard
* Potential mentors: @mame