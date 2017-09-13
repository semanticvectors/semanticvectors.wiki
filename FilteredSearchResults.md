# Filtered Search Results #

Status: This feature isn't currently enabled, this is quite an old page. (I don't even remember why I wanted to filter search results especially!)

There is a somewhat similar feature that takes all vectors matching a given regex into the queryvector, e.g., java pitt.search.semanticvectors.Search -vectorlookupsyntax regex jump.*

***

Previous content:

Sometimes users want to filter search results based on some string matching criteria, for example, to find terms or documents with a given prefix.

This can be done using the `--vectorlookupsyntax regex` command line option.

For example, if you want to find the chapters in the Bible that [[SemanticVectors]] associates most closely with the term `abraham`, just use

```
$ java pitt.search.semanticvectors.Search -searchvectorfile docvectors.bin abraham

... 

0.40109703:bible_chapters/Genesis/Chapter_22
0.3834591:bible_chapters/Genesis/Chapter_23
0.3830521:bible_chapters/Genesis/Chapter_21
0.3555606:bible_chapters/Genesis/Chapter_25
0.33219722:bible_chapters/Genesis/Chapter_28
0.328413:bible_chapters/Genesis/Chapter_26
0.32454836:bible_chapters/Romans/Chapter_4
```

However, if you want to see only those chapters in books with `John` in the title, instead use

```
$ java pitt.search.semanticvectors.Search -vectorlookupsyntax regex -searchvectorfile docvectors.bin .*John.* 

... 

0.2395311:bible_chapters/John/Chapter_8
0.22098213:bible_chapters/John/Chapter_10
0.21926682:bible_chapters/John/Chapter_13
0.21511698:bible_chapters/1_John/Chapter_5
0.21168056:bible_chapters/John/Chapter_7
0.20802344:bible_chapters/John/Chapter_17
0.20745404:bible_chapters/John/Chapter_3
0.20599832:bible_chapters/John/Chapter_14
0.20426038:bible_chapters/John/Chapter_11
```