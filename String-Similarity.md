# String Similarity

* String similarity computes similarity between two strings based on structure rather than semantics
* String similarity metrics are normally used to check spelling mistakes
* Most widely known algorithm is Levenshtein distance also called edit distance

## Minimum Edit Distance or Levenshtein Distance

* It is the way of solving the string similarity.
* Minimum edit distance is minimum number of editing operations to transform one string into another
* * Editing operations are:
* * * Insertion(i)
* * * Deletion(d)
* * * Substitution(s)
* To perform the operation between two strings, firstly alignment is done.
* Figure shows alignment of two strings- Intention and Execution
* In order to turn string "Intention" to "Execution", three operations can be performed.

     ![med](https://github.com/rameshjesswani/Semantic-Textual-Similarity/blob/master/nlp_basics/Minimum_edit_distance.png)
* Image taken from "Speech and Language Processing" by Daniel Jurafsky & James H. Martin
* If cost of each operation is 1, then distance between strings is 5
* In Levenshtein distance, cost of substitution is 2, insertion and deletion is 1
* Therefore, to turn string "Intention" to "Execution" total cost is 8
* However, old version of Levenshtein distance, uses cost of substitution as 1

### How to find the minimum edit distance

* This can be considered as a search task, in which we want to search for shortest path to consider sequence of edits from one string to another:
* * **Initial State**: Word that is to be transformed 
* * **Operators**: Insert, delete and substitute
* * **Goal State**: Word that trying to get
* * **Path Cost**: Minimize number of edits

  ![edit_distance_operations](https://github.com/rameshjesswani/Semantic-Textual-Similarity/blob/master/nlp_basics/Edit_distance_operations.png)

* * However space of all possible edits can be huge, therefore, it can be difficult and time consuming to explore whole space.
* * But many of different edit paths may end in the same state(string), therefore rather than recomputing all those paths, we can store shortest path to a state at each time.
* * This can be done by using dynamic programming

#### Dynamic Programming
* Introduced by Bellman(1957).
* It uses table-driven method to solve complex problems by combining solutions to sub-problems.
* Working of algorithm is explained in [7][2]
* Since edit distance is not sufficient, sometimes we also need to align each character of two strings
* This alignment is done by "backtrace" , that is extension of edit distance algorithm. 
* * In backtrack, we start from final row and column, and follow the pointers back through the dynamic programming matrix

### How Minimum Edit Distance is useful

* It is useful in finding potential spelling error corrections
* Alignment is useful throughout speech and language processing



***

# Summary
## How Minimum Edit Distance can help for Semantic Similarity

* Most commonly known metric for string similarity is Levenshtein distance
* Levenshtein distance is used for spelling error corrections
* For Semantic Similarity, we can use minimum edit distance for semantic similarity but it is not always optimal, that means it does not always give correct result
* NLTK provides function for levenshtein distance, and to check the spellings, we can use the library for spell checking known as PyEnchant


***

## References

1. Natural Language Processing with Java by Richard M.Reese

2. Speech and Language Processing by Daniel Jurafsky and James H. Martin

3. https://www.tm-town.com/blog/is-segmentation-solved-problem

4. http://esatjournals.net/ijret/2014v03/i01/IJRET20140301026.pdf

5. https://www.youtube.com/watch?v=hwDhO1GLb_4&index=2&list=PL6397E4B26D00A269

6. https://queryunderstanding.com/stemming-and-lemmatization-6c086742fe45

7. https://www.youtube.com/watch?v=We3YDTzNXEk