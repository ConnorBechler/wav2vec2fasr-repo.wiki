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

The order of rows determines the order of rule application, with higher rows being executed before lower rows. The first column is the label for the particular rule, the second column is the type of operation, the third column is the set of characters to be operated on, and the fourth column is used to specify replacement characters (only for the replace operation). In the actual file, separate the label from the operation with a tab, the operation from the target character(s) with a tab, and the target character(s) from the replacement character(s) with a tab.

If you only want a rule to run on application and not on reversion, set its label to "CLEAN"; all other labels are arbitrary. Two operations are possible: [replace ("repl" in the table/file)](#replace-operation-repl), which substitutes a target character (or set of characters) with a replacement character (or set of characters) and [combine ("comb" in the table/file)](#combine-operation-comb), which merges a target set of characters into a single dummy character which represents the combined target. Any character sequence included in the target column or replacement column is interpreted as a regex string.

### Example Text Tokenization

The above tokenization scheme has the following effects when implemented:

| Input Text | Tokenized Text | Reverted Text|
|-|-|-|
| ju ʃʊd% watʃ θɪs | ju SUd wa① TIs| ju ʃʊd watʃ θɪs |

In the above table, the first row removes all "%" characters from the input by replacing them with no character. Notably, if this row was not labeled "CLEAN", during reversion (when the tokenized text is reconverted back into its untokenized form), a "%" sign would be inserted between every character in the text, like so:  "%j%u% %ʃ%ʊ%d% %w%a%t%ʃ% %θ%ɪ%s%".

The second row combines (with the "comb" operation) the characters "t" and "ʃ" together into one dummy character ("①"). The third row replaces ("repl") any remaining "ʃ" characters with "S" characters. The fourth through sixth rows replace "θ", "ʊ", and "ɪ" with "T", "U", and "I", respectively. Crucially, if the order of the second and third rows of the scheme were reversed, the combined "tʃ" token represented by the dummy character "①" would not be present in the tokenized text, and instead every "ʃ" would be interpreted as a standalone character regardless of context.

This matters especially for ASR and forced alignment, as an ASR system trained with the above tokenization scheme would learn to predict "tʃ" affricate sequences independently from "ʃ" fricative and "t" stop sequences. If the rule order were reversed, the system would never have an independent representation of the affricate "tʃ".

## Operation Explanations

### Combine Operation ("comb")

The combine ("comb") operation replaces the provided target character(s) with a dummy character pulled from Unicode decimal codes 9312 through 9912. This roughly corresponds with enclosed alphanumeric group, box drawing block, block elements group, geometric shapes group, and miscellaneous symbols group. "comb" starts from the beginning of the range, so the chance of overlap is very slim if you do not have enclosed alphanumeric characters in your text.

### Replace Operation ("repl")

The replace "repl" operation replaces the provided target character(s) with the replacement character(s) specified in the fourth column of the operation's row. If this column is left blank, the provided target character sequence will be deleted during tokenization, and this can be used deliberately to clean unnecessary characters from a text. However, if the operation row has not been labeled "CLEAN", it will reinsert the target character sequence between every character in the text upon reversion of the tokenized text.