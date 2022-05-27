# Install notes

The follow notes are how to create and install the [planet-microbe-semantic-web-analysis](https://github.com/hurwitzlab/planet-microbe-semantic-web-analysis) RDF triplestore and web server on a Linux server. 


## Dependencies 

```
Java12
jq
python3
wget
curl
tarql
Apache Jena
```

## Java 12

From openjdk https://jdk.java.net/archive/ use this (note the similar instructions from https://opensource.com/article/19/11/install-java-linux)

```
wget https://download.java.net/java/GA/jdk12.0.2/e482c34c86bd4bf8b56c0b35558996b9/10/GPL/openjdk-12.0.2_linux-x64_bin.tar.gz
tar -xvzf openjdk-12.0.2_linux-x64_bin.tar.gz
```


Add the following to the bash_profile after consulting [this page](https://www.java67.com/2016/06/how-to-set-javahome-and-path-in-linux.html)

```
# Java12
export JAVA_12_HOME=/home/u19/kblumberg/bin/jdk-12.0.2/
export PATH=$JAVA_12_HOME/bin:$PATH
## if these are commented out java8 becomes the default
```


## [TARQL](https://tarql.github.io/)

*requires java 1.8 or above*

Option 1) Trying this

From https://tarql.github.io/docs/ links to https://github.com/tarql/tarql/releases

```
wget https://github.com/tarql/tarql/releases/download/v1.2/tarql-1.2.tar.gz
```

```
tar –xvzf tarql-1.2.tar.gz
```
*Had to manually type this copying from text editor didn't work don't know why*

This seems to have worked now test TARQL

location of tarql `/home/u19/kblumberg/tarql-1.2/bin/tarql`

```
/home/u19/kblumberg/tarql-1.2/bin/tarql sample-2.sparql TechCrunchcontinentalUSA.csv
```
This works. Now add `/home/u19/kblumberg/tarql-1.2` to path.

`vim ~/.bash_profile`

```
# Tarql
export PATH=$PATH:/home/u19/kblumberg/tarql-1.2/bin //Add this line to the bash_profile
```

`source ~/.bash_profile`


now tarql works e.g. `tarql sample-2.sparql TechCrunchcontinentalUSA.csv`


## [Apache Jena](https://jena.apache.org/)

downloaded apache-jena-X.X.X.tar.gz from https://jena.apache.org/download/index.cgi

```
wget https://dlcdn.apache.org/jena/binaries/apache-jena-4.3.2.tar.gz
tar –xvzf apache-jena-4.3.2.tar.gz
```

Add the following to the bash_profile:
```
# Apache Jena
export JENA_HOME=/home/u19/kblumberg/apache-jena-4.3.2
export PATH=$PATH:$JENA_HOME/bin
```

Testing apache install `tdb2.tdbloader` gives a java error. Need to install java 12 without sudo Access. Made several attempts the following finaly worked. 




# Apache Jena Fuseki

See [downloads page](https://jena.apache.org/download/index.cgi)

get the latest `apache-jena-fuseki-X.X.X.tar.gz`

```
wget https://dlcdn.apache.org/jena/binaries/apache-jena-fuseki-4.3.2.tar.gz
tar -xvzf apache-jena-fuseki-4.3.2.tar.gz
```

Add the following to the bash_profile: 

```
# Apache fuseki
export FUSEKI_HOME=/home/u19/kblumberg/apache-jena-fuseki-4.3.2
export PATH=$PATH:$FUSEKI_HOME
```

it works in `test` I ran `fuseki-server` and it started.

