
apt update vs apt-get update

https://itsfoss.com/apt-vs-apt-get-difference/

Bottom line: for scripts use apt-get update

latest packages installed - done by checking logs in dpkg.log

    grep " install " /var/log/dpkg.log

This is equivalent to "rpm -qa --last"

[reference in askubuntu.com](https://askubuntu.com/questions/17012/is-it-possible-to-get-a-list-of-most-recently-installed-packages)

==
how to upgrade from noble to resolute

https://www.fosslinux.com/155927/how-to-upgrade-ubuntu-24-04-to-26-04-lts-2026-guide.htm

40 to 60 minutes ....

Page with possible translations for package management
https://inai.de/linux/adm_pack.php

Also
List contents of package:

dpkg -c foo.deb

Display info of package:

dpkg -I foo.deb

List contents of installed package:

dpkg -L foo

Display info of installed package:

dpkg -p foo

Some of your commands have no direct equivalent and you’ll need to write scripts.

The two man pages you want are dpkg-deb and dpkg-query.

[source is forums.opensuse.com](https://forums.opensuse.org/t/debian-equivalents-for-some-specific-rpm-commands/49378/2)
