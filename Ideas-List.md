Below is a list of ideas for improving Ruby during Google Summer of Code 2014:

### MRI

#### New C Extension API

Prototype a C extension API which isn't tied to MRI internals and works better on Ruby VMs that utilize copying garbage collectors. Possible directions could include creating a minimal, "blessed" subset of the existing C extension API, or design a completely new C extension API from scratch which reflects Ruby's modern-day needs. The goal would be to produce a proof-of-concept implementation that works with at least MRI.

### RubyGems

#### Support The Update Framework with RubyGems

A partial implementation of [The Update Framework](http://theupdateframework.com/) for RubyGems exists for both [RubyGems](https://github.com/square/rubygems/tree/tuf) and [RubyGems.org/Gemcutter](https://github.com/square/rubygems.org/tree/tuf). The goal of this project is to finish up the implementation and get it into a state where it could be deployed for the entire RubyGems ecosystem.

### Bundler

...

### OpenSSL

#### Extract OpenSSL into a Gem

This work would involve extracting OpenSSL from the MRI standard library and packaging it into a Gem. Optionally it could involve integrating the jruby-openssl gem and placing both under a single shared test suite.

#### Hardening Work

The default ciphersuite and other TLS configuration parameters for OpenSSL are not as good as they could be. This work would involve choosing better defaults for OpenSSL out-of-the-box.

### Krypt

...

### Sidekiq

- Job Metrics - Collect runtime metrics per job type for historical performance tracking
- Cron Jobs - implement a scheduling system which triggers jobs based on a cron schedule

### Adhearsion

http://adhearsion.com/gsoc

### Celluloid

...