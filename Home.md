# The Semantic Vectors Package

[[SemanticVectors]] creates semantic [[WordSpace]] models from free natural language text. Such models are designed to represent words and documents in terms of underlying concepts. They can be used for many semantic (concept-aware) matching tasks such as automatic thesaurus generation, knowledge representation, and concept matching. These are described more thoroughly in the [[UseCases]] page. If you have a question about how to use the package or whether a new use-case can be supported, please look through these Wiki pages and archives of the 
[User Group](http://groups.google.com/group/semanticvectors).

## Getting Started
See [[GettingStarted]] and the [maven semanticvectors artifact](http://search.maven.org/#artifactdetails%7Cpitt.search%7Csemanticvectors%7C5.8%7Cjar).
More installation help can be found in the [[InstallationInstructions]].

Java API Documentation is at http://htmlpreview.github.io/?https://github.com/semanticvectors/semanticvectors/blob/gh-pages/apidocs/index.html.

There are a range of [[SearchOptions]], and help on using [[SemanticVectors]] for [[DocumentSearch]].
Some proposed research and development suggestions are on the [[Ideas]] page.

##Algorithms and Techniques
The models are created by applying concept mapping algorithms to term-document matrices created using Apache Lucene. The concept mapping algorithms supported by the package include Random Projection, Latent Semantic Analysis (LSA) and Reflective Random Indexing.

Random Projection is the most scalable technique in practice, because it does not rely on the use of computationally intensive matrix decomposition algorithms. The application of Random Projection for Natural Language Processing (NLP) is descended from Pentti Kanerva's work on Sparse Distributed Memory, which in semantic analysis and text mining, this method has also been called Random Indexing. Singular Value Decomposition is also popular because it is better known, and has in some cases given better results on smaller datasets.

Links to more [[RelatedResearch]] and lots of other topics can be found in the Wiki pages.

## Contributors and Projects
The package was created as part of a project by the University of Pittsburgh Office of Technology Management, and has been developed and maintained by contributors from the University of Texas, Queensland University of Technology, the Austrian Research Institute for Artificial Intelligence, Google Inc., and other institutions and individuals. Contributions are welcome (and reasonably frequent).

There are many ways to get involved, as an end user and a contributor.

Issues and Bugs. Issues and bugs can be posted using the Issues tab above.

User Group. More general questions and discussions may be posted at the group webpage, http://groups.google.com/group/semanticvectors.

Developer Contributions. For development, see [[HowToContribute]]. For suggestions on what to contribute, you could start with the [[Ideas]] page.

GUI. There is a GUI (Graphic User Interface) for Semantic Vectors, made by Michael Ruepp, available at 
https://bitbucket.org/mruepp/semantic-analysis/overview. (Thanks a lot, Michael!)

Projects Using Semantic Vectors. There is an old list of [[ProjectsUsingSemanticVectors]]. Please visit this page and leave comments if you know of any.