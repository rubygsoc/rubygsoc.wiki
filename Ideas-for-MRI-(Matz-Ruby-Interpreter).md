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

## Cross-thread Fiber support

MRI supports coroutines through "Fibers", a lightweight cooperative concurrency context. However, Fibers are presently bound to a single thread, and cannot be resumed in a different thread from the one they were created in. This prevents scheduling runnable Fibers in a thread pool ala similar primitives like goroutines.

This project involves mapping out the semantic implications of resuming Fibers in a different thread from the one they're created in, paying attention to all of the potential problems e.g. holding a mutex while suspended, then making the corresponding changes to MRI. The resulting project should allow Fibers to be resumed between different Ruby threads in a way that is safe and won't corrupt memory.

* **Prerequisites**: C, concurrency
* **Programming areas include**: C, concurrency, multi-threaded programming. Ruby knowledge helpful
* **Estimated difficulty level**: Difficult
* **Potential mentors**: @bascule