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

#### XDG compliant for the toolchains

The toolchains of the ruby language like rubygems, rdoc and irb is not compliant with [XDG configuration](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html). You code the users can use the XDG for their configurations

You can take over https://github.com/ruby/ruby/pull/2174 or implement the new pull-request.

* **Prerequisites**: Understand the linux configuration basics like dotfiles.
* **Programming areas include**: Ruby.
* **Estimated difficulty level**: easy-medium
* **Potential mentors**: @hsbt and @aycabta
