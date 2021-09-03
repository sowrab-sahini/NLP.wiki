# ICE - 1
## Exercise 1 
[ICE-1](https://github.com/sowrab-sahini/NLP/blob/main/ICE-1/ICE1.py)
### 1. Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution?

Stopwords are common words in a language such as ‘and’, ‘of’ ‘I’ etc. stopwords are used to convey the information clearly in the real world.   
In natural language processing stopwords are considered as words with less priority and are not necessary in the context. So, they are eliminated to improve the accuracy of the data. 
Many search engines today are depending on NLP to remove the stop words resulting in fast retrieval of the data. 


### 2. Based on high frequency words what information you can extract from the graph?

The words which occur more often in the data are called high frequency words. In the graph we are filtering the high frequency words to understand more about the information provided from the graph.

### 3. Can you provide different visualization for frequency distribution? If yes, please perform. If no, why? 

Yes, we can provide different visualization for frequency distribution such as normal distribution curve, bar graphs, histograms etc.
## Code for ICE - 1
`import urllib.request`
`from bs4 import BeautifulSoup`
`import nltk`
`nltk.download('stopwords')`
`from nltk.corpus import stopwords`
`import matplotlib.pyplot as plt`

`#Using urllib library to read SpaceX wikipedia page`

`response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')`
`html =  response.read()`

`#Using Beautiful Soup to parse raw html data`
`soup = BeautifulSoup(html, "html5lib")`
`text = soup.get_text(strip = True)`
`tokens = [t for t in text.split()]`
`clean_tokens = tokens[:]`

`#Using NLTKs Frequency Distribution to count the word frequency`
`frequency = nltk.FreqDist(tokens)`
`keys =[]`
`values = []`

`for key,val in frequency.items():`
    `#Printing Values whose frequency is greater than 5`
    `if val>5:`
        `print(str(key) + ':' +str(val))`
        `keys.append(key)`
        `values.append(val)`
    `else:`
        `tokens.remove(key)`

`#Plotting graph without removing stopwords`
`frequency.plot(20,cumulative= False)`

`#After removal of stop words`
`for token in tokens:`
    `#Removing Tokens which have digits`
    `if str(token).isdigit():`
        `clean_tokens.remove(token)`
    `#Removing English language Stopwords`
    `if token in stopwords.words('english'):`
        `clean_tokens.remove(token)`

`#Calculating Frequency after removing stopwords`
`final = nltk.FreqDist(clean_tokens)`

`#Plotting first 10 high distribution words`
`final.plot(10,cumulative= False)`

`#Plotting Bar graph as other form of frequency visualization`
`plt.bar(keys[0:10], values[0:10], color='green')`
`plt.show()`



## Before Removing Stopwords
![](https://github.com/sowrab-sahini/NLP/blob/main/ice1-image/Without_Removing_StopWords.png)
## After Removing Stopwords
![](https://github.com/sowrab-sahini/NLP/blob/main/ice1-image/After_Removing_Stopwords.png)
## Other Visualization
![](https://github.com/sowrab-sahini/NLP/blob/main/ice1-image/Other_Visulization.png)
