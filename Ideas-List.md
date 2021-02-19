The following ideas are examples of GSoC 2021.

## Ruby type systems

Ruby 3.0 introduce new type signature language RBS and type checking tools.
Please consider to extend the eco-system.

### Improve RBS toolchain

There are many chances to improve [RBS](https://github.com/ruby/rbs) toolchain. The followings are examples of the projects:

* RBS generation from JSON schema.
* API document generation from RBS files.

You can propose any idea to improve the RBS toolchain. (You will find a missing piece easily if you try to use the tools. 💨)

* **Recommendation**: RBS is included in Ruby 3, which is released last December. These projects will help Ruby developers by making our type checking solution much more practical.
* **Prerequisites**: Ruby
* **Programming areas include**: Data structure
* **Estimated difficulty level**: Easy/Medium
* **Potential mentors**: @soutaro

### Language Server for RBS

[Language Server Protocol](https://microsoft.github.io/language-server-protocol/) is one of the most widely adopted solutions to implement IDE/editor integrations with programming languages. A language server for RBS editing will be really helpful for reading/writing RBS files using IDEs.

The features we want to support are:

* Completion for type names.
* Navigations (_jump to definition_) through RBS files.
* _Find usages_ of types in RBS files.

[Steep](https://github.com/soutaro/steep) provides some of the features above, and you can refer to the implementation to start working on this project.

* **Recommendation**: RBS is included in Ruby 3, which is released last December. The IDE integration will help Ruby developers reading/writing RBS files and make a big impact on Ruby programming experience.
* **Prerequisites**: Ruby
* **Programming areas include**: LSP/Unix
* **Estimated difficulty level**: Medium/Hard
* **Potential mentors**: @soutaro

### Writing RBS of libraries

[RBS](https://github.com/ruby/rbs) repository contains RBS files for core libraries and standard libraries. [gem_rbs_collection](https://github.com/ruby/gem_rbs_collection) repository contains RBS files for gems.

Core/standard library coverage is not too bad, but it still has a room to improve. gem_rbs_collection only covers ~20 gems, and we want more gems to be covered by the repository.

This is an idea to write more RBS files for the libraries. Choose some libraries and write RBS files (and tests) for them.

* Recommendation: The library type definition coverage is essential for the success of RBS. The RBS files you write will be used by Ruby developers and help them using RBS based tools.
* Prerequisites: Ruby, RBS
* Estimated difficulty level: Easy/Medium
* Potential mentors: @soutaro

### Improve TypeProf

TypeProf is a type analyzer which is bundled in Ruby 3.0. It is a kind of type inference tool; it reads a non-type-annotated Ruby program and generates a type signature of the program. See the following materials for TypeProf:

* [Type Profiler: Ambitious Type Inference for Ruby 3](https://www.slideshare.net/mametter/type-profiler-ambitious-type-inference-for-ruby-3-238384550): A slide deck to introduce TypeProf (formerly known as Type Profiler)
* [A documentation of TypeProf](https://github.com/ruby/typeprof/blob/master/doc/doc.md)
* [TypeProf milestones and TODOs](https://github.com/ruby/typeprof/blob/master/doc/todo.md): Big milestones and random ideas to improve TypeProf

As TypeProf is still preliminary, there is room for improvement. Please try TypeProf first, and propose any idea to enhance it.

* Prerequisites: Ruby
* Estimated difficulty level: Medium/Hard
* Potential mentors: @mame

## Ruby interpreter (MRI)

### Make faster Ruby

There are many ways to improve the performance of Ruby (MRI).

* Improve/redesign virtual machine
* Improve/redesign just in time compiler
* Improve/redesign garbage collector
* Improve/redesign I/O system
* ...

If you want to try this project, please explain your plan and discuss in advance with potential mentors (at least Koichi).

* **Prerequisites**: Ruby/C
* **Programming areas include**: Interpreter design
* **Estimated difficulty level**: Hard
* **Potential mentors**: @ko1

### Make a new profiler

Profiling is an important technique to improve the software performance.
Ruby has several profilers and it has several issues.

Please design your best profiler compare with existing profilers.
To apply this development topic, please explain the existing profilers and why your profiler can be better.

* **Prerequisites**: Ruby/C/Profiler desgin
* **Programming areas include**: Profiler tools
* **Estimated difficulty level**: Medium/Hard
* **Potential mentors**: @ko1

### Make better benchmark set

Ruby community doesn't has enough benchmark set to compare implementations.
From top down approach, we need more big applications we can try with minimum steps.
From bottom up approach, we need more microbenchmarks for each functionalities (class/methods).
With your benchmark set, please expose Ruby's bottleneck.

* **Prerequisites**: Ruby
* **Programming areas include**: Ruby
* **Estimated difficulty level**: Easy/Medium
* **Potential mentors**: @ko1

### Ractor-supported libraries

Ruby 3.0 introduced new concurrent/parallel abstraction named Ractor.
To make Ractor-supported libraries we need to modify several lines.

Please check well-known libraries (standard libraries, most popular gems, ...) and modify them to support Ractor.
Making new libraries which utilize Ractor (e.g. Rack-sever with Ractor) is also good idea.

* **Prerequisites**: Ruby
* **Programming areas include**: Ruby
* **Estimated difficulty level**: Easy/Medium
* **Potential mentors**: @ko1/@hsbt

## [For students] Propose Your Own?

If nothing on this list interests you, you can always propose your own.
Ask a person who is a candidate of the mentor and send an email to Koichi <ko1@atdot.net> about the project plan and mentor's recommendation.

## [For mentor candidates] Propose your project?

Please ask Koichi <ko1@atdot.net> about it and add your project in this project.
Any Ruby-related projects (interpreter, eco-system, documentation, ...) are welcome.

----

# Past ideas (~2020)

There are many Ruby and Ruby-related projects that could be a good Google Summer of Code project. Each link on this page goes to a list of ideas for a particular open source project or library.

* [MRI (Matz Ruby Interpreter)](https://github.com/rubygsoc/rubygsoc/wiki/Ideas-for-MRI-(Matz-Ruby-Interpreter))
* [RubyGems](https://github.com/rubygsoc/rubygsoc/wiki/Ideas-for-RubyGems)
* [Celluloid](https://github.com/rubygsoc/rubygsoc/wiki/Ideas-for-Celluloid)
* [OpenSSL](https://github.com/rubygsoc/rubygsoc/wiki/Ideas-for-OpenSSL)
* [Async](https://github.com/rubygsoc/rubygsoc/wiki/Ideas-for-Async)
* [Bundler](https://github.com/rubygsoc/rubygsoc/wiki/Ideas-for-Bundler)
* [Shrine](https://github.com/rubygsoc/rubygsoc/wiki/Shrine)
* [Gemstash](https://github.com/rubygsoc/rubygsoc/wiki/Ideas-for-Gemstash)
* [Krypt](https://github.com/rubygsoc/rubygsoc/wiki/Ideas-for-Krypt)
* [BridgeTroll](https://github.com/rubygsoc/rubygsoc/wiki/Ideas-for-BridgeTroll)

