The following ideas are examples of GSoC 2022.

## Ruby type systems

Ruby 3.0 introduced new type signature language RBS and type checking tools. Please consider to extend the eco-system.

## Ruby Interpreter (MRI)

### Make faster Ruby
...

## JRuby

...

## TruffleRuby

See [the website](https://www.graalvm.org/ruby/) if you are not familiar with TruffleRuby.

* Optimization: Would you like to optimize some Ruby method or operation further than it has ever been? This is possible with TruffleRuby, where you can easily control what the compiler does. One can also analyze the performance of some existing program and optimize it based on built-in profilers (`--cpusampler`, `--cpusampler=flamegraph`), [compilation graphs](https://chrisseaton.com/truffleruby/basic-truffle-graphs/) and more.
* Compatibility: Would you like to improve the compatibility of TruffleRuby so it matches CRuby even better and it's possible to run more applications on TruffleRuby? For instance by implementing Ruby 3.0 or 3.1 features?
* Interoperability with other languages: would you like to enhance TruffleRuby's ability to interoperate with any other GraalVM language and make it more convenient?
* Hash representation: Would you like to optimize TruffleRuby's Hash representation, to be more compact in memory and faster, similar to how it was done in CRuby?

Please chat with us on the [GraalVM Slack](https://www.graalvm.org/community/) channel `#truffleruby` if you are interested.
Good knowledge of Ruby is needed, knowledge of Java or a similar language is a plus.

## [For students] Propose Your Own?

If nothing on this list interests you, you can always propose your own. Ask a person who is a candidate of the mentor and send an email to Saroj saroj@zoras.me about the project plan and mentor's recommendation.

## [For mentor candidates] Propose your project?

Please ask Saroj saroj@zoras.me about it and add your project in this project. Any Ruby-related projects (interpreter, eco-system, documentation, ...) are welcome.