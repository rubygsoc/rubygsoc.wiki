Octopus (https://github.com/thiagopradi/octopus) is a database sharding implementation for ActiveRecord. 

# Rewrite Octopus Internals

Currently, Octopus code relies on a heavily monkey-patch code base - which has caused some trouble for us (both maintainer and users) to support different versions of Rails. This idea is to rewrite it's internals, while extracting a few pieces of code in separate gems.

* **Prerequisites:** Familiarity with Ruby and ActiveRecord

* **Programming areas include:** Ruby, ActiveRecord, Databases

* **Estimated difficulty level:** easy to medium

* **Potential mentors:** @thiagopradi
