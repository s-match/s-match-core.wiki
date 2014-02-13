S-Match uses [Apache Maven](http://maven.apache.org/) to build. Typically to build and install an artifact into local repository one has to run
```
mvn install
```

To create binary distribution, use [S-Match Utils](https://github.com/s-match/s-match-utils/) and execute
```
mvn package -Psonatype-oss-release
```

Build order is the following:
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
s-match-utils
```