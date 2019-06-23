Word break is a problem where given a dictionary and a string (text with all white spaces removed), determine how to break the string into a sequence of words. As an example, an input string "catdog" should be broken to tokens ["cat", "dog"].

It uses frequency statistics to choose the optimal way when there are many alternatives to break a string. For example:

input string is "ai",
dictionary and probability is: "a": 0.1, "i": 0.1, and "ai": "0.05"

Alternative 1: ["a", "i"], with probability p("a") * p("i") = 0.01
Alternative 2: ["ai"], with probability p("ai") = 0.05
Finally, ["ai"] is chosen as result because it has higher probability.

Here is what WordBreakTokenizer does:

* It uses Dynamic Programming for efficiency purposes.
* It uses the given dictionary corpus and frequency statistics to determine an optimal alternative.
* The probability is calculated as the product of each token's probability, assuming the tokens are independent.

If there's no possible way to break the string, it throws an exception.