S-Match uses [Apache Maven](http://maven.apache.org/) to build. Typically to build and install an artifact into local repository one has to run
```
mvn clean install
```

Build order of the modules is the following:
```
s-match-parent
s-match-core
s-match-io
s-match-logic
s-match-nlp
s-match-nlp-annotation
s-match-nlp-opennlp
s-match-spsm
s-match-wordnet
s-match-examples
```

Checkout all modules into one directory:
```
git clone https://github.com/s-match/s-match-parent/
git clone https://github.com/s-match/s-match-core/
git clone https://github.com/s-match/s-match-io/
git clone https://github.com/s-match/s-match-logic/
git clone https://github.com/s-match/s-match-nlp/
git clone https://github.com/s-match/s-match-nlp-annotation/
git clone https://github.com/s-match/s-match-nlp-opennlp/
git clone https://github.com/s-match/s-match-spsm/
git clone https://github.com/s-match/s-match-wordnet/
git clone https://github.com/s-match/s-match-examples/
git clone https://github.com/s-match/s-match-utils/
```

Convenient one-liner to build the modules
* for Windows (cmd)
```
for %i in (s-match-parent,s-match-core,s-match-io,s-match-logic,s-match-nlp,s-match-nlp-annotation,s-match-nlp-opennlp,s-match-spsm,s-match-wordnet) do pushd %i && mvn clean install clean -Dmaven.test.skip && popd
```
* for Linux (bash)
```
for i in s-match-parent s-match-core s-match-io s-match-logic s-match-nlp s-match-nlp-annotation s-match-nlp-opennlp s-match-spsm s-match-wordnet; do cd $i && mvn clean install clean -Dmaven.test.skip && cd ..; done
```

To create binary distribution, use [S-Match Utils](https://github.com/s-match/s-match-utils/), install legacy jars in your local repository
```
cd lib/
sh install.sh
```
and then execute
```
mvn clean package -Psonatype-oss-release
```
It will build ```s-match-utils/target/s-match-<VERSION>.zip```.