# Named Entities

* Aligns words that have named entity tag one of these: 'PERSON', 'ORGANIZATION', 'LOCATION'
* Check for acronym only if word has tag one of these: 'PERSON', 'ORGANIZATION', 'LOCATION'

* **Examples: **
* * if two sentences are: ["UAE is one of biggest country in the world."] and ["Many people are living in United Arab Emirates"]
* * **Result:**  [ ['UAE', 'United'], ['UAE', 'Arab'], ['UAE', 'Emirates'] ]
* * Works because United Arab Emirates is 'LOCATION'

* * if two sentences are: ["Ramesh is currently working on RnD in NLP"] and ["Natural Language Processing is good topic for Research and Development project"]
* * **Result:** [ ]
* * Does not works because "Natural Language Processing" and "Research and Development Project" does not belong to 'PERSON', 'ORGANIZATION' and 'LOCATION'

