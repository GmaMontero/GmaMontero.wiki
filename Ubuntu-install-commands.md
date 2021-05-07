### Basics
`sudo apt install vim curl terminator sshpass nodejs git vlc maven okular google-chrome-stable chromium-browser && snap install intellij-idea-ultimate --classic && snap install spotify`

### Install NVM ([Repositorio](https://github.com/nvm-sh/nvm))
`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash && source ~/.bashrc`

- Node 14 LTS: `nvm install v14.16.1`
- Node 12 LTS: `nvm install v12.22.1`
- Node 10 LTS: `nvm install v10.24.1`
- Node 8 LTS: `nvm install v8.17.0`

### Install JAVA
- JAVA 8: [https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)
- JAVA 11: [https://www.oracle.com/java/technologies/javase-jdk11-downloads.html](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)
- JAVA 16: [https://www.oracle.com/java/technologies/javase-jdk16-downloads.html](https://www.oracle.com/java/technologies/javase-jdk16-downloads.html)

1) `sudo tar -xvzf ~/Downloads/jdk-16.0.1_linux-x64_bin.tar.gz`
2) sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk-16.0.1/bin/java" 0
3) sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk-16.0.1/bin/javac" 0
4) sudo update-alternatives --set java /usr/lib/jvm/jdk-16.0.1/bin/java
5) sudo update-alternatives --set javac /usr/lib/jvm/jdk-16.0.1/bin/javac

**To checK versions installed:** 

JAVA: `update-alternatives --list java`
JAVAC: `update-alternatives --list javac`

**To define default version:**

export JAVA_HOME="/usr/lib/jvm/jdk-16.0.1"
