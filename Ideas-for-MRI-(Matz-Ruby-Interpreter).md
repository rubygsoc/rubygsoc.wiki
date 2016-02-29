MRI is the most commonly used Ruby interpreter and is also often referred to as "CRuby". As the de-facto Ruby implementation, MRI sets the standard for what "Ruby" as a language actually is. Changes to MRI effectively represent changes to the Ruby language itself.

#### Long Running Ruby and Rails Benchmarks

We would like to have a long running Ruby and Rails set of benchmarks. For a very long time Python has had the [PyPy Speed Center](http://speed.pypy.org/) and recently golang has added its own [Go Performance Dashboard](http://goperfd.appspot.com/perf).

Writing fast software requires data. We need to know right away when our framework or platform is getting slower or faster. This information can be fed directly to the team informing them of big wins and losses. Often small changes can lead to unexpected gains or losses.

Finding out about regressions months in to the development cycle can often incur a massive cost,
fixing bugs early on is cheap. Usually the longer we wait the more expensive it is to fix. We have
already launched [RubyBench.org](http://rubybench.org) but need more work to polish and refine it. 

Read [Sam Saffron's blog post](http://samsaffron.com/archive/2013/12/11/call-to-action-long-running-ruby-benchmark) and the [RubyBench community
site](http://community.rubybench.org/t/rails-accepted-into-google-summer-of-code/44) for more details.

**Mentors:** [Sam Saffron](https://github.com/SamSaffron), [Richard Schneeman](https://github.com/schneems)

**Skills:** Ruby, Docker, RoR, Linux

## Automatic-selection mechanism for data structures

MRI uses traditional data structures. However, we don't need to keep using them, if compatibility is not broken (Ruby and C level).

Step zero is to consider data structure and computation complexity for each operations.

Step one is to implement using different data structure and measure it. There is no data structure to fit everything, so that we can observe advantages and disadvantages.

Step two is to introduce auto-selection mechanism for programs. We can change data structure dynamically.

#### Introduce Rope into String data

Rope is well-known algorithm to represent String like data structure. There are advantages and disadvantages.

```ruby
s = '....'
s << x
s << y # Rope is nice
```

#### Array as List/Tree and so on

Ruby doesn't provide List data because Array class has several methods to use as List. However, we can implement Array class with List data structure.

```ruby
a = [...]
b = [...]
c = a + b # making [a, b] is lightweight (without copying everything)
```

#### Hash data structure

Ruby use st (old-well maintained Hash data structure implementation).
However, many of data structure are known.

This topic is nice for CS students who know algorithms well.

- Prerequisites: Experience with hashing algorithms / structures
- Programming areas include: C
- Estimated difficulty level: Difficult
- Potential mentors: @andremedeiros, @ko1

## File location data base support

Loading libraries is overhead for invoking ruby interpreter. There are
some bottoleneck. (a) finding file (b) read and parsing file (c)
compiling file (includes optimization).

This project aims to improve performance of (a) by making file location DB.

Pre-compilation for (b) and (c) is nice idea, but they are difficult because we need to know iseq data structure deeply and I believe that we need to modify it for this purpose.

## Improve coverage tool

Improve coverage tool. Not sure 2 month is enough or not.

Making continuous coverage site is nice. mame-san did for ruby 1.9.

## Add Queue features

Queue is a key feature to communicate between threads.

However, there are more space to improve.

- wait for multiple Queues
- Zero sized Queue
- Observe other endpoint
- Timeout support

Maybe implementation is not so difficult. However, considering API is difficult. At first, they need to survey other languages.

## Fine-grained locking (a.k.a. removing the MRI global lock)

Develop a new locking model for MRI that splits the "GVL" (Global VM Lock, AKA Global Interpreter Lock or GIL) into finer-grained locks for different subsystems of the VM.

This is a challenging task which first involves mapping out which subsystems of MRI need separate locks and also potentially formalizing the Ruby Memory Model at a more abstract level. If successful, such a project would allow more than one MRI thread to run in parallel at a given time.

* **Prerequisites**: Experience with multi-threaded programming, understanding of concurrent memory usage patterns
* **Programming areas include**: C, concurrency, multi-threaded programming. Ruby knowledge helpful
* **Estimated difficulty level**: Difficult
* **Potential mentors**: ???

## JIT Compiler

*NOTE: This project is unlikely to be accepted due to many concerns about its feasibility, extreme difficulty, and overlap with other projects underway in ruby-core. Please get in touch with the Ruby GSoC Google Group if you think you have interesting proposals for this, but understand they're likely to be rejected, especially if there isn't a skilled mentor available.*

MRI executes Ruby via an interpreted stack-machine bytecode language known as YARV (Yet Another Ruby VM) bytecode. The execution of this bytecode could be improved by a mixed-mode execution strategy which looks for frequently executed code and JITs the corresponding YARV bytecode to architecture-dependent machine language.

* **Prerequisites**: C, familiarity with stack machines and compilers. Ruby knowledge helpful
* **Programming areas include**: Compiler design
* **Estimated difficulty level**: Difficult
* **Potential mentors**: @amitdotagarwal

## Type System

Prototype a type system for Ruby. At RubyConf 2014 Matz said he was interested in exploring potential type systems for Ruby. Matz proposed [soft typing](https://scholarship.rice.edu/handle/1911/16439), but said he was open to other type system ideas.

This project is to prototype a Ruby type system. It could potentially use soft typing, or explore other ideas like the gradual typing/optional typing systems seen in languages like [Clojure core.typed](https://github.com/clojure/core.typed), [Typed Racket](http://docs.racket-lang.org/ts-guide/), [TypeScript](http://www.typescriptlang.org/), [Flow](http://flowtype.org/), [Hack](http://hacklang.org/), and [Crystal](http://crystal-lang.org/).

* **Prerequisites**: Intimate familiarity with type systems, preferably some knowledge of a dynamic language which has retrofitted types in some way
* **Programming areas include**: Type theory, compiler design
* **Estimated difficulty level**: Difficult
* **Potential mentors**: ???

## New C Extension API

Prototype a C extension API which isn't tied to MRI internals and works better on Ruby VMs that utilize copying garbage collectors. Possible directions could include creating a minimal, "blessed" subset of the existing C extension API, or design a completely new C extension API from scratch which reflects Ruby's modern-day needs. The goal would be to produce a proof-of-concept implementation that works with at least MRI.

Note that this would help much more than MRI, since a good C API could more easily be supported by alternative Ruby implementations.

## Cross-thread Fiber support

MRI supports coroutines through "Fibers", a lightweight cooperative concurrency context. However, Fibers are presently bound to a single thread, and cannot be resumed in a different thread from the one they were created in. This prevents scheduling runnable Fibers in a thread pool ala similar primitives like goroutines.

This project involves mapping out the semantic implications of resuming Fibers in a different thread from the one they're created in, paying attention to all of the potential problems e.g. holding a mutex while suspended, then making the corresponding changes to MRI. The resulting project should allow Fibers to be resumed between different Ruby threads in a way that is safe and won't corrupt memory.

* **Prerequisites**: C, concurrency
* **Programming areas include**: C, concurrency, multi-threaded programming. Ruby knowledge helpful
* **Estimated difficulty level**: Difficult
* **Potential mentors**: @bascule