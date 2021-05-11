### Basics
`sudo apt install vim curl terminator sshpass nodejs git vlc maven okular google-chrome-stable chromium-browser && snap install intellij-idea-ultimate --classic && snap install spotify`

### Battery saver
1. `sudo add-apt-repository ppa:slimbook/slimbook`
2. `sudo apt update & sudo apt install slimbookbattery`

### Install NVM ([Repositorio](https://github.com/nvm-sh/nvm))
`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash && source ~/.bashrc`

- Node 14 LTS: `nvm install v14.16.1`
- Node 12 LTS: `nvm install v12.22.1`
- Node 10 LTS: `nvm install v10.24.1`
- Node 8 LTS: `nvm install v8.17.0`

### Install Python

[Guia de instalacion](https://phoenixnap.com/kb/how-to-install-python-3-ubuntu)

- Set default python2: `sudo apt install python-is-python2`
- Set default python3: `sudo apt install python-is-python3`
- Check version: `python --version`

### Install JAVA
- JAVA 8: [https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)
- JAVA 11: [https://www.oracle.com/java/technologies/javase-jdk11-downloads.html](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)
- JAVA 16: [https://www.oracle.com/java/technologies/javase-jdk16-downloads.html](https://www.oracle.com/java/technologies/javase-jdk16-downloads.html)

1) `sudo tar -xvzf ~/Downloads/jdk-16.0.1_linux-x64_bin.tar.gz`
2) `sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk-16.0.1/bin/java" 0`
3) `sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk-16.0.1/bin/javac" 0`
4) `sudo update-alternatives --set java /usr/lib/jvm/jdk-16.0.1/bin/java`
5) `sudo update-alternatives --set javac /usr/lib/jvm/jdk-16.0.1/bin/javac`

**To checK versions installed:** 

JAVA: `update-alternatives --list java`
JAVAC: `update-alternatives --list javac`

**To define default version:**

`export JAVA_HOME="/usr/lib/jvm/jdk-16.0.1"`

### Install SBT ([Documentacion](https://www.scala-sbt.org/1.x/docs/Installing-sbt-on-Linux.html))
1) `echo "deb https://repo.scala-sbt.org/scalasbt/debian all main" | sudo tee /etc/apt/sources.list.d/sbt.list`
2) `echo "deb https://repo.scala-sbt.org/scalasbt/debian /" | sudo tee /etc/apt/sources.list.d/sbt_old.list`
3) `curl -sL "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x2EE0EA64E40A89B84B2DF73499E82A75642AC823" | sudo apt-key add`
4) `sudo apt update`
5) `sudo apt install sbt`

### Bash alias y exports
export JAVA_HOME=/usr/lib/jvm/jdk1.8.0_291

export ENVIRONMENT=production

alias changeJava='sudo update-alternatives --config java'

alias cloudia='/usr/bin/cloudia'

alias vpn='/usr/local/pulse/PulseClient_x86_64.sh -h newton.despegar.net -u gonzalo.montero -r IT'