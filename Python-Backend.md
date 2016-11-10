# Python Backend

There was originally a separate language server but it is being consolidated to make
the process easier and more efficient.

##What's happening behind the scenes
####Web Crawling
The goal is to scrape any article and find the body of text. The program will use a URL
and a process that finds the body of text by iterating through the divs and comparing content.
Currently there is a singular script in place within the parsing folder.
This script takes a URL from the guardian as input and outputs the body of text followed by the title.

####Parsing the text and summarizing
The text is going to be parsed sentence by sentence and word by word. Words will be assigned weights, depending on which occur the most frequently. From this, sentences will be assigned weights and those that are the heaviest at the end will be presented. The sentences will be presented in order from heaviest to lightest. All having normalized weights below .8 and above .1.

This is done using nltk.

nltk is a python module that makes text analysis and parsing simple. 
It can take the body of text and tokenize by sentence and by word.

A dictionary is created where each word has a weight stored with it.
The weights are then used find the best sentences.
The sentences are ranked by their weight displayed from heaviest to lightest.

