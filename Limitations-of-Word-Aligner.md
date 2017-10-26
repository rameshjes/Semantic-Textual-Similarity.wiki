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
* Words that includes 'Inc.' are provided with 'Organization' tag.

* Since named entities always starts with capital letter therefore if names are started without capital letter, they are not recognized by Named Entity Recognizer.
 