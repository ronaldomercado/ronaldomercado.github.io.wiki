
apt update vs apt-get update

https://itsfoss.com/apt-vs-apt-get-difference/

Bottom line: for scripts use apt-get update

latest packages installed - done by checking logs in dpkg.log

    grep " install " /var/log/dpkg.log

This is equivalent to "rpm -qa --last"

[reference in askubuntu.com](https://askubuntu.com/questions/17012/is-it-possible-to-get-a-list-of-most-recently-installed-packages)