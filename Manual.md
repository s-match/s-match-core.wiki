# S-Match Manual

S-Match is a framework for semantic matching algorithms. It contains implementations of several algorithms.

# Semantic Matching Algorithms

## Generic Semantic Matching

S-Match is the original semantic matching algorithm, which gave birht to the homonymous framework. S-Match takes two input files which contain tree-like structures and computes the semantic relation for each pair of nodes between two trees.
 
The computation is performed in four steps:

 * **Step 1**: for all labels L in two trees, compute concepts of labels, ```C@L```. ```Preprocessor``` component executes this step.
 * **Step 2**: for all nodes N in two trees, compute concepts at nodes, ```C@N```. ```Classifier``` component executes this step.
 * **Step 3**: for all pairs of labels in two trees, compute relations among ```C@L```s. ```Element level matcher library``` component executes this step.
 * **Step 4**: for all pairs of nodes in two trees, compute relations among ```C@N```s. ```Structure level matcher``` component executes this step.

## Minimal Semantic Matching

There may be many redundant links in the resulting mapping returned by the generic ```S-Match``` algorithm. The minimal mapping algorithm filters the redundant links. No further filtering of the resulting mapping is possible without loosing its property of minimality. As an example, [conf/s-match-minimal.properties](https://github.com/s-match/s-match-utils/blob/master/src/main/resources/conf/s-match-minimal.properties) file contains the settings for the minimal matching. Minimal mapping can be computed from scratch by using proper tree matcher or it can be computed by filtering the mapping using filters. ```TreeMatcher``` configuration file key specifies the tree matcher for the matching process. It should point to the implementation of [ITreeMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/structure/tree/ITreeMatcher.html) interface, such as [OptimizedStageTreeMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/structure/tree/OptimizedStageTreeMatcher.html) class which computes the minimal mapping.

Alternatively to using minimal tree matcher, a mapping filter can be used to minimize a mapping. ```MappingFilter``` configuration file key configures the filter to use for filtering the mapping. There are different filters implemented in ```S-Match```. They all implement [IMappingFilter](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/filters/IMappingFilter.html) interface, and include [RedundantMappingFilterEQ](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/filters/RedundantMappingFilterEQ.html) for removing redundant relations, [RetainRelationsMappingFilter](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/filters/RetainRelationsMappingFilter.html) for retaining only relations of a specific type, and  [RandomSampleMappingFilter](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/filters/RandomSampleMappingFilter.html) for sampling a mapping.

## Structure Preserving Semantic Matching

In many cases it is desirable to match structurally identical elements of both the source and the target parts of the input. This is specially the case when comparing signatures of functions such as web service descriptions or APIs. [Structure Preserving Semantic Matching (SPSM)](http://semanticmatching.org/spsm.html) is a variant of the basic semantic matching algorithm. SPSM can be useful for facilitating the process of automatic web services composition, returning a set of possible mappings between the functions and their parameters.

Currently, SPSM is implemented by [SPSMMappingFilter](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/filters/SPSMMappingFilter.html)  which uses the mapping results of [DefaultNodeMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/structure/node/DefaultNodeMatcher.html) for computing the similarity score between the input lightweight ontologies, then filtering the links in order to comply with the [SPSM](http://semanticmatching.org/spsm.html) rules.

The configuration file [conf/s-match-spsm.properties](https://github.com/s-match/s-match-utils/blob/master/src/main/resources/conf/s-match-spsm.properties) contains an example setting for SPSM. ```TreeMatcher``` configuration file key specifies the tree matcher for the matching process. It should point to the implementation of [ITreeMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/structure/tree/ITreeMatcher.html) interface, in this case, [SPSMTreeMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/structure/tree/spsm/SPSMTreeMatcher.html) class which computes the Structure Preseving mappings. The key ```TreeMatcher.SPSMTreeMatcher.nodeMatcher``` specifies the default node matcher to be used, for example [DefaultNodeMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/structure/node/DefaultNodeMatcher.html). The ```TreeMatcher.SPSMTreeMatcher.spsmFilter``` key should point to [SPSMMappingFilter](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/filters/SPSMMappingFilter.html).

# Command Line Interface (CLI)

S-Match command line interface consists of several parts: configuration files, commands, their arguments and options. Broadly speaking, the processing follows this scheme, implemented by the [CLI](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/CLI.html), which: 
 * loads the configuration file (default or specified),
 * overrides configuration properties from command line, if any, 
 * sets the properties (and thus initializes the components), 
 * takes in the specified command, 
 * takes in the command arguments,
 * executes the command by calling the appropriate API methods.

To run S-Match sample matching task, execute ```bin\all-cw.bat``` or ```bin/all-cw.sh```. S-Match assumes that it is invoked with the bin as the working (current) directory and all relative paths in the configuration files are written assuming this. However, one can change the paths, they are not hardcoded.

The following commands are available in S-Match CLI:

 * **wntoflat** Converts the [WordNet](http://wordnet.princeton.edu) dictionary into internal binary format and saves it locally to speed up element-level matching. [create-wn-caches](https://github.com/s-match/s-match-utils/blob/master/src/main/resources/bin/create-wn-caches.sh) script is a sample of using this command.
 * **convert** ``input-file output-file``	 Converts the ``input-file`` in the input format into the ``output-file`` in the output format. The input and output file names are passed as parameters for this command.
 * **convert** ``source-file target-file input-file output-file`` Converts the mapping in the ``input-file`` in the input format into the ``output-file`` in the output format. The input and output file names are passed as parameters for this command, preceded by the files with source and target contexts.
 * **offline**	``input-file output-file`` Reads the ``input-file``, computes the concepts of label and concepts at node, that is the 1st and 2nd steps of S-Match algorithm and renders the output into the ``output-file``.
 * **online**	``source-file target-file output-file`` Reads the ``source-file`` and the ``target-file`` and performs the semantic matching between labels and nodes, that is the 3rd and 4th steps of S-Match algorithm. Writes the results into the ``output-file``.
 * **filter** ``source-file target-file input-file output-file`` Reads the mapping between the ``source-file`` and the ``target-file`` from the ``input-file``, filters it and writes it into the ``output-file``.

The following options are available in S-MatchCLI:

 * **-config=**	``file.properties`` Specifies the properties file which configures the components and the run-time parameters. See example configuration files, such as [s-match.properties](https://github.com/s-match/s-match-utils/blob/master/src/main/resources/conf/s-match.properties) and [s-match-Tab2XML.properties](https://github.com/s-match/s-match-utils/blob/master/src/main/resources/conf/s-match-Tab2XML.properties)
 * **-property=**	``key=value`` Overrides the property ``key`` from the current properties file with the value ``value``. It is possible to use it multiple times.

A configuration file is essential to proper S-Match operation. S-Match has a default configuration file which is read when no '''-config=''' option is specified. The default configuration is loaded from ``s-match.properties`` in the classpath.

Configuration files provide a convenient way to configure the system. However, at times it might be useful to override one or two out of many options in the configuration file with another value. For example, if one conducts a series of experiments and wants to run a threshold value of a matcher through a certain range, then **-property=** command line option is a convenient way to accomplish this. It is possible to use the option multiple times, thus override several parameters in a configuration file.

The ``match-manager`` script provides a convenient way to call S-Match via the command line. It configures the classpath, Log4J, and JVM memory options. So, for example, to run a convert command one can execute:

```
./match-manager.sh convert ../test-data/cw/c.txt ../test-data/cw/c.xml -config=../conf/s-match-Tab2XML.properties
```

For further details see [CLI](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/CLI.html), which provides S-Match command line interface, and sample configuration files in the ``conf`` folder of the distribution.

# Graphical User Interface (GUI)

S-Match provides a graphical user interface for editing contexts and mappings. This interface can be launched using ```s-match-gui``` script.

![S-Match GUI](https://sourceforge.net/apps/trac/s-match/attachment/wiki/Manual/S-Match-GUI-annotated.png)

The functionality of the GUI depends on the currently selected configuration file. **Drop-down box 1** lists available configuration files and on selection reconfigures S-Match accordingly. For example, which files will be listed in the open context dialog depends on which context loader is configured in the currently selected configuration file. The same applies to the matching procedure and saving: ```s-match.properties``` contains default configuration which loads and saves contexts into *.xml files and creates mappings using default algorithm, ```s-match-minimal.properties``` is useful for creating minimal mappings, ```s-match-Tab2XML.properties``` is useful for loading files in tab-delimited format.

**Text field 2** shows the location of currently loaded mapping and, if the mapping has been modified and has not been saved yet, the \* symbol is added to the end of mapping location. Similar text fields are located above the left and right trees, for the source and the target **Text field 5** contexts respectively.

**Toolbar 3** contains controls for managing the mapping, such as loading, saving and link creation. To create a new link one should select the source node in the source context, the target node in the target context and should execute "Add Link" action, by clicking respective button or pressing Ctrl+Alt+Ins key combination.

**Toolbar 4** contains controls for managing the source context, such as loading, saving, adding and deleting nodes. Similar toolbar is available on the right side for the target context.

The links between contexts are displayed using **link nodes with respective relation icons 8**. Such link node is located under the node where link starts and after selecting such a link node, the target of the link is located and visualized in the opposite tree. Link nodes allow link relation to be edited by choosing respective relation from the **link relation drop down box 9**.

If during tree navigation one selects a link, the corresponding node in the target is located and displayed. Sometimes due to lack of screen space and size of the context the complete path to the root node is not visible and in this case the GUI coalesces the intermediate nodes, as shown by the **coalesced nodes icon 6**. The names of the coalesced nodes are still displayed (abbreviated when necessary) using **coalesced nodes tool tip 7**. To uncoalesce the node one can double click the icon or press **Uncoalesce all button 10**.

**Links table 11** contains links of the currently loaded mapping. It is synchronized in navigation with trees above, and when ones chooses a link in the table, it is selected in trees and vice versa. To save screen estate, **Log window 12**, as well as **Links table 11** can be collapsed using arrows on the divider.

Let us walk through actions necessary to create a mapping between included in the distribution example classifications ``test-data/cw/c.txt`` and ``test-data/cw/w.txt``:
 1. ``c.txt`` and ``w.txt`` are in tab-delimited format, therefore one needs to select the configuration ``s-match-Tab2XML.properties`` which contains tab-delimited format context loader
 1. To load ``c.txt`` as source context, press Open Source context button, navigate to and select ``test-data/cw/c.txt``
 1. To load ``w.txt`` as target context, press Open Target context button, navigate to and select ``test-data/cw/w.txt``
 1. To create a default mapping, change the configuration to ``s-match.properties``
 1. Select Mapping->Create to preprocess the contexts, run the matching and create the mapping
 1. Select Mapping->Save to save the mapping

If one wants to create a minimal mapping, one should select the ``s-match-minimal.properties`` configuration and then run the matching process by selecting Mapping->Create. Similarly, if one needs to save the mapping or context in a different format, or load from a different format, or use another matcher, such as SPSM - one should first select appropriate configuration and the execute the action.

# Framework

[S-Match framework](https://github.com/s-match) contains several modules to allow one to include necessary functionality as needed:
 * [S-Match Code](https://github.com/s-match/s-match-code) contains all major interfaces, data structures and some implementations.
 * [S-Match IO](https://github.com/s-match/s-match-io) contains several implementations of loaders and renderers.
 * [S-Match Logic](https://github.com/s-match/s-match-logic) contains implementations of SAT solvers, required to solve logical problems.
 * [S-Match NLP](https://github.com/s-match/s-match-nlp) contains implementations of context preprocessors which enable the conversion of natural language metadata into logical formulas.
 * [S-Match NLP Annotation](https://github.com/s-match/s-match-nlp-annotation) contains tools for natural language metadata annotation. Annotated corpora enables one to train statistical models needed for using OpenNLP-based context preprocessors.
 * [S-Match NLP OpenNLP](https://github.com/s-match/s-match-nlp-opennlp) contains OpenNLP-based context preprocessors.
 * [S-Match parent](https://github.com/s-match/s-match-parent) contains common settings for all Maven modules of S-Match.
 * [S-Match SPSM](https://github.com/s-match/s-match-spsm) contains implementation of structure-preserving semantic matching algorithm.
 * [S-Match Utils](https://github.com/s-match/s-match-utils) contains implementations of legacy classes, legacy libraries as well as command-line tools, configuration files, sample trees and sample scripts.
 * [S-Match WordNet](https://github.com/s-match/s-match-wordnet) contains WordNet-based implementations of linguistic oracles.

Typically, to create a particular configuration, one adds necessary modules to project dependencies and prepares a configuration file wiring the components together.

# Application Program Interface (API)

[HowToCallAPI](https://github.com/s-match/s-match-core/wiki/HowToCallAPI) page explains how to work with S-Match API. The API itself is described in the [S-Match API Javadocs](http://semanticmatching.org/javadocs/index.html). The following sections provide an overview of the data structures and the components of S-Match.

# Data Structures

## Trees

S-Match framework operates on tree-like data structures. Many inputs for matching, such as database schemas or classifications can be converted into a tree. We call such inputs contexts. Context information can be accessed from the [IContext](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/trees/IContext.html) interface. A context contains nodes, each of which has a parent node and children nodes. Basic node information can be accessed from the [INode](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/trees/INode.html) interface. In addition to the structural information provided by the [INode](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/trees/INode.html) interface, a node contains the information about original label and formulas. This information is provided by the [INodeData](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/trees/INodeData.html) interface. It includes the concept of label ``cLabFormula``, the concept at node ``cNodeFormula``, the node id and the set of atomic concepts of label ``ACoL``s. Atomic concept of label approximately corresponds to one token and the information about it is provided by the [IAtomicConceptOfLabel](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/ling/IAtomicConceptOfLabel.html) interface. An atomic concept of label may contain several senses, each represented by an instance of the [ISense](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/ling/ISense.html) interface. A sense is identified by its part of speech (POS) and an id in a dictionary (provided by a linguistic oracle, see [ILinguisticOracle](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/oracles/ILinguisticOracle.html)).

## Mappings

The result of the matching process is a mapping between two contexts, source and target. A mapping is represented by the [IMapping](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/mappings/IMapping.html) interface. A mapping is basically a set of mapping elements, represented by the [IMappingElement](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/mappings/IMappingElement.html) interface. Mappings are produced by a mapping factory, represented by the [IMappingFactory](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/mappings/IMappingFactory.html) interface. Two types of mapping implementations are supplied with S-Match: matrix-based and hash-based. Matrix-based implementation [MatrixMapping](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/mappings/MatrixMapping.html) is backed by a matrix (see [IMatchMatrix](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/matrices/IMatchMatrix.html) and [MatchMatrix](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/matrices/MatchMatrix.html)) and provides fast access to the mapping. Hash-based implementation [HashMapping](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/mappings/HashMapping.html) is backed by a !HashSet and provides memory-efficient option for large mappings. An alternative solution is to use a matrix mapping with a sparse matrix implementation (see [JavaSparseArray](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/matrices/JavaSparseArray.html)).
			
# Components

S-Match framework is built out of components. Components can be instantiated and configured by the [MatchManager](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/MatchManager.html) and other components. A component should implement the [IConfigurable](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/components/IConfigurable.html) interface. A base class for components is provided in the [Configurable](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/components/Configurable.html). Each component has its own configuration file key, which is used as a prefix for other component configuration keys.

Components can be normal and global. Global components are introduced to support services reusable by several other components. For example, mappings are produced in several places (3rd and 4th step), therefore it makes sense to make a mapping factory a global component. Global components have the ``Global.`` prefix before the name of their configuration key.

S-Match contains the following components:

## Classifiers
Classifiers perform the 2nd step of the algorithm. They build the concept at node formulas and convert them into into the conjunctive normal form (CNF). A classifier should implement the [IContextClassifier](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/classifiers/IContextClassifier.html) interface. See [IContextClassifier](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/classifiers/IContextClassifier.html) for a list of available implementations.

## Deciders
Deciders provide access to a SAT solver. A decider should implement the [ISATSolver](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/deciders/ISATSolver.html) interface. See [ISATSolver](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/deciders/ISATSolver.html) for a list of available implementations.

## Matchers
Matchers compute the semantic relations between concepts of label and concepts at node. There are two types of matchers in S-Match:

### Element Level
Element level matchers compute the relations between concepts of label, that is, implement step 3 of S-Match algorithm. Element Level matchers are usually bundled in a Library. An element-level matcher library should implement the [IMatcherLibrary])http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/element/IMatcherLibrary.html) interface. See [IMatcherLibrary](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/element/IMatcherLibrary.html) for a list a available implementations.

### Structure Level
Structure Level or Tree matchers compute the relations between concepts at node, that is, implement step 4 of S-Match algorithm. A tree matcher should implement the [ITreeMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/structure/tree/ITreeMatcher.htm) interface. See [ITreeMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/structure/tree/ITreeMatcher.htm) for a list of available implementations.

## Filters
This component filters the result of semantic matching. A mapping filter should implement the [IMappingFilter](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/filters/IMappingFilter.html) interface. See [IMappingFilter](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/filters/IMappingFilter.html) for a list of available implementations.

## Loaders
This component loads contexts and mappings from file or database.

### Context Loaders
A context loader loads a context from a file or database. A context loader should implement the [IContextLoader](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/loaders/context/IContextLoader.html) interface. See [IContextLoader](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/loaders/context/IContextLoader.html) for a list of available implementations.

### Mapping Loaders
A mapping loader loads a mapping from a file or database. A mapping loader should implement the [IMappingLoader](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/loaders/mapping/IMappingLoader.html) interface. See [IMappingLoader](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/loaders/mapping/IMappingLoader.html) for a list of available implementations.


## Oracles and Background Knowledge
This component provides access to linguistic knowledge and background knowledge. The component contains linguistic oracles, which provide access to linguistic knowledge, such as base forms and senses and should implement the [ILinguisticOracle](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/oracles/ILinguisticOracle.html) interface. See [ILinguisticOracle](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/oracles/ILinguisticOracle.html) for a list of available implementations.

The background knowledge is accessed via the component which implements [ISenseMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/oracles/ISenseMatcher.html) interface. The background knowledge components provides access to relations between the senses of words. The background knowledge component should accept and provide relations between the senses given out by the linguistic oracle. See [ISenseMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/oracles/ISenseMatcher.html) for a list of available implementations.

## Preprocessors
The preprocessor creates concepts of label out of natural language labels, that is, performs the 1st step of S-Match algorithm. A preprocessor should implement the [IContextPreprocessor](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/preprocessors/IContextPreprocessor.htm) interface. See [IContextPreprocessor](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/preprocessors/IContextPreprocessor.htm) for a list of available implementations.

## Renderers
The renderer renders the context or mapping into file or database. There are two types of renderers in S-Match:

### Context Renderers
They render the contexts into a file or a database. A context renderer should implement the [IContextRenderer](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/renderers/context/IContextRenderer.html) interface. See [IContextRenderer](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/renderers/context/IContextRenderer.html) for a list of available implementations.

### Mapping Renderers
They render the mapping which is the result of a matching, into a file or a database. A mapping renderer should implement the [IMappingRenderer](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/renderers/mapping/IMappingRenderer.html) interface. See [IMappingRenderer](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/renderers/mapping/IMappingRenderer.html) for a list of available implementations.

# Configuration
Configuration files define the implementations of the components and constants used to run the program. There are three types of configuration in S-Match. 

## S-Match
The ``s-match.properties``, ``s-match-minimal.properties`` and ``conf/s-match-Tab2XML.properties`` files are the examples of configuration settings for different matching scenarios. They configure S-Match components such as classifier, loader, renderer, preprocessor, matcher, filter and decider.

[MatchManager](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/MatchManager.html) instantiates and configures the initial list of components, which, in turn, read their configuration and might instantiate their own subcomponents. Only those components described in the configuration file are instantiated. Thus it is possible to avoid loading of relatively heavy components when they are not needed or to manage a memory footprint of S-Match by using appropriate components and trading memory for speed or vice versa. The ``s-match.properties`` configuration file is the most complete general-purpose configuration file. 

A configuration file is a set of key=value pairs. A configuration file is divided into sections, a section per component. A section is a set of keys with a common prefix. A component configuration section has the following format:

```
ComponentKey=fully.qualified.ComponentClassName
ComponentKey.ComponentClassName.key=value
```

Components prefixed with ``Global.`` can be reused in configuration of other components. These are instantiated once and are accessible to be reused. For example, declare the global component
```
Global.ComponentKey=fully.qualified.ComponentClassName
``` 
and reuse it as a subcomponent
```
AnotherComponentKey=fully.qualified.ComponentClassName
AnotherComponentKey.ComponentClassName.key=Global.ComponentKey
```

The initial list of components that [MatchManager](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/MatchManager.html) tries to instantiate includes:
 * Linguistic Oracle, configuration prefix ``LinguisticOracle``, see [ILinguisticOracle](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/oracles/ILinguisticOracle.html)
 * Sense Matcher, configuration prefix ``SenseMatcher``, see [ISenseMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/oracles/ISenseMatcher.html)
 * Mapping Factory, configuration prefix ``MappingFactory``, see [IMappingFactory](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/data/mappings/IMappingFactory.html)
 * Context Loader, configuration prefix ``ContextLoader``, see [IContextLoader](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/loaders/context/IContextLoader.html)
 * Context Renderer, configuration prefix ``ContextRenderer``, see [IContextRenderer](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/renderers/context/IContextRenderer.html)
 * Mapping Loader, configuration prefix ``MappingLoader``, see [IMappingLoader](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/loaders/mapping/IMappingLoader.html)
 * Mapping Renderer, configuration prefix ``MappingRenderer``, see [IMappingRenderer](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/renderers/mapping/IMappingRenderer.html)
 * Mapping Filter, configuration prefix ``MappingFilter``, see [IMappingFilter](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/filters/IMappingFilter.html)
 * Context Preprocessor, configuration prefix ``ContextPreprocessor``, see [IContextPreprocessor](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/preprocessors/IContextPreprocessor.html)
 * Context Classifier, configuration prefix ``ContextClassifier``, see [IContextClassifier](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/classifiers/IContextClassifier.html)
 * Matcher Library, configuration prefix ``MatcherLibrary``, see [IMatcherLibrary](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/element/IMatcherLibrary.html)
 * Tree Matcher, configuration prefix ``TreeMatcher``, see [ITreeMatcher](http://semanticmatching.org/javadocs/it/unitn/disi/smatch/matchers/structure/tree/ITreeMatcher.html)

For configuration options available for a specific component see comments in ``s-match.properties`` or component javadoc or source file.

##  extJWNL
S-Match uses [extJWNL](http://extjwnl.sourceforge.net/) to accesss WordNet. extJWNL is configured by the ``conf/file_properties.xml``. It configures the dictionary class path, WordNet version, local path of WordNet dictionary etc. By default, S-Match is configured with WordNet 3.1 via classpath resources.

## Logging
S-Match is written using [SLF4J](http://www.slf4j.org/) and uses [Log4J](http://logging.apache.org/log4j/index.html) by default to log information, debug and error messages. ``log4j.properties`` configures the Log4J. It configures the logging properties such as date time pattern, maximum file size, file path etc. See [Log4J](http://logging.apache.org/log4j/1.2/index.html) documentation for information about how to edit this configuration file.