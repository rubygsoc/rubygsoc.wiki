#### Extract OpenSSL into a Gem

This work would involve extracting OpenSSL from the MRI standard library and packaging it into a Gem. Optionally it could involve integrating the jruby-openssl gem and placing both under a single shared test suite. Some of this work has been done already in the [Ruby OpenSSL project](https://github.com/ruby/openssl) but a great deal remains to be done to ensure this is a real-world replacement for OpenSSL as it exists in the standard library today.

* **Prerequisites**: Familiarity with Ruby and OpenSSL
* **Programming areas include**: Ruby, C
* **Estimated difficulty level**: medium to hard
* **Potential mentors**: @digitalextremist, @bascule?

#### Merge openssl gem and jruby-openssl gem

These two gems implement the same gem with the same functionality, but are separate gems that do not share a test suite. Because of this, there is often inconsistent behavior between the two gems.

If merged, they could share a test suite across both platforms, and also ensure that `gem 'openssl'` works everywhere on all Rubies.

* **Prerequisites**: Familiarity with Ruby, OpenSSL, and JRuby
* **Programming areas include**: Ruby, C, Java
* **Estimated difficulty level**: medium to hard
* **Potential mentors**: @digitalextremist, @bascule?, @headius?