Debian is one of the widely adopted operating systems and ships over 51k packages for it's users. Rails is 
one of the most important package among Debian ruby packages. The current version in Debian is 5.2.2.1. 

In Debian, we maintain only one version of a package and since hundreds of packages are dependent on rails5, it is not easy to update to rails6. While updating, we should have a proper transition of these hundreds of packages to ensure support for rails6. The task is to fix packages that does not support rails6 which will involve intensive ruby coding, PRs to upstream etc. 

**Debian Package**  
Some useful links to Debian Packaging concepts.
- https://wiki.debian.org/Packaging
- https://wiki.debian.org/Teams/Ruby/Packaging
- https://wiki.debian.org/PackageTransition

For any further details, feel free to text @srudchandran.

* **Prerequisites**: Some expertise with Ruby, Rails
* **Desired**: Familiarity with Debian, packaging concepts and git
* **Programming areas include**: Ruby, Ruby on rails
* **Estimated difficulty level**: Medium to hard
* **Potential mentors**: @srudchandran