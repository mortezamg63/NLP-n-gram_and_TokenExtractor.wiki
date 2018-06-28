## Phase2: n-gram

At first, it must be mentioned that n-gram with n equal to one, two and three is called unigram, bigram and trigram respectively. If n is greater than 3, it is called n-gram.

The n-gram model is used to predict the next word in a sentence and verify accuracy of a sentence. It is used to verify whether the words in a sentence are in the correct places and sequences. Also it uses n-1 previous words to obtain probability of the next word in sequence of words in a sentence.  In other words, x(i) is predicted by x(i-1), ..., x(i-n), which is shown as following equation. In this method, each word depends on n-1 previous words. This chain-like model is used to correct mistakes in language. It is a basic implementation; however, lots of new ideas and improvements are proposed so far.

<p align="center">
  <img  src="https://user-images.githubusercontent.com/15813546/31579370-c98c1202-b141-11e7-865c-a1aeb9a77f40.jpg">
</p>

Converting the sequence of words in sentences to set of n-grams makes it possible to map them to vectors and use them in vector/linear space. Therefore, this method provides an efficient comparison and prediction mathematically.

### Different n-grams

In this section, I verify three types of n-grams. The first type is unigram that is based on number of repetition of a token in text (content of html file). It is clear that uni-gram measures probability of occurring the token/word in text without considering the location of the word and estimating which word occurres before or after the current token. In other words, the dependency of words is ignored.


Bigram measure probability of occuring two words together in the text. So it compute the number of occuring two words together in the text. Its equation is shown in following line. Also, trigram's equation is shown in equation3.

<p align="center">
<img  src="https://user-images.githubusercontent.com/15813546/31579359-759bdd1c-b141-11e7-8df0-b769cffd32ff.jpg">
</p>

<p align="center">
   <img src="https://user-images.githubusercontent.com/15813546/31579362-7e033b6c-b141-11e7-8038-82e1e369660f.jpg">
</p>


In contrast to basic concepts of n-gram that are described until here, it must be mentioned that I used a different version of bigram and trigram in this project. In bigram I divided number of repetition of two words together by the number of occurence of all tokens in the text. The same approach is used in trigram.

Two ways of testing
First, The main text that is used for extracting tokens and computing n-grams is used for testing. I mean the text is shown as a table that is editable. After editing the sentences in each row of table, the probabilities is shown. So, the following modifications are possible:
1) Deleting a token in a sentence
2) Adding a token in a sentence
3) Changing a token in a sentence
4) Displacing a token in a sentence

Furthermore, It is possible to copy other text in the program and verify it based on bigram and trigram. In other word, the corpus does not include the sentences of new text. Another windows form for this purpose is considered in the program. The following pictures show both of these ways in the program.

### Two ways of testing

First, The main text that is used for extracting tokens and computing n-grams is used for testing. I mean the text is shown as a table that is editable. After editing the sentences in each row of table, the probabilities is shown. 

<p align='center'>
   <img src="https://user-images.githubusercontent.com/15813546/31579530-07170d04-b145-11e7-8066-">
</p>

<p align ="center">
   <img src="https://user-images.githubusercontent.com/15813546/31579521-fc94f940-b144-11e7-8ce2-e93068cf616b.jpg">
</p>

<p align="center">
   <img src="https://user-images.githubusercontent.com/15813546/31579544-6da1fe9e-b145-11e7-9d8f-e401308623dc.jpg">
</p>

Furthermore, It is possible to copy other text in the program and verify it based on bigram and trigram. In other word, the corpus does not include the sentences of new text. Another windows form for this purpose is considered in the program. The following pictures show both of these ways in the program.

<p align="center">
   <img src="https://user-images.githubusercontent.com/15813546/31579621-a0f3ef72-b146-11e7-9f62-c807521b6e46.jpg">
</p>

<p align="center">
   <img src="https://user-images.githubusercontent.com/15813546/31579623-b629bf7a-b146-11e7-9af6-4997b5ae59d5.jpg">
</p>

### Normalization

when a sentence is bigger, the probability for that sentence reduces because of multiplying more n-grams or P(wi|wi-1,wi-2). Therefore, for longer sentences the n-gram may result lower probability. In order to remove this effect, it is necessary to apply Normalization.

### Observation and Result

As you can see in above pictures, any change in corpus or new text (extracted from html file) in test phase results probability of zero because of small corpus that is used for computing n-grams. Therefore, it is needed to use a bigger corpus in the first phase to use larger corpus including  more sentences. However, the larger corpus needs more time for processing and computing n-grams.
