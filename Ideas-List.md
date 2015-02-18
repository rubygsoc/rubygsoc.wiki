Below is a list of ideas for improving Ruby during Google Summer of Code 2015:

## MRI

#### New C Extension API

Prototype a C extension API which isn't tied to MRI internals and works better on Ruby VMs that utilize copying garbage collectors. Possible directions could include creating a minimal, "blessed" subset of the existing C extension API, or design a completely new C extension API from scratch which reflects Ruby's modern-day needs. The goal would be to produce a proof-of-concept implementation that works with at least MRI.

## JRuby

JRuby has been a toplevel GSoC mentoring organization in years past, but in 2014 their application was rejected. JRuby is again applying to be a toplevel GSoC organization in 2015, but in the event they're rejected again, they could still participate in GSoC under the toplevel Ruby organization if it's accepted instead.

* [JRuby GSoC 2015 Ideas List](https://github.com/jruby/jruby/wiki/Google-Summer-of-Code-2015)

## RubyGems

#### Support The Update Framework with RubyGems

A partial implementation of [The Update Framework](http://theupdateframework.com/) for RubyGems exists for both [RubyGems](https://github.com/square/rubygems/tree/tuf) and [RubyGems.org/Gemcutter](https://github.com/square/rubygems.org/tree/tuf). The goal of this project is to finish up the implementation and get it into a state where it could be deployed for the entire RubyGems ecosystem.

## Bundler

#### Add support for The Update Framework to Bundler and the new index format

Building on the [above TUF project for Rubygems and Rubygems.org](#RubyGems), add support to Bundler for TUF. This would include both testing integration (since Bundler uses Rubygems to download gems) and adding TUF metadata to the [new plaintext index format](https://gist.github.com/indirect/6305503) that has been implemented and is currently being integrated into Bundler, bundler.rubygems.org, and will soon be integrated into Rubygems and Rubygems.org.

#### Add platform support to Bundler

Bundler tries to support multiple platforms (Java, Windows, Unix) and multiple interpreters (MRI, JRuby, Rubinius), with decidedly mixed results. At present, it is usually impossible to install a bundle that has been locked on a different platform. Adding proper platform support would mean separate lock files for each platform (when needed), and the ability to lock for a given list of platforms, instead of only the platform that Bundler is currently running on.

#### Bundle and gem analytics

Rubygems.org recently removed their download count analytics because they were too big of a maintenance burden for volunteers. A recent release of Bundler includes analytics information in requests to the server, but the server doesn't do anything with it. By capturing that information, it would be possible to build a public dashboard of the Ruby ecosystem, including Ruby version usage, Ruby platform and interpreter popularity, Gemfile sizes, and the popularity of individual gems. The Bundler team has already partnered with Heroku and Librato for the infrastructure needed for this project, it just needs to be implemented.

## OpenSSL

#### Extract OpenSSL into a Gem

This work would involve extracting OpenSSL from the MRI standard library and packaging it into a Gem. Optionally it could involve integrating the jruby-openssl gem and placing both under a single shared test suite. Some of this work has been done already in the [Ruby OpenSSL project](https://github.com/ruby/openssl) but a great deal remains to be done to ensure this is a real-world replacement for OpenSSL as it exists in the standard library today.

## Krypt

#### Abstract TLS API

Create an API for TLS clients and servers which abstractly supports multiple backend providers and isn't tied specifically to OpenSSL. At a minimum the project should provide a TLS implementation which works with Krypt's OpenSSL FFI backend. Ideally it should support one additional backend TLS provider to prove out whether the abstract API is leaky or solid.

## Sidekiq

[Sidekiq](http://sidekiq.org) is a full-featured background job framework for Ruby.

### Historical Job Metrics

Sidekiq provides basic runtime metrics around jobs but you can do better!  Create a data model in Redis and a Web UI visualizing job execution and performance over time.

## Adhearsion

See the Adhearsion GSoC page: http://adhearsion.com/gsoc

## Celluloid

#### Celluloid "Turbo Mode" for JRuby

[Celluloid](http://celluloid.io) is an actor-based concurrent object framework (somewhat similar to Akka) written in pure Ruby. It presently uses Ruby Mutexes and ConditionVariables for synchronization. However, the JVM has many, many other options which could provide better performance.

Celluloid provides an [ActorSystem](https://github.com/celluloid/celluloid/blob/master/lib/celluloid/actor_system.rb) abstraction for supporting multiple different platform-specific backends, and we'd love to have one specific to JRuby.

The goal of this project would be to implement a Celluloid `ActorSystem` which is a better fit with JRuby. Some options to consider:

* ***[LMAX Disruptor](http://lmax-exchange.github.io/disruptor/)***: Disruptor is a library which supports a number of different patterns for multithreaded execution. [Some work has already been done to implement Celluloid Mailboxes in terms of Disruptor](https://github.com/celluloid/celluloid/issues/342)
* ***[ArrayBlockingQueue](http://docs.oracle.com/javase/6/docs/api/java/util/concurrent/ArrayBlockingQueue.html)***: These are fast, fixed-sized data structures built atop arrays.
* ***[LinkedTransferQueue](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/LinkedTransferQueue.html)***: Introduced in Java 7, LinkedTransferQueues are one of the most adaptable concurrency primitives available on the JVM today.
* ***[Fork/Join](http://docs.oracle.com/javase/tutorial/essential/concurrency/forkjoin.html)***: a framework introduced in Java 7 for abstracting multicore execution on the JVM