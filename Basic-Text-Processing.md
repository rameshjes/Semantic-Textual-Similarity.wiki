### Regular Expressions 

* * It is formal language to specify text strings.
* * It is useful to search the words in the text.
* * It is a set of characters that specify a pattern, to get particular words from the text.
* ** Example: To find "the" or "The" from the text, this pattern is used : [^a-zA-Z][tT]he[^a-zA-Z] 
* * In NLP, Regexps is useful in many tasks such as: information extraction, speech recognition etcetra. 
* * Regexps is used in NLP:
* ** To verify data fields e.g: emails, passwords, URLs.
* ** To filter the text e.g: spam detection, or filter the specific URLs.
* ** Identify particular strings from the text.
* * For many difficult tasks, machine learning classifiers are used:
* ** Where regular expressions are used as features for classifiers.
-----

### Text Normalization

* Before any natural language processing of a text, text has to be normalized.
* At least three steps are applied to normalize the text:
** '''Segmenting/tokenizing words from running text'''
** '''Normalizing word formats'''
** '''Segmenting sentences in running text''' 

#### Word Tokenization

* It is a process of chopping the words from the given text document.
* Tokens from the text do not contain the whitespace characters or may be punctuation characters.
* Number of words in text? 
** Example: "I wan- want to go ah university", how do we know what words to be counted? as "ah" is natural word 
*** This is tricky for the speech processing
* Words can be counted based on uniqueness as well as total number(no matter whether same word occur two times):
**Type: An element of the vocabulary
** Token: An instance of that type in running text
** Example: They went to the San Francisco and enjoyed their vacations in the winter
*** Token: Tokenization considers "San Francisco" as two words.
*** Type: Can count "the" one time, "they" and "their" one word because of same lemma, and "San Francisco" as two words. 
* Issues in Tokenization:
* "Germany's captial": Germany, Germanys, Germany's 
* What're, I'm, isn't: What are, I am , is not 
* "San Francisco" : One word or two
* This needs to be defined according to standard, how we want to tokenize them. 
* There is issue for tokenization in other languages such as Chinese and Japanese, where words do not have spaces.
* However, there are many algorithms to resolve issues in Chinese such as Maximum matching(also called Greedy) that helps to segment the words.

# References:
* http://esatjournals.net/ijret/2014v03/i01/IJRET20140301026.pdf
* https://www.youtube.com/watch?v=hwDhO1GLb_4&index=2&list=PL6397E4B26D00A269
