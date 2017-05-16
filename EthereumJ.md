# Installation

We integrated EthereumJ in our project via a gradle modification. We added EthereumJ as well as the solcJ compiler as dependencies to our gradle project this way : 
```
repositories {
    mavenCentral()
    maven {
        url 'http://www.janus-project.org/maven'
    }
 /*...*/
}

dependencies {
/*...*/
    compile 'org.ethereum:ethereumj-core:1.4.+'
    compile 'org.ethereum:solcJ-all:0.4.+'
/*...*/
}
```

for the whole installation process, see the official repo [here](https://github.com/ethereum/ethereumj).

