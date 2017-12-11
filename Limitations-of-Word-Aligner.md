# Named Entities

* Align words that have named entity tag one of these: 'PERSON', 'ORGANIZATION', 'LOCATION'
* Check for acronym only if word has tag one of these: 'PERSON', 'ORGANIZATION', 'LOCATION'
 
* **Examples:**
* * if two sentences are: ["UAE is one of biggest country in the world."] and ["Many people are living in United Arab Emirates"]
* * **Result:**  [ ['UAE', 'United'], ['UAE', 'Arab'], ['UAE', 'Emirates'] ]
* * Works because United Arab Emirates is 'LOCATION'

* * if two sentences are: ["Ramesh is currently working on RnD in NLP"] and ["Natural Language Processing is good topic for Research and Development project"]
* * **Result:** [ ]
* * Does not works because "Natural Language Processing" and "Research and Development Project" does not belong to 'PERSON', 'ORGANIZATION' and 'LOCATION'

* If a word starts with capital letter, and it is either 'PERSON' or 'ORGANIZATION' or 'LOCATION' then it is classified correctly, as mostly words belonging to this category starts with first letter capital.

* **Example:**
* * If ORGANIZATION "Yahoo" is written as "yahoo" then it is not assigned entity as "ORGANIZATION" by stanford named entity tagger.
* * However, this will be further solved by align Nouns module.
* Words that includes 'Inc.' are considered in 'Organization' tag.

* Since named entities always starts with capital letter therefore if names are started without capital letter, they are not recognized by Named Entity Recognizer.

* For alignment of acronyms, this module first search for all capital letters in word which shows word is acronym, then It compares every letter of acronym word, with words present in other sentence. 
* **Example:**
* * If acronym is 'UAE' and another sentence has word 'United Arab Emirates' then module take first letter of acronym i.e 'U' checks whether there is word('United Arab Emirates') starting with 'U' in another sentence, then take another letter 'A' from acronym and finds whether second word('Arab') starts with  'A' and so on. 
* * This approach fails if acronym is 'USA' and another sentence has word 'United States of America'.

* **Example:**
* * sentence1 = Artificial Intelligence is part of Computer Science
* * sentence2 = CS is field of Information Technology that includes programming languages
* * Returns [ ]
* * Fails here because Named Entity tag of Computer Science does not come in category of 'ORGANIZATION', 'PERSON', and 'LOCATION'

# Align Nouns

* This module is introduced to align nouns,that are not aligned by Named Entity module. 
* Example : 
* * sentence1 = "Ramesh and rubanraj are doing Masters in Autonomus System"
* * sentence2 = "Rubanraj and ramesh are doing their research and development project"
* * Aligned Named Entities fails here, because it consider 'PERSON' tag only when name starts with 'capital' letter. Therefore, align noun returns: 
* * *  ['Ramesh', 'ramesh'], ['rubanraj', 'Rubanraj']    

# Tokenization Issue
### Using NLTK and Spacy
* Example:
* * sentence1 = "I am going to university. What about you?"
* * When I perform sentence tokenization by using: sent_tokenize("I am going to school. what about you?")
* * Returns 2 tokenized sentences : ['I am going to school.', 'what about you?']
* * But, problem is when I write same sentence as "I am going to university.What about you?" (here no space after period),
* * When I perform sentence tokenization by using: sent_tokenize("I am going to school.what about you?")
* * It consider as one sentence, because tokenizer consider it as abbreviations
* * Returns 1 tokenized sentence as: ['I am going to school.what about you?']
* * However, **Spacy** tokenizes correctly when given same sentence.

* Same issue with word tokenization also
* * This can also cause problems and code might break due to this reason(as tested in align hyphenated words for textual neighborhood)
* Example: ("infix expressions are converted to postfix, (i.e, 3+2 is changed to 32+)"
* Tokenization result: 
* * ['infix', 'expressions', 'are', 'converted', 'to', 'postfix', ',', '(', 'i.e', ',', '3+2', 'is', 'changed', 'to', '32+', ')']
* * Numbers are not correctly tokenized. 

* * When we tokenize same example as:
* * ("infix expressions are converted to postfix, (i.e, 3 + 2 is changed to 32 +)")
* * Result is:
* * ['infix', 'expressions', 'are', 'converted', 'to', 'postfix', ',', '(', 'i.e', ',', '3', '+', '2', 'is', 'changed', 'to', '32', '+', ')']
* * So, may be we have to modify the spacing between digits

### Sultan's Dependency Parser is old(2006 may be), that is why current output of dependency parser does not match with his output

### Stanford lemmatizer and NLTK lemmatizer sometimes give different results, therefore may be in final alignments output is not exactly equal to Sultan's word aligner 

* * Example: "Please bring me cup of coffee"
* * Stanford lemmatize result: "Please bring **I** cup of coffee"
* * NLTK lemmatize result: "Please bring **me** coffee"
* * Therefore, sultan's output aligns [I, me], [coffee, coffee]
* * While, nltk output aligns returns [coffee, coffee] 

* * Furthermore, word tokenization also differs for both libraries.

### Final Word Alignment 

* * Student Answer: "as many as wanted/needed."
* * Teacher Answer: "Unlimited number."
* * Word alignment:  [ ['.', '.'], ['many', 'number'] ] 
* * Need to check score, for that and also word embedding.
 