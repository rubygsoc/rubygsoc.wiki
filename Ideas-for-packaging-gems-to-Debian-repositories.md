Nothing is better and satisfying than having the software you've written reach tens of thousands of people.  
For the very same, it would be great to have all the gems available in the Debian repositories as different packages so that all the gems are just an `apt install` away.  
Debian is the most widely used operating system and ships over 50k packages for it's users.  
There are a plethora of gems here which are not available on the Debian machines. So this project would mainly deal with packaging all such gems to the official Debian repositories.

Another complaint we usually get is the unavailablity of packaged gems on minimal Debian ISOs, containers ~ dockers, vagrant machines, etcetera, or the servers themself! But in this project, we'll be taking care of all such things :)

**How to package these gems?**  

For this (can be considered this as an application task), we have wiki available :)  
- You need to have a Debian Sid machine. You can also use docker or it's alternatives. But make sure it is Debian Sid.
- Check the tool [gem2deb](https://wiki.debian.org/Diaspora/Packaging/gem2deb).
- Pick up any gem and try building it's package. [Refer this](https://wiki.debian.org/BalasankarC/DebianRuby/Packaging).
- There sometimes may be a embedded JavaScript library. In such cases we need to split the library, package it as a different package and then link it with the repacked gem. For repacking, [refer this](https://wiki.debian.org/Javascript/Repacking).
- Packaing gems is not as easy as it seems, sometimes you have to make changes, write patches to make it work in the Debian environment. You'll be writing patches, so you need to be well versed with Git. Also, writing patches doesn't mean we will be tampering the source code directly. We'll create diffs and patch the problems separately :)
- For any further details, feel free to text @utkarsh2102.


* **Prerequisites**: Familiarity with Ruby, JavaScript, Debian machines and packaging (could be done during the projectm too).
* **Programming areas include**: Ruby and a little of Javascript.
* **Estimated difficulty level**: Medium.
* **Potential mentors**: @utkarsh2102