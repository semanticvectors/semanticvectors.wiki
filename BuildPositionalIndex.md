## BuildPositionalIndex ##

The BuildPositionalIndex class provides a command line interface through which "sliding window" models can be constructed. In these models, the vector representation for a word is derived from the words that occur in proximity to it in a window moved through the text corpus. For example, consider the sequence "fast is [fine] but accuracy". When encoding this sequence, the semantic vector for the word "fine" will encode the information that it has occurred in proximity to the words "fast", "is", "but" and "accuracy".

A number of widely-used and by now well established distributional models represent context this way, such as the Hyperspace Analog to Language (Lund and Burgess 1996); certain variants of Random Indexing (Kanerva 2000, with sliding window variants featuring prominently in the work of Magnus Sahlgren in particular); and more recently the Skipgram and Continuous-Bag-Of-Words architectures (Mikolov 2013) that underlie the popular word2vec and FastText software packages.

Semantic Vectors implements both Random Indexing (RI) based and neural-probabilistic sliding window models, applying the Skipgram-with-negative-sampling (SGNS) algorithm of Mikolov and his colleagues in the latter case. With both encoding methods, Semantic Vectors permits the use of permutations of context vector representations (aka output weight vectors with SGNS) to encode the relative position of terms. With SGNS, this is called Embeddings Augmented by Random Permutations (EARP), and leads to improvements in performance in syntactic analogy problem solving, as well as in other tasks. 

This is accomplished in two steps (assuming the CLASSPATH leads to a Semantic Vectors .jar file):

(1) Building a Lucene index (positional_index) that encodes the position of terms within a document
(1a) From a set of text files in a directory

java -cp semanticvectors/target/semanticvectors-x.jar pitt.search.lucene.IndexFilePositions [directory location]

OR

(1b) From a single text file, with each line corresponding to a single document

java -cp semanticvectors/target/semanticvectors-x.jar pitt.search.lucene.IndexFlatFilePositions [directory location]

(2) Generating Semantic Vectors
(2a) With RI:
java pitt.search.semanticvectors.BuildPositonalIndex -luceneindexpath positional_index -encodingmethod random_indexing -windowradius 2 -minfrequency 10 -dimension 100 -seedlength 10 -docindexing none

OR

(2b) With SGNS:
java pitt.search.semanticvectors.BuildPositonalIndex -luceneindexpath positional_index -encodingmethod embeddings -windowradius 2 -minfrequency 10 -dimension 100 -seedlength 100 -docindexing none

##Command line flags##
`-luceneindexpath`	: provides the location of the Lucene index

`-encodingmethod` 	: options are random_indexing (RI) and embeddings (SGNS) 

`-windowradius`		: determines size of the sliding window (number of words to left and right of focus term)
`-minfrequency`		: only consider terms that occur at least this many times

`-dimension`		: determines dimensionality of vectors to-be-generated

`-seedlength`		: determines number of non-zero values in intial context vectors. For RI, seedlength 				  << dimensionality (sparse vectors), e.g. O(10). For SGNS, seedlength == 							  dimensionality (dense 						  vectors)	

`-docindexing`		: acceptable values with sliding window models are "inmemory" and "none". With RI 					  document vectors sums of term vectors. With SGNS these are generated on-the-fly by 				  treating the document as though it were an observed term in each sliding window it 				  includes (loosely based on the paragraph2vec approach) 

`-numthreads`		: number of threads to run in parallel - default is 4, but more should be faster 					  given adequate hardware

`-negsamples`		: SGNS only. Number of negative samples per observed (focus) term. Default = 5

`-trainingcycles`		: SGNS only. Number of training iterations across the corpus. Number of cycles is 					  x+1 for -trainingcycles x, i.e. -trainingcycles 0 results in a single iteration of 				  training

`-samplingthreshold`	: threshold for subsampling - default is .00001

`-positionalmethod`	: use permutation of context vectors to encode relative position within sliding 						  window. Options are "directional" (distinguish between preceding and subsequent 					  terms), "permutation" (distinguish between every position in the sliding window) 					  and "proximity" (somewhat similar encodings for nearby positions in the sliding 	   				  window. For more details, see our CoNLL 2018 paper: Bringing Order to Neural Word 					  Embeddings with Embeddings Augmented by Random Permutations (EARP) (http://						  aclweb.org/anthology/K18-1045)