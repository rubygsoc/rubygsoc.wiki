The following ideas are for GSoC 2022.

Be sure you have done the following things: 

1. Be sure to include whether the project is a 175 hour (medium sized) or 350 hour (large project). If it can be either please state that - per idea. This is missing from about 25% of the org apps right now. Please use the 175 hour and 350 hour designations instead of full time, half time, large, medium, or any other term.

2. As stated in the [Defining a Project Idea List](https://google.github.io/gsocguides/mentor/defining-a-project-ideas-list) section of the Mentor guide, please provide the following information for each idea:


a) a project title/description 

b) more detailed description of the project (2-5+ sentences) 

c) expected outcomes 

d) skills required/preferred 

e) possible mentors 

f) expected size of project (175 or 350 hour) 

g) an easy, medium or hard difficulty rating of each project.

=====

## Ruby type systems

Ruby 3.0 introduced new type signature language RBS and type checking tools. Please consider to extend the eco-system.

### Let RDoc/YARD read RBS comments

Currently RBS supports importing RDoc of classes and methods. This helps writing RBS files with documents and reading the docs through the RBS files, but it also causes duplications of docs in the repository.

How about the opposite? Developers write documentation in RBS files and RDoc/YARD reads docs from the files. There is only one copy of the docs in the repository, tools reading docs through RBS works, and various output formats supported by RDoc/YARD will be available to RBS toolchain!

- Expected Outcome: A working patch of RDoc or YARD which reads RBS comments
- Skills required: Documentation writing experience using RDoc or YARD and Ruby coding
- Possible mentors: @soutaro
- Expected size of project: Both okay (depends on your progress)
- Level of difficulty: Medium

## Ruby Interpreter (MRI)

### Implement IO URing for Windows

I would like to extend the `io-event` Ruby gem to support non-blocking IO on Windows. I have no idea whether this is possible or how much we can implement, but it looks like this is a thing that exists and in theory works: https://windows-internals.com/i-o-rings-when-one-i-o-operation-is-not-enough/ gives an overview of the new interface in Windows.

I can provide support and experience w.r.t. implementing non-blocking IO across a wide range of platforms, but you will need to have the necessary skills on Windows to build Ruby and the `io-event` gem extensions + use a preview build of Windows to get access to the relevant interfaces for testing.

- Expected Outcome: A working implementation of IO URing in the `io-event` gem for Windows.
- Skills required: Knowledge of Windows internals, C and Ruby are necessary.
- Possible mentors: @ioquatix
- Expected size of project: 240 hours.
- Level of difficulty: Hard.

### Make Rack applications with Ractors

Ruby 3.0 introduced Ractor mechanism to support parallel computing.
However, there is no Ruby servers using Ractors because of some reasons.
Please try to make Rack applications with Ractors by solving issues.

* Issues
  * Ractor compatibility: Some libraries are not Ractor compatible. Last year, a GSoC student had improved this situation by solving standard libraries. However, maybe more efforts are needed for standard and 3rd party libraries.
  * Low performance: Now current Ractor has poor performance because of implementation. We will improve the performance by rewriting systems, but it is great if you find the bottleneck and improve it.
  * You may need to make new web server (http1 or http2) with Ractors.

This topic is not easy, and I welcome you who enjoy such difficulties.

* **Prerequisites**: Ruby/C, Concurrent programming, Web application framework
* **Programming areas include**: Concurrent programming on Ractor
* **Estimated difficulty level**: Hard
* **Expected outcomes**: Reference server application for next Ruby generations
* **Expected size of project (175 or 350 hour)**: Both okay (depends on your progress)
* **Potential mentors**: @ko1 (ko1 at atdot.net)

### Make a new profiler

Profiling is an important technique to improve the software performance.
Ruby has several profilers and it has several issues.

Please design your best profiler compare with existing profilers.
To apply this development topic, please explain the existing profilers and why your profiler can be better.

* **Prerequisites**: Ruby/C/Profiler desgin
* **Programming areas include**: Profiler tools
* **Expected outcomes**: Standard profiling tool for all Ruby users
* **Estimated difficulty level**: Medium/Hard
* **Expected size of project (175 or 350 hour)**: Both okay (depends on your progress)
* **Potential mentors**: @ko1 (ko1 at atdot.net)

## JRuby

...

## TruffleRuby

See [the website](https://www.graalvm.org/ruby/) if you are not familiar with TruffleRuby.

* Optimization: Would you like to optimize some Ruby method or operation further than it has ever been? This is possible with TruffleRuby, where you can easily control what the compiler does. One can also analyze the performance of some existing program and optimize it based on built-in profilers (`--cpusampler`, `--cpusampler=flamegraph`), [compilation graphs](https://chrisseaton.com/truffleruby/basic-truffle-graphs/) and more.
* Compatibility: Would you like to improve the compatibility of TruffleRuby so it matches CRuby even better and it's possible to run more applications on TruffleRuby? For instance by implementing Ruby 3.0 or 3.1 features? See https://github.com/oracle/truffleruby/issues/2453 for concrete changes.
* Interoperability with other languages: would you like to enhance TruffleRuby's ability to interoperate with any other GraalVM language and make it more convenient? `ExecJS` and `mini_racer` backends based on GraalVM already exist. It would be interesting to add PyCall.rb, or to make more demos based on GraalVM Polyglot support.
* Hash representation: Would you like to optimize TruffleRuby's Hash representation, to be more compact in memory and faster, similar to how it was done in CRuby? Currently Hash is a doubly-linked list + a buckets array in TruffleRuby, but we'd want something like https://blog.toit.io/hash-maps-that-dont-hate-you-1a96150b492a.

For any of these:
* Prerequisites: Good knowledge of Ruby is needed, knowledge of Java or a similar language is a plus.
* Programming areas include: Performance and language semantics
* Expected outcomes: Should be clear from each description.
* Estimated difficulty level: Medium/Hard
* Expected size of project: 350 hours (175 hours is too short)
* Potential mentors: Benoit Daloze (@eregon)

Please chat with us on the [GraalVM Slack](https://www.graalvm.org/community/) channel `#truffleruby` if you are interested.

## [For contributors] Propose Your Own?

If nothing on this list interests you, you can always propose your own. Ask a person who is a candidate of the mentor and send an email to Saroj saroj@zoras.me about the project plan and mentor's recommendation.

## [For mentor candidates] Propose your project?

Please ask Saroj saroj@zoras.me about it and add your project in this project. Any Ruby-related projects (interpreter, eco-system, documentation, ...) are welcome.