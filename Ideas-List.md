Below is a list of ideas for improving Ruby during Google Summer of Code 2014:

### MRI

...

### RubyGems

...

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