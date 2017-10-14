### Phase_1: Preprocessing
It is considered to preprocess HTML files. For this purpose, at first,  header section is removed from HTML file. Then body section is selected to remove tags and keep text section. Also, tags that are related to javascript section are removed from body section because there are no valuable context for NLP processing. Moreover, some tags are removed from body section too because they are not related to context such as option, h1, style and so on. Until here general tags are removed from HTML. But There are other tags that are existed in HTML files based on different techniques in web programming and their content is meaningful and valuable word for our goal. So their tags are removed but their content are kept for processing. 
In addition to tags, there are some special characters that are in HTML source code, but they are not shown in web browsers. Therefore, these characters must be removed; however, I consider to remove the most familiar characters because all of them are not familiar for me.

### Some contracts
 it is considered some characters that are used in texts. I categorized them as following table.


| Category  | Type |Desc
| ------------- | ------------- |---|
| Words  | Persian and English alphabets  |---|
| Digits  | Persian and English numbers  |---|
| End marks  | -؟-!-:-;  | signs that are used at the end of sentences |
| Signs  | @#$%&…  | separators |

### Implementation Concepts in preprocessing
After extracting the text from HTML file, tockens must be extracted as. For this case, I have used DFA model that is shown in the following picture.

Some problems in signs must be considered because they can have several roles in sentences or texts. For instance, dot can be used as end of sentence or it can be used to write the name of a person shortly (D.  Copperfield). Also, dot is used in separating float numbers (pi=3.14). Also,  negative sign is a multipurpose sign. To mitigate the problem, I have considered some contracts to remove conflicts. For instance, I have considered the dot has only one role as end of sentence. In other words, the multipurpose signs have one role in my implementation.

