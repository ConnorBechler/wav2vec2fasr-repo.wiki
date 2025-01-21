wav2vec2fasr uses character-based tokenization external to the wav2vec2 tokenization to allow for fine-grained control over the order in which texts are tokenized and parsed. Moreover, tokenization schemes allow for the implementation text cleaning.

## Creating a Tokenization Scheme File

You can define your own tokenization scheme by creating a tab separated value file, with the following format*:

### Example TSV

| Label| Operation | Target | Replacement** |
|-|-|-|-|
| CLEAN | repl | % ||
| affricates | comb | tʃ | |
| fricatives | repl | ʃ | S |
| fricatives | repl | θ | T |
| vowels | repl | ʊ | U |
| vowels | repl | ɪ | I |

_* the top row/column headers are only included for illustration, and in the final file only tokenization rules should be included_\
_** only include something in this column when applying the replace ("repl") operation; otherwise, include a tab but leave it blank_

The first column is the label for the particular rule, the second column is the type of operation, the third column is the set of characters to be operated on, and the fourth column is used to specify replacement characters (only for the replace operation). The order of rows determines the order of rule application, with higher rows being executed before lower rows. If you only want a rule to run on application and not on reversion, set its label to "CLEAN"; all other labels are arbitrary. In the actual file, separate the label from the operation with a tab, the operation from the target character(s) with a tab, and the target character(s) from the replacement character(s) with a tab.

Two operations are possible: replace ("repl" in the table/file), which substitutes a target character (or set of characters) with a replacement character (or set of characters) and combine ("comb" in the table/file), which merges a target set of characters into a single dummy character which represents the combined target. Both "repl" and "comb" perform the same function, with the difference that "repl" takes a user specified replacement character, while "comb" programmatically assigns one from a set unicode range. Therefore, the fourth column of a row executing the "comb" operation will be ignored, while leaving the fourth column of a row executing the "repl" operation blank results in the target character of that row being deleted.

### Example Text Tokenization

The above tokenization scheme has the following effects when implemented:

| Input Text | Tokenized Text | Reverted Text|
|-|-|-|
| ju ʃʊd% watʃ θɪs | ju SUd wa① TIs| ju ʃʊd watʃ θɪs |

In the above table, the first row removes all "%" characters from the input by replacing them with no character. Notably, if this row was not labeled "CLEAN", during reversion (when the tokenized text is reconverted back into its untokenized form), a "%" sign would be inserted between every character in the text, like so:  "%j%u% %ʃ%ʊ%d% %w%a%t%ʃ% %θ%ɪ%s%".

The second row combines (with the "comb" operation) the characters "t" and "ʃ" together into one dummy character ("①"). The third row replaces ("repl") any remaining "ʃ" characters with "S" characters. The fourth through sixth rows replace "θ", "ʊ", and "ɪ" with "T", "U", and "I", respectively. Crucially, if the order of the second and third rows of the scheme were reversed, no "tʃ" tokens would be present in the tokenized text.

## Under the Hood

The combine ("comb") function uses dummy characters from Unicode decimal codes 9312 through 9912, which roughly correspond to the enclosed alphanumeric group, box drawing block, block elements group, geometric shapes group, and miscellaneous symbols group. "comb" starts from the beginning of the range, so the chance of overlap is very slim if you do not have enclosed alphanumeric characters in your text.