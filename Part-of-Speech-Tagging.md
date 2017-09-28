# Parts-of-Speech
* Also known as **POS**, **word classes** or **syntactic categories**
* Procedure of determining part-of-speech tagger to each word present in a sentence
### Why Parts-of-Speech?
* POS are helpful as they provide **information** about a **word** and **its neighbours**
* For example, if a word is **noun** then it tells about **neighboring words** as **nouns** are **preceded** by **adjectives** and **determiners(articles are sub-type)**. Or, if a word is **verb** then its **verbs** are **preceded** by nouns
* Also gives **information** about the **syntactic structure** around the word as **nouns** are generally **part of noun phrases**
* * **Syntactic structure:** "Principles by which words are used in phrases and sentences to construct meaningful combinations"(ref: http://www.thefreedictionary.com/Syntactic+structure)
* * Therefore **parts-of-speech** are one of the **important component** of **syntactic parsing**
* Apart from this, POS are also useful for finding **named entities** such as people or locations in the given text
* Also Useful for **text-to-speech** (how to pronounce "lead"?)
* * "lead" pronunciation is different for **noun** and **verb**
### Word Classes
* POS are divided into two categories:
* * **Closed class**
* * * Called **closed class** because they have relatively **fixed membership**
* * * Determiners(articles are sub-type): a, an, the, this, that, etc.
* * * Pronouns: she, he, it, they, etc
* * * Prepositions: on, under, over, etc
* * * Conjunctions: and, or, etc
* * * Auxiliary verbs: can, could, might, are, is, etc
* * * Particles: up, down, on, off, by, etc
* * * Numerals: one, two, three, first, second, third
* * * Interjection: oh, hey, alas, uh, etc
* * * **New prepositions, determiners and pronouns** are **not invented** unlike new nouns and verbs
* * * Also called **function words** such as: it, and, of, that occur frequently and have structuring uses in grammar 
* * **Open class**
* * * Called open class because **everyday new members** are being **introduced**
* * * Nouns, Verbs, Adjectives, Adverbs
* * * Nouns like **iPhone**, **Samsung** or **verbs** like **to fax** are created

### Penn Treebank Part-of-Speech Tagset
* **Modern language processing** on English use **Penn Treebank tagset** it has **45 POS tags**
* Used on variety of corpora such as **Brown corpus, Wall Street Journal corpus**, etc.

![Penn_Treebank](https://github.com/rameshjesswani/Semantic-Textual-Similarity/blob/master/nlp_basics/Penn_Treebank.png)
* Image taken from Speech and Language Processing. Daniel Jurafsky & James H. Martin

### Part-of-Speech Tagging
* Since tags are also applied to punctuation such as comma, left quote, right quote, colon(:), etc
* Therefore, **word tokenization** is performed on the given sentence
* **Input** to a tagging algorithm is a **sequence of words and a tagset**, and the output is a **sequence of tags(single best tag for each word)**
* Tagging is a **disambiguation** task; words are ambiguous as it is possible for the word to have more than one part-of-speech tag, while target is find the suitable tag according to the situation
* * For example: Word "book" can be a verb(book that flight) or a noun(hand me that book please)
* **Challenge** is to resolve these ambiguities, and choose the suitable tag as per context.

### POS Performance
* Performance is determined with the help of **accuracy(what percent of tags algorithm gets right)**
* Current POS taggers get around 97% accuracy
* But baseline POS taggers have 90% accuracy
* * Baseline works:
* * * Tag every word with its most common tag in the training data
* * * Tag unknown/new word as nouns

### Source of Information for POS
* First, **knowledge of neighboring words** is very important for POS tagging
* * Bill saw that man yesterday
* * NNP  NN   DT   NN   NN
* * VB   VB(D) IN  VB   NN
* * Here, we have lot of tagging ambiguity, like if "Bill" is proper noun or verb, "saw" is proper noun or verb and so on
* Another **important evidence** of information for POS is the **knowledge of word probabilities**
* * Like **man**is rarely used as a verb, so without looking to context of sentence we can assign the POS tags
* These both sources of evidence are also useful for assigning POS tags to each word



 
     

### Algorithms for POS tagging
* * **Hidden Markov Model**
* * **

