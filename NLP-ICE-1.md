# NLP In-Class Exercise (ICE) 1 

## Instructions
### Coding Exercise:
Write a code to tokenize the text and grab contents from a webpage where you can find information about SpaceX. Use stopwords and use the above strategy to calculate the frequency. The graph should display the first 10 high distribution words in the webpage while ignoring others. If the frequency of the word is less the 5 times ignore those words as well. 

### Questions (Answers on Canvas):
1.   Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution.
2.   Based on high frequency words what information you can extract from the graph?
3.   Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?


## Code
```python
# import libraries
from bs4 import BeautifulSoup
import matplotlib
import urllib.request

import nltk

from nltk.corpus import stopwords

# Set variables
response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')

html = response.read()

soup = BeautifulSoup(html, "html5lib")

text = soup.get_text(strip=True)

tokens = [t for t in text.split()]

clean_tokens = tokens[:]

sr = stopwords.words('english')

# Remove stopwords from file
for token in tokens:
    if token in sr:
        clean_tokens.remove(token)

# Add frequency to dictionary
freq = nltk.FreqDist(clean_tokens)

# Remove value of a key less than 5
for key, values in list(freq.items()):
    if values < 5:
        del freq[key]

# Sorting the high frequency words
sorted(freq.items(), key=lambda item: item[1], reverse=True)  

# Plot top 10 distribution words
freq.plot(10, cumulative=False)  # plot 10 high frequency keywords
```
### Summary
For this exercise, we grabbed the text data from the _Wikipedia_ page on [Space X](https://en.wikipedia.org/wiki/SpaceX). We stripped the HTML tags using the Beautiful Soup library, split the text into tokens, and counted the frequency distribution of the tokens (words) using the NLTK library, excluding stop words and any tokens with a count of less than 5. The plot is shown below.

## Frequency Plot Distribution
![alt text][image]

[image]: https://github.com/vohuy1894/NLPK_Group/blob/697303230513d6fd7a8e2a22f4db2bc8c6a94c71/freq_plot.JPG "Frequency Plot Distribution"

### Summary
As you can see from the chart, the 10 most common words (excluding stop words) on our page were as follows:
* original (175)
* SpaceX (144)
* launch (96)
* Falcon (92)
* Retrieved1 (87)
* first (80)
* 9 (75)
* Space (72)
* May (69)
* March (63)

## Other Visualizations
### Bar Plot
![alt text][image]

[image]: https://github.com/vohuy1894/NLPK_Group/blob/32299cf5b1ac1572835a57e4449b98c8999d18ad/bar_plot.JPG "Bar Plot Visual"
### Word Cloud
![alt text][image]

[image]: https://github.com/vohuy1894/NLPK_Group/blob/32299cf5b1ac1572835a57e4449b98c8999d18ad/word_cloud.png "Word Cloud Visual"