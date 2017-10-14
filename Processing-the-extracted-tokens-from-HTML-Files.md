## Phase2: n-gram

At first, it must mentioned that n-gram with n equal to one, two and three is called unigram, bigram and trigram respectively. In case n is greater than 3, it is called n-gram.

The n-gram model is used to predict the next word in sequence. it uses n-1 previous words to obtain probability of the next word in sequence of words in a sentence. In other words, x(i) is predicted by x(i-1), ..., x(i-n), which is shown as following equation. In this method, it is assumed that each word depends on n-1 previous words. This chain model is used to correct mistakes in language.

![equation1](https://user-images.githubusercontent.com/15813546/31579370-c98c1202-b141-11e7-865c-a1aeb9a77f40.jpg)

Converting the sequence of words in sentences to set of n-grams makes it possible to map them to vectors and use them in vector/linear space. Therefore, it makes it possible to doe an efficient comparison and prediction.

### Different n-grams

In this section, I verify three types of n-grams. The first type is unigram that is based on number of repetition of a tokens in text. It is clear that unigram measures probability of occuring the token/word in text without considering the location of the word and estimating which word occures before or after the current token. In other words, the dependency of words is ignored.


Bigram measure probability of occuring two words together in the text. So it compute the number of occuring two words together in the text. Its equation is shown in following line. Also, trigram's equation is shown in equation3.

![equation2](https://user-images.githubusercontent.com/15813546/31579359-759bdd1c-b141-11e7-8df0-b769cffd32ff.jpg)

![equation3](https://user-images.githubusercontent.com/15813546/31579362-7e033b6c-b141-11e7-8038-82e1e369660f.jpg)

In contrast to basic concepts of n-gram that are described until here, it must be mentioned that I used a different version of bigram and trigram in this project. In bigram I divided number of repetition of two words together by the number of occurance of all tokens in the text. The same approach is used in trigram.
