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

## Improve RBS toolchain

There are many chances to improve RBS (the standard type signature for Ruby) toolchain. One of the major areas is _generating RBS from other type definitions_, like RDB schema and schema for serialization formats.

The followings are examples of the projects:

* RBS generation from Rails database schema definition (`db/schema.rb` file).
* RBS generation from Rails ActiveRecord classes.
* RBS generation from Protocol Buffers data definition (`.proto` files).
* RBS generation from MessagePack formats.
* RBS generation from JSON schema.

You can propose any idea to improve the RBS toolchain. (You will find a missing piece easily if you try to use the tools. 💨)

* **Recommendation**: We have been working for type checking support for Ruby for years. These projects will help making our type checking solution much more practical.
* **Prerequisites**: Ruby
* **Programming areas include**: Data structure
* **Estimated difficulty level**: Easy/Medium
* **Potential mentors**: @soutaro