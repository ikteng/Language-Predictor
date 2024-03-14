# Language-Predictor
There is 2 version of the Language Predictor:
1. predict language of a letter being English of Spanish using Bayes Rules (Probabilistic Language Identification.py)
2. detect language using langdetect (Probabilistic Language Identification.py)

There is a letter.txt provided that the programs will read and determine the languages.
Additional Samples are provided for more testing. They can be used by pasting the text into the letter.txt
Note: letter4.txt is in German, which the 2nd version doesn't recognize.

## English Spanish Predictor.py
This code uses the Bayes Rules to predict the language of a letter whether it is English or Spanish

### get_parameter_vectors() function
- reads two files, e.txt and s.txt, which contain the probability distributions of characters for English and Spanish languages, respectively.
- parses these files to extract the probability values for each character (A-Z) and stores them in two 26-dimensional arrays, e for English and s for Spanish.
- The probabilities are calculated based on the frequency of occurrence of each character in the respective languages.

### shred(filename) function
- takes a filename as input and reads the content of the file, converting all characters to uppercase.
- counts the occurrences of each letter of the alphabet (A-Z) in the text and stores them in a dictionary called X.

### F_Y(X) function
- calculates the discriminant functions F_YE and F_YS for English and Spanish languages, respectively.
- computes the logarithm of the conditional probability of observing the input text X given that the language is English (F_YE) or Spanish (F_YS).
- The conditional probabilities are calculated using the parameter vectors obtained from get_parameter_vectors().

### P_Y_XE(F_YE,F_YS) function
- computes the posterior probability P(Y = English|X) given the discriminant functions for English and Spanish (F_YE and F_YS, respectively).
- uses a logistic function to map the difference between F_YS and F_YE to a probability value between 0 and 1.

### Main method
- reads the input text from a file named "letter.txt" and applies the above functions to determine the most likely language of the text (English or Spanish) based on the Bayesian classifier.
- prints the discriminant functions and the posterior probability, along with a message indicating the inferred language.

## Probabilistic Language Identification.py
This code uses the 'langdetect' library to detect the language of a text file.

### detect_language_from_file(filename) function
- takes a filename as input and attempts to detect the language of the text contained in the file.
- opens the file in read mode with UTF-8 encoding and reads the entire content into a string variable named text.
- The detect() function from the langdetect library is then called with the text as input, which returns the detected language code.
- If the language detection is successful, the function returns the detected language code.
- If an exception occurs during language detection (e.g., due to unsupported characters), it returns a failure message with the error details.

### Main method
- In the main method, the filename "letter.txt" is assigned to the variable filename.
- The detect_language_from_file() function is called with this filename, and the detected language code is stored in the variable detected_language.
- If a language is successfully detected (i.e., if detected_language is not None), it prints a message indicating the detected language.
- If language detection fails (i.e., detected_language is None), it prints a failure message indicating that the language detection process encountered an error.

