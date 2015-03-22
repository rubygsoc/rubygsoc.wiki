Below is a list of ideas for improving Ruby during Google Summer of Code 2015:

## MRI (Matz Ruby Interpreter)

MRI is the most commonly used Ruby interpreter and is also often referred to as "CRuby". As the de-facto Ruby implementation, MRI sets the standard for what "Ruby" as a language actually is. Changes to MRI effectively represent changes to the Ruby language itself.

#### Fine-grained locking (a.k.a. removing the MRI global lock)

Develop a new locking model for MRI that splits the "GVL" (Global VM Lock, AKA Global Interpreter Lock or GIL) into finer-grained locks for different subsystems of the VM.

This is a challenging task which first involves mapping out which subsystems of MRI need separate locks and also potentially formalizing the Ruby Memory Model at a more abstract level. If successful, such a project would allow more than one MRI thread to run in parallel at a given time.

* **Prerequisites**: Experience with multi-threaded programming, understanding of concurrent memory usage patterns
* **Programming areas include**: C, concurrency, multi-threaded programming. Ruby knowledge helpful
* **Estimated difficulty level**: Difficult
* **Potential mentors**: ???

#### JIT Compiler

*NOTE: This project is unlikely to be accepted due to many concerns about its feasibility, extreme difficulty, and overlap with other projects underway in ruby-core. Please get in touch with the Ruby GSoC Google Group if you think you have interesting proposals for this, but understand they're likely to be rejected, especially if there isn't a skilled mentor available.*

MRI executes Ruby via an interpreted stack-machine bytecode language known as YARV (Yet Another Ruby VM) bytecode. The execution of this bytecode could be improved by a mixed-mode execution strategy which looks for frequently executed code and JITs the corresponding YARV bytecode to architecture-dependent machine language.

* **Prerequisites**: C, familiarity with stack machines and compilers. Ruby knowledge helpful
* **Programming areas include**: Compiler design
* **Estimated difficulty level**: Difficult
* **Potential mentors**: @amitdotagarwal

#### Type System

Prototype a type system for Ruby. At RubyConf 2014 Matz said he was interested in exploring potential type systems for Ruby. Matz proposed [soft typing](https://scholarship.rice.edu/handle/1911/16439), but said he was open to other type system ideas.

This project is to prototype a Ruby type system. It could potentially use soft typing, or explore other ideas like the gradual typing/optional typing systems seen in languages like [Clojure core.typed](https://github.com/clojure/core.typed), [Typed Racket](http://docs.racket-lang.org/ts-guide/), [TypeScript](http://www.typescriptlang.org/), [Flow](http://flowtype.org/), [Hack](http://hacklang.org/), and [Crystal](http://crystal-lang.org/).

* **Prerequisites**: Intimate familiarity with type systems, preferably some knowledge of a dynamic language which has retrofitted types in some way
* **Programming areas include**: Type theory, compiler design
* **Estimated difficulty level**: Difficult
* **Potential mentors**: ???

#### New C Extension API

Prototype a C extension API which isn't tied to MRI internals and works better on Ruby VMs that utilize copying garbage collectors. Possible directions could include creating a minimal, "blessed" subset of the existing C extension API, or design a completely new C extension API from scratch which reflects Ruby's modern-day needs. The goal would be to produce a proof-of-concept implementation that works with at least MRI.

Note that this would help much more than MRI, since a good C API could more easily be supported by alternative Ruby implementations.

#### Cross-thread Fiber support

MRI supports coroutines through "Fibers", a lightweight cooperative concurrency context. However, Fibers are presently bound to a single thread, and cannot be resumed in a different thread from the one they were created in. This prevents scheduling runnable Fibers in a thread pool ala similar primitives like goroutines.

This project involves mapping out the semantic implications of resuming Fibers in a different thread from the one they're created in, paying attention to all of the potential problems e.g. holding a mutex while suspended, then making the corresponding changes to MRI. The resulting project should allow Fibers to be resumed between different Ruby threads in a way that is safe and won't corrupt memory.

* **Prerequisites**: C, concurrency
* **Programming areas include**: C, concurrency, multi-threaded programming. Ruby knowledge helpful
* **Estimated difficulty level**: Difficult
* **Potential mentors**: @bascule

## JRuby

JRuby has been a toplevel GSoC mentoring organization in years past, but in 2014 their application was rejected. JRuby is again applying to be a toplevel GSoC organization in 2015, but in the event they're rejected again, they could still participate in GSoC under the toplevel Ruby organization if it's accepted instead.

* [JRuby GSoC 2015 Ideas List](https://github.com/jruby/jruby/wiki/Google-Summer-of-Code-2015)

## RubyGems

#### Support The Update Framework with RubyGems

A partial implementation of [The Update Framework](http://theupdateframework.com/) for RubyGems exists for both [RubyGems](https://github.com/square/rubygems/tree/tuf) and [RubyGems.org/Gemcutter](https://github.com/square/rubygems.org/tree/tuf). The goal of this project is to finish up the implementation and get it into a state where it could be deployed for the entire RubyGems ecosystem.

## Bundler

Bundler is used by almost every Ruby developer, and manages the gem dependencies of almost every Ruby project. With that many users, there are many outstanding problems whose solution would help hundreds or thousands of developers on a daily basis. Many of these problems have planned solutions, but need dedicated time for implementation and handling all the inevitable edge cases. Other problems are well-known as problems, but do not have obvious solutions yet. Each project idea discusses any existing plans or partial work on that project so far.

Bundler has a core team of approximately 6 people at any given time, although it's typical that only 2-3 of those people are actively contributing at any given time. We also maintain an active group chat, shared with the Rubygems and Rubygems.org teams, allowing us to discuss and plan as needed. Every contributor is invited to join the group chat, and it can be an extremely useful resource when newer contributors have questions or need clarification. [André Arko](https://github.com/indirect), the Bundler team lead, is available for direct mentoring on any of these projects, with supplemental assistance from other members of the core team.

With that out of the way, let's dig in to the available project ideas:

#### Plugin system

Historically, Bundler has only allowed new features to be implemented as part of the core Bundler project. After a few weeks of planning work, we're ready to start work on command plugins (like `bundle grep`), on source plugins (like `gem "rack", svn: "http://some-url.com"`), and on lifecycle hooks (pre-install, post-install, and others).

* **Prerequisites**: Familiarity with Ruby and Bundler
* **Programming areas include**: Ruby (competence or willingness to learn)
* **Estimated difficulty level**: medium to hard
* **Potential mentors**: @indirect, @andremedeiros

#### Breaking changes for the 2.0 release

Bundler launched version 1.0 with an extremely strong promise of backwards-compatibility. Every version of Rubygems, every version of Ruby, and every Gemfile that worked with Bundler 1.0 still works with Bundler 1.8 today. Alongside that iron-clad commitment to backwards compatibility has been a strong commitment to forwards compatibility. Every single `Gemfile.lock` created by Bundler 1.8 is backwards compatible with every version of Bundler back to 1.0. All new features from 1.0 to 1.8 have been incremental additions, with no removals or deprecations.

As you can probably imagine, after a few years of this, there are several features we would dearly love to implement that do break backwards or forwards compatibility in some way. Those features are all slated for the Bundler 2.0 release, which will set the stage for the next few years of compatible and stable releases. Working on this project idea would mean some work implementing already-planned changes, some work planning and executing on new changes, and some work testing, interacting with the community, and making changes based on feedback given for preview releases.

* **Prerequisites**: Familiarity with Ruby and Bundler
* **Programming areas include**: Ruby (competence or willingness to learn)
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @indirect, @andremedeiros

#### Maintain Bundler: a very popular and widely-used open source project

Once an open source project has taken off and become popular and widely used, writing code and implementing new features has to take a back seat to accepting bug reports, assisting users, and ensuring that contributed changes work together without causing problems for a different set of users. This project idea basically consists of the chance to participate in the ongoing work of maintaining and administrating an extremely popular open source project. It will include triaging bug reports, updating documentation, managing fixes and features across multiple release branches, releasing new versions, and communicating with the public. This project is most suitable for students interested in continuing to work in open source, either as a hobby or a job, as they continue in their career as a software developer.

* **Prerequisites**: none
* **Programming areas include**: Ruby, but no prior experience required
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @indirect, @TimMoore

#### Work on the new index format

As outlined in [a conference talk](https://vimeo.com/88941448) and two [blog](http://andre.arko.net/2013/12/09/extreme-makeover-rubygems-edition/) [posts](http://andre.arko.net/2014/03/28/the-new-rubygems-index-format/), there's a new index format planned for sharing gem metadata from rubygems.org to Rubygems and Bundler during gem installation. It fixes many existing problems, and paves the way for future features by adding arbitrarily extensible metadata to the index.

Working on this project would mean joining other Bundler team developers on a project that includes changes to Bundler, the Bundler API webapp (hosted on Heroku, written in Sinatra), the Rubygems client, and the Rubygems.org webapp (hosted on AWS, written in Rails). It would also mean improving the lives of everyone who uses Ruby for years to come, so that's pretty cool, too.

* **Prerequisites**: Familiarity with Ruby, Bundler, and Rubygems
* **Programming areas include**: Ruby (competence or willingness to learn)
* **Estimated difficulty level**: medium to hard
* **Potential mentors**: @indirect, @amitdotagarwal, @andremedeiros

#### Add support for The Update Framework to Bundler and the new index format

Building on the [above TUF project for Rubygems and Rubygems.org](#RubyGems), add support to Bundler for TUF. This would include both testing integration (since Bundler uses Rubygems to download gems) and adding TUF metadata to the [new plaintext index format](https://gist.github.com/indirect/6305503) that has been implemented and is currently being integrated into Bundler, bundler.rubygems.org, and will soon be integrated into Rubygems and Rubygems.org.

* **Prerequisites**: Familiarity with Rubygems
* **Programming skills needed**: Competence in Ruby
* **Estimated difficulty level**: hard
* **Potential mentors**: @indirect, @bascule, @JustinCappos, @vladimir-v-diaz, @andremedeiros

#### Bundler and gem metrics, statistics, and analytics

Rubygems.org recently removed their download count analytics because they were too big of a maintenance burden for volunteers. A recent release of Bundler includes some metric information when it makes requests to the server, but the server doesn't do anything with it. By capturing that information, it would be possible to build a public dashboard of the Ruby ecosystem, including Ruby version usage, Ruby platform and interpreter popularity, Gemfile sizes, and the popularity of individual gems.

In addition, Bundler itself is currently uninstrumented. We are very interested in adding (optional, opt-in) metrics directly to Bundler, allowing the Bundler team to see how Bundler is used "in the wild". That information is invaluable when making decisions about future deprecations and feature additions. The infrastructure needed for this project has already been donated by Heroku and Librato, so we need someone who can work to develop, refine, and iterate on the metrics and analytics provided by Bundler.

* **Prerequisites**: Familiarity with Ruby, possibly metrics or instrumentation systems
* **Programming areas include**: Ruby, Sinatra, web development
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @indirect, @andremedeiros

#### Add platform support to Bundler

Bundler tries to support multiple platforms (Java, Windows, Unix) and multiple interpreters (MRI, JRuby, Rubinius), with decidedly mixed results. At present, it is usually impossible to install a bundle that has been locked on a different platform. Adding proper platform support would mean separate lock files for each platform (when needed), and the ability to lock for a given list of platforms, instead of only the platform that Bundler is currently running on.

* **Prerequisites**: Familiarity with Ruby, Bundler, Rubygems, Linux?, Windows?, Java?
* **Programming areas include**: Ruby, cross-platform compilation
* **Estimated difficulty level**: hard to ???
* **Potential mentors**: @indirect

## OpenSSL

#### Extract OpenSSL into a Gem

This work would involve extracting OpenSSL from the MRI standard library and packaging it into a Gem. Optionally it could involve integrating the jruby-openssl gem and placing both under a single shared test suite. Some of this work has been done already in the [Ruby OpenSSL project](https://github.com/ruby/openssl) but a great deal remains to be done to ensure this is a real-world replacement for OpenSSL as it exists in the standard library today.

#### Merge openssl gem and jruby-openssl gem

These two gems implement the same gem with the same functionality, but are separate gems that do not share a test suite. Because of this, there is often inconsistent behavior between the two gems.

If merged, they could share a test suite across both platforms, and also ensure that `gem 'openssl'` works everywhere on all Rubies.

## Krypt

#### Abstract TLS API

Create an API for TLS clients and servers which abstractly supports multiple backend providers and isn't tied specifically to OpenSSL. At a minimum the project should provide a TLS implementation which works with Krypt's OpenSSL FFI backend. Ideally it should support one additional backend TLS provider to prove out whether the abstract API is leaky or solid.

## Sidekiq

[Sidekiq](http://sidekiq.org) is a full-featured background job framework for Ruby.

### Historical Job Metrics

Sidekiq provides basic runtime metrics around jobs but you can do better!  Create a data model in Redis and a Web UI visualizing job execution and performance over time.

### Job Profiling

I want to profile jobs running in production.

* Can we profile a single job executing on a specific thread while other jobs execute normally on other threads?
* Can we get thread-specific CPU info?
* Can we get thread-specific memory allocation info?
* Would statistical profiling (where we profile X% of all executed jobs) be useful?  How would we aggregate and present that data to the developer in a useful form?

Ruby's not known for having simple, easy to use profiling tools, anything we can do to improve this situation will help.

## Adhearsion

Adhearsion is a full-featured framework for the development of applications which interact with or control voice communications. 

See the Adhearsion GSoC page: http://adhearsion.com/gsoc

## nio4r

nio4r is a portable evented I/O library with separate backends for both CRubies (MRI, rbx, based on libev) and JRuby (based on Java NIO).

#### Filesystem monitoring support

Both libev and Java NIO2 have APIs for evented filesystem monitoring. However, nio4r does not presently expose these APIs into Ruby.

This project would involve creating an abstract filesystem monitoring API that interacts with `NIO::Selectors` in a generic way and exposes the some API on both CRuby and JRuby. This would allow filesystem monitoring within the same event loop as other nio4r events.

* **Prerequisites**: Familiarity with C and Java
* **Programming areas include**: Ruby, evented I/O
* **Estimated difficulty level**: medium
* **Potential mentors**: @bascule

## Celluloid

#### Leader Election/Services for DCell

The zk gem implements a (semi-)robust leader election protocol that works on top of Zookeeper. This can be leveraged to allow you to run the same DCell service on multiple nodes and have those services elect a leader that can be used for any behavior that requires coordination

#### Gossip/Paxos for DCell

We tried this before, but it didn't work out. I would love for someone to pick it up again! This would be an in-process replacement for Zookeeper in the above context like we had before, that could be used as an alternative in environments where Zookeeper is seen as an onerous dependency

#### Typesafe Console Clone

A dashboard of your entire Celluloid system, ala http://typesafe.com/products/console

#### Circuit Breaker implementation

An implementation of the [circuit breaker pattern](http://en.wikipedia.org/wiki/Circuit_breaker_design_pattern) for Celluloid and DCell, inspired by Netflix's [Hystrix](https://github.com/Netflix/Hystrix) library. This could potentially integrate with a Typesafe-style console.

#### Lattice sprint ([@digitalextremist](https://github.com/digitalextremist))

Design and spike out [Lattice](https://github.com/celluloid/lattice), a Celluloid-based web framework, and example apps. Ideas should be taken from other actor-based web frameworks, including the Nitrogen framework on Erlang, and the Play/Spray frameworks on Scala. This could form the basis of, or be extracted from, the Celluloid console implementation.

#### Actor Supervision ([@halorgium](https://github.com/halorgium))

Take the combined ideas of Erlang and Akka towards a supervision model for Celluloid. 
Several large issues have been raised with the flexibility of supervision and pooling. 
The goal would be to have a solid solution for system and user level actors within Celluloid. 

#### Executing actors in a thread pool ([Ben Langfeld](http://langfeld.me))

One thread per actor often results in a *lot* of threads. If your actors aren't very busy, you've got a *lot* of threads not doing anything. If those actors were to be assigned to a dynamically sized thread pool, they could perhaps be more efficient about their thread usage if they're not so busy. This would hopefully reduce the amount of time the kernel spends juggling those threads across cores.

#### Reel enhancements ([@digitalextremist](https://github.com/digitalextremist))

Examples of enhancement features needed:
* Add a session handler to Reel, with a concurrent hash of hashes.
* Add multipart-form parsing to the server-side in both http.rb and Reel which would depend on it, for handling file-uploads and other multipart form data.

#### Deadlock detection

In systems with complex interaction between Actors, it is possible for deadlocks to occur. This is particularly true when using the `exclusive` feature to force in-order processing of messages. Finding and debugging these deadlocks is very difficult. Creating a "deadlock detector" thread or providing more robust logging would be very useful for solving these issues when they arise.

#### Asynchronous integration testkit

Current state of the art is to send messages, loop to check and timeout or sleep and then check stuff. Would be great to provide asynchronous expectations kit, ala `expectMsg` in Akka:
http://doc.akka.io/docs/akka/2.1.0/scala/testing.html

#### Celluloid "Turbo Mode" for JRuby

[Celluloid](http://celluloid.io) is an actor-based concurrent object framework (somewhat similar to Akka) written in pure Ruby. It presently uses Ruby Mutexes and ConditionVariables for synchronization. However, the JVM has many, many other options which could provide better performance.

Celluloid provides an [ActorSystem](https://github.com/celluloid/celluloid/blob/master/lib/celluloid/actor_system.rb) abstraction for supporting multiple different platform-specific backends, and we'd love to have one specific to JRuby.

The goal of this project would be to implement a Celluloid `ActorSystem` which is a better fit with JRuby. Some options to consider:

* ***[concurrent-ruby](https://github.com/ruby-concurrency/concurrent-ruby)***: a cross-Ruby VM library containing many high-performance concurrency primitives. Leveraging this existing work would mean Celluloid would not need a JRuby-specific backend, but rather could use faster concurrency primitives on JRuby when available, and fall back to slower (single-threaded) ones on MRI.
* ***[LMAX Disruptor](http://lmax-exchange.github.io/disruptor/)***: Disruptor is a library which supports a number of different patterns for multithreaded execution. [Some work has already been done to implement Celluloid Mailboxes in terms of Disruptor](https://github.com/celluloid/celluloid/issues/342)
* ***[ArrayBlockingQueue](http://docs.oracle.com/javase/6/docs/api/java/util/concurrent/ArrayBlockingQueue.html)***: These are fast, fixed-sized data structures built atop arrays.
* ***[LinkedTransferQueue](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/LinkedTransferQueue.html)***: Introduced in Java 7, LinkedTransferQueues are one of the most adaptable concurrency primitives available on the JVM today.
* ***[Fork/Join](http://docs.oracle.com/javase/tutorial/essential/concurrency/forkjoin.html)***: a framework introduced in Java 7 for abstracting multicore execution on the JVM

## Long Running Ruby and Rails Benchmarks

We would like to have a long running Ruby and Rails set of benchmarks. For a very long time Python has had the [PyPy Speed Center](http://speed.pypy.org/) and recently golang has added its own [Go Performance Dashboard](http://goperfd.appspot.com/perf).

Writing fast software requires data. We need to know right away when our framework or platform is getting slower or faster. This information can be fed directly to the team informing them of big wins and losses. Often small changes can lead to unexpected gains or losses.

Finding out about regressions months in to the development cycle can often incur a massive cost,
fixing bugs early on is cheap. Usually the longer we wait the more expensive it is to fix. We have
already launched [RubyBench.org](http://rubybench.org) but need more time to polish and refine it. 

Read [Sam Saffron's blog post](http://samsaffron.com/archive/2013/12/11/call-to-action-long-running-ruby-benchmark) and the [RubyBench community
site](http://community.rubybench.org/t/rails-accepted-into-google-summer-of-code/44) for more details.

**Mentors:** [Sam Saffron](https://github.com/SamSaffron), [Richard Schneeman](https://github.com/schneems)

**Skills:** Ruby, Docker, RoR, Linux

## Cap'n Proto

Cap'n Proto is a zero-overhead serialization format and fancy RPC protocol with promise pipelining and neat capability-based security features.

There's a nascent Ruby binding to Cap'n Proto implemented as an MRI C extension:

https://github.com/cstrahan/capnp-ruby

Interested students could either pick up this work, or start from scratch building their own Cap'n Proto binding.

* **Prerequisites**: Knowledge of any languages like C/C++, Ruby, and/or Java
* **Programming areas include**: Creating language bindings for next-generation serialization and network protocols
* **Estimated difficulty level**: medium
* **Potential mentors**: @bascule