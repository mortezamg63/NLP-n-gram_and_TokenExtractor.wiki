### Phase_1: Preprocessing
It is considered to preprocess HTML files. For this purpose, at first,  header section is removed from HTML file. Then body section is selected to remove tags and keep text section. Also, tags that are related to javascript section are removed from body section because there are no valuable context for NLP processing. Moreover, some tags are removed from body section too because they are not related to context such as option, h1, style and so on. Until here general tags are removed from HTML. But There are other tags that are existed in HTML files based on different techniques in web programming and their content is meaningful and valuable word for our goal. So their tags are removed but their content are kept for processing. 
In addition to tags, there are some special characters that are in HTML source code, but they are not shown in web browsers. Therefore, these characters must be removed; however, I consider to remove the most familiar characters because all of them are not familiar for me.

### Some contracts
it is considered some characters that are used in texts. I categorized them as following table.


### Table1. Categories 
| Category  | Instances |Desc
| ------------- | ------------- |---|
| Words  | Persian and English alphabets  | |
| Digits  | Persian and English numbers  | |
| End marks  | -؟-!-:-;  | signs that are used at the end of sentences |
| Signs  | @#$%&…  | separators |

### Implementation Concepts in preprocessing
After extracting the text from HTML file, tockens must be extracted as. For this case, I have used DFA model that is shown in the following picture.

![DFA model for token extraction in n-gram project](https://user-images.githubusercontent.com/15813546/31577835-909fceda-b122-11e7-92a9-bfaf77173e20.jpg)

The DFA machine has four state for accepting tokens, each one accept one category as it is mentioned in Table1. 

A)swf state accepts words.

B) sdf state accepts digits.

C) sef state accepts sentence.

D) ssf state accepts signs.


Some problems in signs must be considered because they can have several roles in sentences or texts. For instance, dot can be used as end of sentence or it can be used to write the name of a person shortly (D.  Copperfield). Also, dot is used in separating float numbers (pi=3.14). Also,  negative sign is a multipurpose sign. To mitigate the problem, I have considered some contracts to remove conflicts. For instance, I have considered the dot has only one role as end of sentence. In other words, the multipurpose signs have one role in my implementation.

As mentioned for purpose of simplicity, when a digit is entered in DFA and a dot is entered after that, the machine change the state to sef because it consideres that the dot is end of sign. Then all tockens which have seen til now are stored in memory for processing using n-gram. 
Notice: at first all tokens are stored separately, then the whole of sentence is stored after entering the dot as end sign.

***
[Processing the extracted tokens from HTML Files](https://github.com/mortezamg63/NLP-n-gram_and_TokenExtractor/wiki/Processing-the-extracted-tokens-from-HTML-Files)